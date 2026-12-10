# Architecture

The infrastructure separates computational execution,
containerization, orchestration, and result persistence.

Components:

1. Python computational workload
2. Docker image
3. Docker Compose configuration
4. Kubernetes Namespace
5. Kubernetes Job
6. PersistentVolumeClaim

The demonstrated deployment used local Docker Desktop Kubernetes.

The deployment is not a cloud production environment.
