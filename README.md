# radar-source-fixtures

Test fixtures for [Radar](https://github.com/skyhook-io/radar)'s workload source detection: which code repository and commit a running image was built from, and which GitOps revision deployed it.

- `app/` — a tiny container. `.github/workflows/build.yml` builds it the way different teams do (BuildKit provenance, OCI labels, both, neither, inherited base labels, `DD_GIT_*` env, multi-arch, dirty checkout, remote Git context, plain `docker build`, classic builder) and pushes each variant to `ghcr.io/koala-tests/radar-source-fixtures/<variant>`.
- `deploy/` — Kustomize manifests used by Argo CD and Flux test applications.
- `charts/fixture-app` — a Helm chart used by a Flux HelmRelease from Git and an Argo CD multi-source app.
- `noise/` — unrelated files changed to advance the repository without touching `deploy/` (monorepo case).

Nothing here is production code.
