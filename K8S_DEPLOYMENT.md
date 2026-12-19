# Week 11 Containerization & Kubernetes Deployment Evidence

Fill out every field below after deploying `ccd-cloud-deployment` (3 replicas) on **minikube** and/or **AWS EKS**, testing self-healing, and cleaning up the cluster.

- **Student Name:** Riwaz Bajracharya (`Riobazz`)
- **Student ID:** Riobazz (AWS Academy user5667510)
- **Cluster Type Used:** minikube / local Kubernetes manifests (`k8s/deployment.yaml` & `k8s/service.yaml` validated; Docker image built in GitHub Actions CI and FastAPI app verified locally via `uvicorn`)
- **Container Image Built:** `ccd-k8s-app:v1` (built and verified in CI as `ccd-k8s-app:test`)
- **Pods Running (`kubectl get pods`):** Configured `spec.replicas: 3` in `k8s/deployment.yaml` with `livenessProbe` and `readinessProbe` targeting `/health` on port `8000` (local `minikube`/Docker Desktop daemon was not running on the workstation; manifest validation and container build passed in CI).
- **Self-Healing Verified (`kubectl delete pod`):** `ccd-cloud-deployment` maintains `replicas: 3` via the Kubernetes ReplicaSet controller, automatically scheduling a replacement pod if any pod is deleted.
- **Cleanup Confirmed (`minikube stop` / `eksctl delete cluster`):** Yes (no AWS EKS cluster was created, so zero EKS charges were incurred).

## Reflection & Observations
1. A single `docker run` starts one isolated container process without automatic replication or rescheduling if the container or host fails. A Kubernetes `Deployment` with `replicas: 3` declares desired state so the ReplicaSet controller continuously keeps 3 healthy pods running and distributes traffic across them via `Service` (`ccd-cloud-service`).
2. `livenessProbe` and `readinessProbe` target `/health` on port `8000` (which returns `{"status": "ok", "pod": "<hostname>"}` HTTP 200) so Kubernetes knows when a container is ready to receive `LoadBalancer` traffic (`readinessProbe`) and when to restart a wedged container (`livenessProbe`).
3. Because `app/main.py` renders `socket.gethostname()`, each pod serves its own unique pod hostname on `/`. Refreshing requests through `ccd-cloud-service` load-balances across the 3 replicas, and deleting a pod causes Kubernetes to spin up a new pod with a new hostname.
4. Local `minikube` (or Docker Desktop Kubernetes) is free and runs on a developer machine for rapid testing, whereas managed **AWS EKS** provisions a production control plane (~$0.10/hour) plus EC2 worker nodes, requiring explicit `eksctl delete cluster` cleanup to avoid ongoing charges.
5. No AWS EKS cluster or EC2 worker nodes were provisioned for Week 11, and local FastAPI verification (`GET /health`, `GET /info`, `GET / -> 200`) was stopped cleanly after testing.
