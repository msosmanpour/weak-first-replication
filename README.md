# Weak First Replication

**Containerized research workflow infrastructure using Python, Docker, Docker Compose, and Kubernetes.**

This repository presents the public engineering and deployment documentation for a computational research workflow. It focuses on the software-infrastructure work: packaging a workload, defining container execution, orchestrating a batch job, and retaining generated outputs in persistent storage.

The repository is an infrastructure and implementation reference. It is not, by itself, a claim that the complete underlying research simulation, all source datasets, or every scientific result can be independently reproduced from this public release.

## Engineering scope

- Python-based computational workload packaging
- Docker image configuration
- Docker Compose service configuration
- Kubernetes Namespace, Job, and PersistentVolumeClaim manifests
- Persistent storage for generated results
- Git/GitHub version control and release history
- SHA-256 checksums for integrity checking of selected artifacts
- Technical documentation of architecture, deployment, reproducibility scope, and security considerations

## Repository layout

```text
.
├── README.md
├── docker/
│   └── Dockerfile
├── compose.yaml
├── deploy/
│   └── kubernetes/
│       ├── namespace.yaml
│       ├── results-pvc.yaml
│       └── article3-analysis-job.yaml
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DOCKER.md
│   ├── KUBERNETES.md
│   ├── REPRODUCIBILITY.md
│   ├── SECURITY.md
│   └── LICENSE-NOTICE.md
└── examples/
    └── README.md
```

## Container workflow

The project includes a Dockerfile and a Docker Compose configuration. The Docker documentation describes the intended image/build configuration and its relationship to the computational workload.

The complete private build context and research inputs are not included in this public repository. Therefore, the Dockerfile and Compose configuration should be treated as configuration references unless the required application source, dependency lock, tests, and input files are separately made available. A successful standalone build from this repository alone is not claimed.

## Kubernetes deployment

The Kubernetes manifests define:

1. A dedicated namespace (`shovan-article3`).
2. A PersistentVolumeClaim for result storage.
3. A Kubernetes Job that runs the containerized analysis workload.

A recorded local deployment on Docker Desktop Kubernetes completed successfully. The Job reached `Complete`, the PersistentVolumeClaim reached `Bound`, and the post-run check found all seven expected output artifacts in the persistent results directory.

This is evidence of a successful local Kubernetes batch-job execution. It is not a claim of deployment to a managed cloud cluster, a highly available production cluster, or a multi-node environment.

## Reproducibility and evidence boundaries

The public materials document the container and orchestration configuration and summarize a recorded execution. Private research datasets, database contents, unpublished source material, and confidential execution backups are intentionally excluded.

The recorded container run should not be interpreted as a full rerun of the original simulation or as resolution of research-data provenance questions. See [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) for the scope and limitations of the available evidence.

## Documentation

- [System architecture](docs/ARCHITECTURE.md)
- [Docker configuration](docs/DOCKER.md)
- [Kubernetes deployment](docs/KUBERNETES.md)
- [Reproducibility and evidence scope](docs/REPRODUCIBILITY.md)
- [Security considerations](docs/SECURITY.md)
- [License notice](docs/LICENSE-NOTICE.md)

## Security and data handling

Do not commit credentials, access tokens, private datasets, database files, personal information, or private execution backups. Review the security documentation and inspect every file before adding it to the public repository.

## Author

**Mohammad Shovan Osmanpour**

- GitHub: [@msosmanpour](https://github.com/msosmanpour)
- Website: [azhinai.ir](https://azhinai.ir)

## License

Refer to [`docs/LICENSE-NOTICE.md`](docs/LICENSE-NOTICE.md). The presence of public source files should not be interpreted as granting reuse rights beyond any license explicitly supplied with the repository.