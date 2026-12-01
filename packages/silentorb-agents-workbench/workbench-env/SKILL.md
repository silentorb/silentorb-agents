---
name: workbench-env
description: >-
  Create and maintain Silent Orb multi-repo workbench infrastructure: sibling
  repo layout, a single rootless Podman agent container (agents, toolchain and
  scripts at /opt/<repo>) running the inner Compose stack on nested
  Podman, scripts/agent + scripts/container + scripts/run + scripts/compose + scripts/push,
  Claude/Cursor config, per-focus workspaces, and agent-doc routing to the
  owning repo. Use when
  scaffolding or evolving a workbench, its agent image, inner Compose services,
  scripts, or workbench AGENTS.md repo/doc tables.
---

# Workbench environment patterns

Procedural guidance to **create and maintain** workbench orchestration. The
standing defaults (sibling layout, one agent container, nested inner stack,
docs routed to the owning repo) live in this package's
[`AGENTS.md`](../AGENTS.md). Don't invent product-domain rules here.

One workbench is the superset of every use case (narrower setups derive from it);
focus areas are workspaces (§ 6), not separate workbenches. The workbench keeps its
own repo list, image, services, and scripts. This skill
does **not** ship shared runnable scripts; each workbench carries a small copy.
Names below (`<workbench>`, `<workbench>-agent`, user `vscode`) are placeholders.

## 1. Repo layout

| Piece | Pattern |
| --- | --- |
| Host | Workbench and product repos are siblings (`~/dev/<repo>`), with no nested `.mnt/` |
| Agent container | Every repo, the workbench included, bind-mounted read-write at `/opt/<repo>`; default working dir `/opt/<workbench>` |
| Inner services | Same `/opt/<repo>` paths, so sibling-relative paths resolve identically on the host, in the agent, and in inner services |
| Product repos | Path deps and workspaces point at siblings (`../imp-rs`), never at workbench-specific paths |
| Overrides | `docker/.env` (gitignored) + committed `docker/.env.example`; `*_REPO` vars with `../../<repo>` defaults (relative to `docker/compose.yml`, i.e. agent-container paths) |

## 2. Agent container

The WSL host runs exactly **one** container: the agent container, under the
host user's rootless Podman. Claude Code, the primary toolchain (e.g.
Bun), git, and every workbench script run inside it.

| Piece | Pattern |
| --- | --- |
| Image | `docker/agent/Dockerfile` (+ `containers.conf`, `storage.conf`, `entrypoint.sh`). Installs podman, podman-docker (`docker` → podman), uidmap, passt, fuse-overlayfs, netavark/aardvark-dns, crun, catatonit, docker-compose v2, the toolchain, and the agent CLIs |
| User | Non-root `vscode` uid 1000. `/etc/subuid` / `subgid` give it every other id in the outer namespace (`1:999`, `1001:64535`) so nested rootless Podman can map users |
| Marker env | e.g. `<WORKBENCH>_AGENT=1`, so scripts know they're inside; also `XDG_RUNTIME_DIR` and `DOCKER_HOST=unix://$XDG_RUNTIME_DIR/podman/podman.sock` |
| PID 1 | `catatonit` → entrypoint that first deletes Podman's per-boot state (`/tmp/storage-run-<uid>`, `$XDG_RUNTIME_DIR`), which a restart doesn't clear because `/tmp` isn't a tmpfs (otherwise: "boot ID differs"), then starts `podman system service --time=0` on that socket, then `sleep infinity` |
| Run flags | `--userns=keep-id`, `--device /dev/fuse`, `--device /dev/net/tun`, `--security-opt label=disable`, `--security-opt unmask=/proc/sys`. **Never `--privileged`** |
| Volumes | Named volumes for inner Podman storage (`~/.local/share/containers`), agent home state (e.g. `~/.claude` with `CLAUDE_CONFIG_DIR` pointing there), and heavy caches (`node_modules`). They survive `recreate` |
| Host files | `~/.gitconfig` read-only. No push credentials: pushing stays on the host (`scripts/push`) |
| Ports | Inner services publish into the agent's network namespace; the agent forwards each port to the host's `127.0.0.1` |

