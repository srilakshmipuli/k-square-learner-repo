# Day 2 — ClaimDesk Kubernetes Deployment on AWS EKS

## Objective

Push the optimized ClaimDesk Docker image to Amazon ECR, configure the
Kubernetes manifests, deploy ClaimDesk and PostgreSQL to an Amazon EKS
cluster, verify application connectivity, and test pod self-healing and
database persistence.

## Environment

-   Cloud provider: AWS (`ap-south-1`, Mumbai), account `904854373513`
-   Management host: AWS EC2 Ubuntu (`ip-172-31-15-139`, default VPC) — all
    `aws`/`kubectl` commands ran here over SSH
-   EKS cluster: **`claimdesk-eks`**, created with the AWS CLI (cluster IAM
    role `claimdesk-eks-cluster-role`, node group `claimdesk-nodes`)
-   Worker nodes: 2 nodes (Amazon Linux 2023):

    ``` text
    ip-192-168-23-220.ap-south-1.compute.internal
    ip-192-168-93-143.ap-south-1.compute.internal
    ```

-   Node IAM role: `claimdesk-eks-node-role` with
    `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy` and
    `AmazonEC2ContainerRegistryReadOnly` (the last one is what lets nodes
    pull from a private ECR repository)
-   ECR repository:
    `904854373513.dkr.ecr.ap-south-1.amazonaws.com/claimdesk`
-   Application directory: the repo's `claims-app/` folder on the EC2 host

## 1. Verified the Optimized Image and Pushed It to Amazon ECR

Verified the local image details before pushing (from the Day 1 work):

-   `claimdesk:before`: 1.75 GB (456 MB compressed)
-   optimized image: 269 MB (64.6 MB compressed), multi-stage
-   Container user (`docker run --rm claimdesk:day1 whoami`): `appuser`
    (not root)
-   `HEALTHCHECK` on `/health` built into the image

Authenticated Docker with ECR, tagged the image with the ECR URI and
pushed it:

``` bash
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)

aws ecr create-repository --repository-name claimdesk --region $AWS_REGION
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin "$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com"
docker tag claimdesk:day1 "$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/claimdesk:latest"
docker push "$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/claimdesk:latest"
```

The push ended with a `digest: sha256:...` line. Note: the image was pushed
with the tag **`latest`** (repository tag mutability: `Mutable`), so the
manifest below points at `:latest`. A versioned tag such as `:day1` would be
the better habit going forward.

## 2. Debugged `InvalidImageName` and Updated the Kubernetes Manifests

The first `kubectl apply` left both app pods in `InvalidImageName` while the
Postgres pod was fine:

``` text
claimdesk-7b559979d4-77sk9   0/1   InvalidImageName
claimdesk-7b559979d4-cghlx   0/1   InvalidImageName
postgres-5b8785d7fd-724xw    1/1   Running
```

**Root cause:** the Day 1 helper command
`sed -i "s/YOUR_PROJECT_ID/$(gcloud config get-value project)/"` was written
for Google Cloud. On the EC2 host there is no `gcloud`, so the project ID
substituted to an empty string and the image address became
`asia-south1-docker.pkg.dev//claimdesk/claimdesk:day1` — the double slash
makes the reference unparseable, so Kubernetes failed before even attempting
a pull.

### Updates made

1.  **`k8s/config.yaml`**: replaced `CHANGE_ME` in both
    `POSTGRES_PASSWORD` and `DATABASE_URL` with an alphanumeric database
    password (the two values must match).
2.  **`k8s/app.yaml`**:
    -   set `replicas: 2` for high availability;
    -   replaced the whole Google image line with
        `904854373513.dkr.ecr.ap-south-1.amazonaws.com/claimdesk:latest`.
3.  **`k8s/postgres.yaml`**: verified it deploys `postgres:16-alpine` with
    `emptyDir: {}` mounted at `/var/lib/postgresql/data` and a ClusterIP
    Service named `postgres` on port `5432`.

Verified nothing was left to fill:
`grep -rn "CHANGE_ME\|YOUR_PROJECT_ID" k8s/` printed nothing.

## 3. Deployed to EKS

Applied the manifests in order (settings and database first, then the app):

``` bash
kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml
kubectl apply -f k8s/app.yaml
```

``` text
configmap/claimdesk-config created
secret/claimdesk-secret created
deployment.apps/postgres created
service/postgres created
deployment.apps/claimdesk created
service/claimdesk created
```

The broken `InvalidImageName` pods did not need to be deleted: applying the
corrected `app.yaml` created a new ReplicaSet that replaced them
automatically. All 3 pods reached `Running`, with the two app replicas on
different nodes:

``` text
$ kubectl get pods -o wide
NAME                        READY   STATUS    RESTARTS   AGE     IP               NODE
claimdesk-64f79646b5-5t4wb  1/1     Running   0          9m31s   192.168.29.240   ip-192-168-23-220.ap-south-1.compute.internal
claimdesk-64f79646b5-x4fbr  1/1     Running   0          9m35s   192.168.90.84    ip-192-168-93-143.ap-south-1.compute.internal
postgres-5b8785d7fd-724xw   1/1     Running   0          15m     192.168.15.192   ip-192-168-23-220.ap-south-1.compute.internal
```

