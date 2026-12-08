<!-- @format -->

# Dependencies and interfaces

Status: **Unverified**.

| Dependency                      | Direction  | Interface                                                  | Evidence                       |
| ------------------------------- | ---------- | ---------------------------------------------------------- | ------------------------------ |
| `tomgrv/devcontainer-features`  | upstream   | features at `:11` on GHCR; synced workflows and stubs      | `devcontainer.json`, open PR 7 |
| GHCR                            | platform   | template packages; first publish creates private packages  | `publish-templates.yml`        |
| `tomgrv/devcontainer-terraform` | downstream | Terraform modules generate repositories from this template | its README                     |