`containers.conf` for the nested Podman: `userns = "keep-id"` (inner uid 1000 =
agent `vscode` = host user, so files written to repos stay the user's),
`netns`/`ipcns`/`utsns`/`cgroupns = "host"`, `cgroups = "disabled"`,
`cgroup_manager = "cgroupfs"`, `events_logger = "file"`, `default_sysctls = []`,
`compose_providers = [docker-compose]`. `storage.conf`: overlay driver with
`fuse-overlayfs` as `mount_program`. Use `podman --cgroup-manager=cgroupfs` on the
host too: shells without a systemd user session (e.g. ones a desktop app starts)
otherwise fail builds.

## 3. Inner stack (Compose on nested Podman)

| Piece | Pattern |
| --- | --- |
| File | `docker/compose.yml`, top-level `name: <workbench>`. Run with **docker-compose v2** on the nested Podman API socket (podman-compose mis-expands `${VAR:-default}` in `environment:`) |
| Volumes | YAML anchor lists `${FOO_REPO:-../../foo}:/opt/foo`. Each service gets only what it needs. When workbench sources disagree on a repo's access, mount it read-write. Bind mounts are recursive, so a service mounting `/opt/<repo>` sees the agent's volume mounted under it (one shared `node_modules`) |
| Services | One per server or extra toolchain (e.g. dev server, Rust). Set `user: vscode` and `working_dir`. Images usually come from the owning repo's `docker/Dockerfile.dev` |
| Profiles | On-demand toolchains and sidecars get a named profile; only the default dev servers start without one. No toolbox service for the agent's own toolchain: it runs in the agent container |
| Everything runtime | Devices, env, ports, init/chown steps live in compose (an entrypoint script if needed) |
| Sibling compose files | Sibling repos' own `docker compose` sidecars and `docker buildx build` calls run nested too, via podman-docker on the same socket |

## 4. Scripts

| Script | Pattern |
| --- | --- |
| `scripts/lib/paths.sh` | `WORKBENCH_ROOT`, `CONTAINER_ROOT=/opt`, `DEV_ROOT` (`/opt` in the agent, otherwise the workbench parent), `in_agent_container` (marker env), compose project/file, one var per repo, `to_container_path` (host `~/dev/<repo>/x` → `/opt/<repo>/x`), and `in_agent "$0" "$@"`: on the host, `exec scripts/container exec -w <mapped $PWD> bash /opt/<workbench>/scripts/<self> "$@"`; inside, return |
| `scripts/agent [args…]` | Claude Code in the agent container (via `scripts/container exec`); every argument goes to `claude`, so `--continue` / `--resume` work. Inside the container it runs `claude` directly |
| `scripts/container` | Host only; container lifecycle, never Claude itself. `up` (build image if missing, create/start), `shell` (interactive), `exec [-w dir] cmd…` (non-interactive; what scripts use), `status`, `stop`, `logs`, `build`, `recreate`. A `REPOS` list of siblings to mount (missing ones skipped) and a `PORTS` list |
| `scripts/compose` | `in_agent`, then `docker-compose -p <project> -f docker/compose.yml "$@"`, plus `rebuild <svc>` (build + force-recreate) |
| `scripts/run [-C dir] <agent\|svc> <cmd…>` | On the host, re-exec in the agent with `-C` mapped to `/opt/…`. `agent` runs the command in place; a service name does `up -d --no-recreate <svc>`, then `exec -T -w <dir>` (pass git identity env through) |
| Tool scripts | Start with the `in_agent "$0" "$@"` preamble; per-service runners (`run-in-<svc>.sh`) wrap `scripts/run <svc>` |
| `scripts/push` | Runs on the **host** (credentials live there). Resolve `$DEV_ROOT/<name>`. Skip missing, non-git, detached HEAD, no-`origin`, read-only. Push in dependency order, then the workbench |

Never recreate the agent container or inner services implicitly: an agent
session (possibly the caller) runs inside it. `scripts/container build` then
`recreate` after changing `docker/agent/`; `recreate` after cloning a new
sibling so it gets mounted.

## 5. Agent config and docs

1. `CLAUDE.md` = `@AGENTS.md`. Keep the workbench `AGENTS.md` lean: purpose,
   repo table (`../<repo>`, role, required/optional), "Running things" (agent
   container vs inner services ↔ toolchain, `scripts/run` examples), an
   "Claude sessions" section (`scripts/agent`, volumes, credentials), verify matrix,
   conventions. Move big routing tables into an on-demand `docs/` file.
2. `.claude/settings.json`: `permissions.additionalDirectories` for siblings
   (they're within the user-level working-directory allowance) and an
   allowlist for `scripts/run` / `scripts/compose` read-only verbs. The agent
   container's Claude settings live in its home volume, apart from the host's.
3. Skills: committed relative symlinks
   `.claude/skills/<skill>` → `../../../silentorb-agents/packages/<pkg>/<skill>`
   (and the same under `.agents/skills/` for Cursor). They resolve inside the
   agent too, since siblings keep their relative layout under `/opt`.
4. `.gitignore`: `.claude/worktrees/`, `.claude/settings.local.json`, `.env`.
5. `<workbench>.code-workspace` with `../<repo>` folders for IDE use on the host.
6. Product / domain guidance goes in the repo that owns it.

## 6. Workspaces

A workspace is a focus area: a subset of the repos plus their rules, runners and
verify matrix. Workspaces may overlap.

| Piece | Pattern |
| --- | --- |
| File | `workspaces/<name>/AGENTS.md`: heading line (purpose), "extends the root `AGENTS.md`", repo table, running things, conventions, verify matrix. No per-workspace `CLAUDE.md` or `.claude/` |
| Loading | Sessions always start at the workbench root. A workbench-local skill `.claude/skills/workspace/SKILL.md` (mirrored at `.agents/skills/workspace`) reads `workspaces/<name>/AGENTS.md` on `/workspace <name>`, lists workspaces with no name. `/clear` before switching (no unload) |
| Root `AGENTS.md` | Workspace table plus a routing line: load the workspace listing a repo before editing it. Repo table gets a Workspaces column. Cross-cutting rules (lock-step, CI as dependent) stay at the root; per-focus rules and verify rows move to the workspace |

## Checklist (add or change a sibling repo)

- [ ] `scripts/container` `REPOS` (then `scripts/container recreate`)
- [ ] Inner compose volume anchor(s) and the services that need it
- [ ] `docker/.env.example` override var
- [ ] `scripts/lib/paths.sh` var
- [ ] `scripts/push` list (if writable / published)
- [ ] `.claude/settings.json` `additionalDirectories`
- [ ] `<workbench>.code-workspace` folder
- [ ] Workbench `AGENTS.md` repo table (Workspaces column)
- [ ] The workspace file(s) that cover it: repo table, runners, verify matrix
