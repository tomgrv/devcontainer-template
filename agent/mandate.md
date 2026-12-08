<!-- @format -->

# Mandate: devcontainer-template

Status: **Unverified**. Drafted from repository evidence (README, `src/default/devcontainer-template.json`, workflows). Items marked **Missing** are not to be filled in by an agent.

| Section             | Content                                                                                                                                                                                                                            |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mission             | A Dev Container template built on `tomgrv/devcontainer-features`, so a new project starts with the common environment (README). Source: evidence.                                                                                  |
| Functional scope    | `src/default` template (base image + `ai-coding`, `githooks`, `gitutils`, `gitversion`), its tests and publishing workflow. Source repository for `devcontainer-terraform`.                                                        |
| Responsibilities    | Keep the template buildable (`test-templates.yaml`); publish to GHCR only when asked (`publish-templates.yml` is `workflow_dispatch` only, decided by the owner 2026-12-04, recorded in project notes, not yet in a decision record). |
| Explicit exclusions | **Missing**. The features themselves belong to `tomgrv/devcontainer-features`.                                                                                                                                                     |
| Decision authority  | **Missing**. Working assumption: the human owner; the Chief of Staff is the coordinating agent role in `.governance/prompts/chief-of-staff.md`.                                                                                                                                                                                |
| Reporting           | **Missing**. Working assumption: the human owner, via the project chat, in the master-prompt format.                                                                                                                                        |
| Owned repositories  | `tomgrv/devcontainer-template`.                                                                                                                                                                                                    |
| Expected outcomes   | **Missing**. See [roadmap](./roadmap.md).                                                                                                                                                                                          |
