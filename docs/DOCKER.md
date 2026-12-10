# Docker environment

## Scope

This container is for the statistical reproduction pipeline only. It does not contain the production planner, database, or 365-day simulation engine.

## Design choices

- Python 3.12 slim Debian base.
- Exact direct dependency pin in `requirements.lock`.
- Multi-stage image build with unit tests in the test stage.
- Non-root runtime (`UID/GID 10001`).
- Read-only container root filesystem.
- Read-only inputs baked into the image.
- Writable output mount only.
- Network disabled at runtime.
- All Linux capabilities dropped.
- `no-new-privileges` security option and hardened `/tmp` tmpfs.
- Buildx SBOM and provenance attestations requested by the build workflow.
- Base image tag is resolved to an immutable repository digest before Buildx runs.
- Analysis containers are monitored with a configurable timeout and force-removed during cleanup.

## Requirements

- Docker Desktop with Linux containers/engine enabled.
- Docker Compose v2.
- Buildx available (`docker buildx version`).
- Python Launcher (`py -3`) for host-side validation.

## Safe workflow from PowerShell

The runner defaults to `BuildOnly`. This pulls (or explicitly uses a locally cached digest-pinned base image), builds the image, executes Dockerfile unit tests, records Buildx metadata and creates a build-evidence ZIP. It does **not** run the 100,000-replicate analysis.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\scripts\RUN_DOCKER_ANALYSIS.ps1" -Mode BuildOnly
```

If the base image is already cached locally and registry/CDN downloads are unreliable, explicitly opt into the cached immutable repository digest:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\scripts\RUN_DOCKER_ANALYSIS.ps1" -Mode BuildOnly -UseCachedBaseImage
```

The cached mode does not silently substitute an unverified tag: it requires the local image to expose a valid `python@sha256:...` repository digest and checks that the image is `linux/amd64`.

After the BuildOnly evidence ZIP has been reviewed, perform a short runtime smoke test by pointing `RunOnly` at that exact build-evidence directory:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\scripts\RUN_DOCKER_ANALYSIS.ps1" -Mode RunOnly -BuildEvidencePath "F:\GitHub\shovan-weak-first-replication\results\builds\<RUN_ID>" -BootstrapReplicates 1000
```

The 1,000-replicate setting verifies that the non-root container can read the five packaged inputs, write only to the results mount, finish successfully, and produce hash-verified outputs. It is a short Docker runtime smoke test, not the full 100,000-replicate statistical reproduction and not the original planner simulation. Use `-BootstrapReplicates 100000` only when the full statistical reproduction is deliberately requested.

The default analysis timeout is 240 minutes. It can be adjusted explicitly with `-AnalysisTimeoutMinutes` (1–1440). When the deadline is reached, the runner requests a graceful stop, collects logs, and force-removes the container. `BuildAndRun` is available for a deliberate one-command workflow, but the reviewed `BuildOnly` → `RunOnly` sequence is preferred for auditable work.

The runner does not stage, commit, push, edit source files, or run the original planner simulation.

## Build evidence

Each run is isolated under `results/builds/<RUN_ID>/`. The evidence package records the source hashes, Git branch/HEAD, Docker and Buildx versions, base-image digest, image ID/digest, Compose security configuration, build metadata, and logs. A SHA256 manifest is created before the ZIP archive. Before `RunOnly` starts, the runner revalidates that build-evidence SHA256 manifest and confirms that the actual runtime container image ID matches the recorded build image.

## Manual commands

```powershell
docker info
docker compose version
docker buildx version
```

The script-based workflow is preferred because it records the resolved base-image digest and ties the build evidence to the exact source hashes.

## Outputs

Analysis results are written under `results/builds/<RUN_ID>/` on the host. Existing run directories are not overwritten by `RunOnly`.

## Important distinction

A successful Docker build proves that the analysis environment builds and its tests pass. A successful paired-data analysis re-computes statistics on the five archived CSV files; it does not prove that the original planner simulations can be reproduced. It does not establish unresolved Stage-2 scientific provenance or public-release permission.
