# Week 11 Containerization & Kubernetes Deployment Evidence

- **Student Name:** Ishan Paudel
- **Student ID:** c7576136
- **Cluster Type Used:** minikube v1.39.0 (Kubernetes v1.37.0, Docker driver on a GitHub-hosted Ubuntu runner). AWS EKS is optional; the AWS account's service control policy denied EKS access and AWS CloudShell could not initialize a Minikube node because of a cgroup error.
- **Container Image Built:** `ccd-k8s-app:v1` (Python 3.12, FastAPI, Uvicorn on port 8000).
- **Pods Running (`kubectl get pods`):** Three healthy replicas, as recorded in the successful run on 19 December 2026.

```text
NAME                                   READY   STATUS    RESTARTS   AGE
ccd-cloud-deployment-95d557b6d-6q27n   1/1     Running   0          6s
ccd-cloud-deployment-95d557b6d-8xpsw   1/1     Running   0          6s
ccd-cloud-deployment-95d557b6d-vsg5z   1/1     Running   0          6s
```

`kubectl get deployment ccd-cloud-deployment`:

```text
NAME                   READY   UP-TO-DATE   AVAILABLE   AGE
ccd-cloud-deployment   3/3     3            3           6s
```

- **Self-Healing Verified (`kubectl delete pod`):** Yes. Deleted `ccd-cloud-deployment-95d557b6d-6q27n`. The Deployment automatically replaced it with `ccd-cloud-deployment-95d557b6d-xltw2`; all three replicas became Ready.

```text
NAME                                   READY   STATUS    RESTARTS   AGE
ccd-cloud-deployment-95d557b6d-8xpsw   1/1     Running   0          13s
ccd-cloud-deployment-95d557b6d-vsg5z   1/1     Running   0          13s
ccd-cloud-deployment-95d557b6d-xltw2   1/1     Running   0          6s
```

- **Cleanup Confirmed (`minikube stop` / `eksctl delete cluster`):** Yes. `minikube stop` stopped one node; `minikube delete` reported "Removed all traces of the \"ccd-week11\" cluster." No cluster containers remained. No EKS cluster was created.

**Verification log:** [Successful Minikube deployment, self-healing and cleanup (GitHub Actions)](https://github.com/The-British-College-Nepal/ishanpaudel10-ccd-2026-week11-exercise/actions/runs/50498934580/job/155817730803).

## Reflection & Observations

1. A container started with `docker run` runs independently. A Kubernetes Deployment with `replicas: 3` uses a ReplicaSet to maintain three pods, automatically creating a replacement if one is deleted. This maintains the desired state rather than relying on manual container recovery.
2. Both probes use `/health` on port 8000 because it is the HTTP health endpoint served by Uvicorn. The readiness probe prevents a pod that is not ready from receiving Service traffic. The liveness probe restarts an unhealthy container after repeated failures.
3. Before deletion, the root route returned the same pod hostname ending in `vsg5z` and `/health` returned `{"status":"ok","pod":"ccd-cloud-deployment-95d557b6d-vsg5z"}`. After deleting the pod ending in `6q27n`, requests returned hostnames ending in `xltw2`, `vsg5z` and `8xpsw`, including the replacement. Different requests may reach different ready replicas; a different hostname is not guaranteed on each refresh. The LoadBalancer Service maps port 80 to the app's port 8000.
4. Minikube is appropriate for learning and testing on a single machine; it avoids AWS EKS control plane and node costs but the operator manages the local cluster. EKS provides a managed Kubernetes control plane, suitable for production workloads, with AWS infrastructure, IAM, networking, and potential compute, storage and load-balancer charges. EKS still requires managing application workloads and capacity.
5. Verified the actual Minikube stop and delete output and checked that no cluster containers remained. In AWS CloudShell, the corrected Docker image built successfully and both `/health` and `/` returned HTTP 200 from a temporary container which was then removed. The attempted CloudShell Minikube profile was deleted and no residual profile container or volume remained. AWS EKS access was explicitly denied by policy, so no EKS resources were provisioned for this exercise and there are no EKS resources from this lab to clean up. Account-wide charges are not verified.
