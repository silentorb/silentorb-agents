# silentorb-agents

Installable agent skill packages for Silent Orb projects.

Packages use `package.json` (name + semver) as lightweight metadata and publish
as **OCI artifacts** to GHCR. Installing a package into a project enables its
skills — follow that package’s `AGENTS.md`.

## Packages

| Package | Concern |
| --- | --- |
| [`silentorb-agents-publishing`](./packages/silentorb-agents-publishing/) | How agent changes are saved and published |
| [`silentorb-agents-planning`](./packages/silentorb-agents-planning/) | How agents author plans for human review (dual audience, objective analysis) |
| [`silentorb-agents-workbench`](./packages/silentorb-agents-workbench/) | Multi-repo workbench patterns (agent container, nested Compose stack, push scripts, agent-doc routing) |

## Install (consumer)

Suggested Dev Container recipe (ORAS bake under `/opt/silentorb-agents/`,
committed `.agents/skills` symlinks, and root `AGENTS.md` file links):
[docs/container-installation.md](./docs/container-installation.md). That guide
is a shared pattern for one common use case, not a definitive install contract.

**Silent Orb workbenches** (silentorb, aura, imp): consume the sibling checkout
directly — committed relative symlinks `.claude/skills/<skill>` (and
`.agents/skills/<skill>`) → `../../../silentorb-agents/packages/<package>/<skill>`
(no ORAS install; the workbench's agent container mounts this repo at
`/workspaces/silentorb-agents`, so the links resolve there too). From the
silentorb workbench root, verify with
`scripts/run -C ../silentorb-agents agent env DRY_RUN=1 bash pack/pack.sh`.

## Publish (maintainers)

On a `v*` git tag, CI pushes each `packages/*` artifact to
`ghcr.io/silentorb/<package-name>:<version>` using ORAS.

Local dry-run (no registry push; needs `jq`):

```bash
DRY_RUN=1 bash pack/pack.sh
```

Pre-CI packer **container** smoke (builds `pack/Dockerfile`, runs one ephemeral
container, removes it). Default `DRY_RUN=1`. Needs Docker (or podman-docker)
and a repo path the container engine can see for the bind mount. GitHub
Actions, a normal host checkout, and a workbench agent container (its nested
Podman sees the agent's `/workspaces` paths) are fine. Under
docker-outside-of-docker, set `HOST_REPO_PATH` (or `SILENTORB_AGENTS_REPO`) to
the host path of this repo, or use bare `pack.sh` above instead:

```bash
bash pack/docker-pack.sh
```

Local push (needs `oras`, `jq`, and GHCR auth):

```bash
echo "$GITHUB_TOKEN" | oras login ghcr.io -u USERNAME --password-stdin
DRY_RUN=0 bash pack/pack.sh
```

## License

MIT — see [LICENSE](./LICENSE).