## 4. Port-Forwarding, Seeding, and API Verification

1.  Started the tunnel in terminal 1 (it stays busy while running):

    ``` bash
    kubectl port-forward svc/claimdesk 8080:80
    ```

2.  In terminal 2, installed `httpx` (seed.py needs it) and seeded the
    database:

    ``` bash
    python3 -m pip install --user httpx
    python3 scripts/seed.py http://localhost:8080
    curl http://localhost:8080/claims
    ```

3.  Verified all 4 sample claims were created and returned:

    -   `Priya Nair` (`MM-POL-10234`, motor)
    -   `Arjun Mehta` (`MM-POL-20981`, health)
    -   `Fatima Shaikh` (`MM-POL-31877`, property)
    -   `Rahul Verma` (`MM-POL-40112`, travel)

Bonus check: `curl localhost:8080/info` repeatedly — the `host` field
alternates between the two pod names, showing the Service load-balancing
across replicas.

## 5. Self-Healing and Ephemeral Storage Tests

### Test A: Deleted one ClaimDesk app pod

``` bash
kubectl delete pod claimdesk-64f79646b5-5t4wb
kubectl get pods -o wide
```

-   The ReplicaSet automatically created a replacement,
    `claimdesk-64f79646b5-9brbg`, already `Running 1/1` at **6 seconds** old
    (fast because the image was already cached on that node). It landed on
    `ip-192-168-23-220.ap-south-1.compute.internal` — the node whose pod
    slot had just been freed.
-   The surviving replica `claimdesk-64f79646b5-x4fbr` kept serving on the
    other node (`ip-192-168-93-143`), so `GET /claims` never failed during
    the gap. The new pod has a new name and IP — which is why clients use
    the Service name, not pod IPs.

### Test B: Deleted the Postgres database pod

``` bash
kubectl delete pod postgres-5b8785d7fd-724xw
kubectl get pods -o wide
curl http://localhost:8080/claims
```

``` text
$ kubectl get pods -o wide
# (paste your actual output here: a NEW postgres-* pod appears automatically)

$ curl localhost:8080/claims   ->  []   (HTTP 200)
```

-   Kubernetes replaced the database pod automatically (a new
    `postgres-*` pod started on its own), and `GET /claims` returned `[]`.
-   **Why:** `k8s/postgres.yaml` uses `emptyDir: {}`, which is ephemeral
    storage tied to the pod's lifecycle. Deleting the pod wiped all 4
    seeded claims. Kubernetes restores the process (the Deployment), not
    the data.

## 6. Key Learnings

-   The image reference must be fully valid before Kubernetes does anything:
    a `sed` with an empty variable produced a double slash and
    `InvalidImageName` — the failure happens at parse time, before any pull.
-   On AWS the image address is
    `<account-id>.dkr.ecr.<region>.amazonaws.com/<repo>:<tag>`, and the tag
    in the manifest must match the tag actually pushed to ECR.
-   EKS worker nodes need an ECR-pull permission
    (`AmazonEC2ContainerRegistryReadOnly`) on their node IAM role to pull
    from a private repository, otherwise pods end in `ImagePullBackOff`.
-   Kubernetes Deployments with `replicas: 2` automatically replace failed
    or deleted app pods within seconds, and the other replica keeps serving
    — no downtime.
-   `emptyDir` volumes do not persist data across pod restarts/deletions;
    persistent storage (EBS via a PVC, or Amazon RDS) is required for
    databases in production.
-   Never commit `k8s/config.yaml` with real passwords to Git.

## 7. Completed Checks

-   [x] Build the optimized multi-stage image and push it to Amazon ECR
    (`claimdesk:latest`).
-   [x] Verify the 2 EKS worker nodes are `Ready` and the node IAM role has
    ECR pull permissions.
-   [x] Update `k8s/config.yaml` and `k8s/app.yaml` (`replicas: 2`, ECR
    image URI) and clear the `InvalidImageName` failure.
-   [x] Deploy `config.yaml`, `postgres.yaml`, and `app.yaml` to EKS; all
    3 pods `Running` across 2 nodes.
-   [x] Seed 4 sample claims via `port-forward` and verify `GET /claims`.
-   [x] Verify app pod self-healing (replacement in ~6 s) and observe the
    `emptyDir` data loss when the Postgres pod was deleted.
-   [ ] Commit `claims-app/Dockerfile`, `claims-app/.dockerignore`,
    `claims-app/k8s/app.yaml`, and this notes file to the GitHub fork
    (excluding `k8s/config.yaml` — it holds the password).
-   [ ] Delete the EKS cluster when finished to avoid AWS charges
    (~$0.10/hour for the control plane):
    `kubectl delete service claimdesk`, then
    `aws eks delete-nodegroup --cluster-name claimdesk-eks --nodegroup-name claimdesk-nodes --region ap-south-1`,
    `aws eks delete-cluster --name claimdesk-eks --region ap-south-1`, and
    `aws ecr delete-repository --repository-name claimdesk --force`; stop
    or terminate the EC2 management host as well.
