<!-- @format -->

# Architecture

Status: **Unverified**.

- `src/default/`: `devcontainer-template.json` (id `default`, version 1.0.0), `README.md`, `.devcontainer/devcontainer.json` pulling `ai-coding`, `githooks`, `gitutils`, `gitversion` at `:11` from `ghcr.io/tomgrv/devcontainer-features`.
- Root `.devcontainer/` is this repo's own dev environment, with the same features.
- Workflows: `test-templates.yaml` (builds and starts each template on PRs touching `src/**`), `publish-templates.yml` (manual, GHCR), plus workflows synced from `devcontainer-features`.
- GitHub template-generation of this repo squashes branches; see `devcontainer-terraform` notes.
