# silentorb-agents-workbench

Multi-repo workbench orchestration patterns. **Installing this package enables
its skills** and the standing defaults below.

## Standing defaults (whenever installed)

These apply without the user asking, unless the project already uses a different
deliberate layout or the user opts out.

### Sibling layout, one agent container

- Related repos are **sibling checkouts** (`../<repo>`) of the workbench on the
  host and are never nested in the workbench tree.
- The host (WSL) runs a single rootless Podman **agent container**
  (`scripts/agent`, image `docker/agent/`). Agents (Claude Code, OpenCode), the
  primary toolchain, git, and every workbench script run inside it. Every repo,
  the workbench included, is mounted at `/workspaces/<repo>`, so
  sibling-relative paths resolve the same everywhere.
- Everything else (dev servers, extra toolchains, sidecars, CI images) runs in
  the **inner stack** `docker/compose.yml`, on the agent's own rootless Podman
  (Podman-in-Podman, never `--privileged`) via docker-compose v2 on its API
  socket. `docker` in the agent is podman, so sibling repos' `docker` scripts
  run nested too. Inner containers default to `userns=keep-id`, so files they
  write stay the host user's.
- Scripts work from the host too: they call `in_agent` (`scripts/lib/paths.sh`)
  to re-exec inside the agent container, starting it if needed.
  `scripts/run` takes `agent` or an inner service name. Overrides live in
  `docker/.env`.
- Pushing stays on the host (`scripts/push`); the agent has no push
  credentials. Don't stop or recreate the agent container or inner services
  without asking: an agent session may be running in it.

### Agent-doc routing

- Product / domain agent docs live in the **sibling repo that owns them**
  (prefer that repo's `AGENTS.md` / `docs/`).
- Workbench-root docs cover **orchestration only** (repo table, services,
  scripts, verify matrix pointers). Large on-demand indexes go in `docs/`,
  not the always-loaded `AGENTS.md`.
- `CLAUDE.md` contains only `@AGENTS.md`.

Concrete repo tables and verify commands stay in the **consuming** workbench
`AGENTS.md`.

## Skills

| Trigger | Skill |
| --- | --- |
| Creating or maintaining a multi-repo workbench env (agent container image, inner Compose services, `scripts/agent` / `scripts/run` / `scripts/compose` / `scripts/push`, sibling repo list, agent-doc routing) | [workbench-env](./workbench-env/SKILL.md) |
