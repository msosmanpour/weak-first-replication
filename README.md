# Weak First Replication

A computational research infrastructure project demonstrating
containerized execution and reproducible computational workflows.

## Engineering Overview

This project demonstrates practical implementation of:

- Python-based computational workloads
- Docker image construction
- Docker Compose
- Linux container execution
- Non-root container configuration
- Kubernetes Jobs
- Kubernetes Namespaces
- PersistentVolumeClaims
- Git and GitHub version control

## Container Infrastructure

The application is packaged into a Docker image and executed
through a controlled container environment.

Docker Compose provides the container orchestration configuration.

## Kubernetes Deployment

The demonstrated Kubernetes deployment includes:

- A dedicated Kubernetes namespace
- A PersistentVolumeClaim
- A Kubernetes Job
- Persistent result storage

The deployment was executed on a local Docker Desktop Kubernetes cluster.

## Execution Evidence

The recorded deployment completed successfully.

The Kubernetes Job reached Complete status.
The PersistentVolumeClaim reached Bound status.
Seven expected output artifacts were verified in persistent storage.

## Security

The public repository is intended for technical review.

Private databases, unpublished research datasets, credentials,
and private execution backups are excluded.

## Scope

This repository demonstrates the engineering infrastructure
and containerized execution workflow.

It does not claim that all underlying research experiments
or the complete simulation pipeline are publicly reproduced.

## Author

Mohammad Shovan Osmanpour

GitHub: https://github.com/msosmanpour
Website: https://azhinai.ir
