# Day 5 — Autoscaling the app (HPA & VPA) and moving the database to AWS RDS with Terraform

## Objective

Two production-readiness jobs in one day:

1. Stop scaling the ClaimDesk deployment by hand — let the
   **Horizontal Pod Autoscaler (HPA)** change the replica count and the
   **Vertical Pod Autoscaler (VPA)** right-size the containers, both driven by
   live resource metrics.
2. Replace the throwaway in-cluster Postgres with a managed
   **AWS RDS PostgreSQL** instance, created declaratively with Terraform
   (security group + DB subnet group included), instead of clicking in the
   console.

---

## Part 1 — Horizontal Pod Autoscaler (HPA)

### What it is

The HPA watches real resource usage and increases or decreases the **number of
pods** behind a Deployment/ReplicaSet so the average utilisation stays near a
target. More load → more replicas; quiet period → fewer replicas and a smaller
bill. This automates exactly what we did manually on Day 4 with
`kubectl scale`.

### Two prerequisites that make it work

- **Metrics Server** must be installed in the cluster — it is the component
  that collects actual pod CPU/memory numbers. Without it the HPA has nothing
  to read and shows `unknown` targets.
- **Resource `requests`** must be set on the container. HPA computes
  utilisation as *usage ÷ request*; if the request is missing there is no
  denominator, so no percentage can be calculated.

### Commands used

``` bash
# Imperative way: target 50% CPU, allow 1..5 replicas
kubectl autoscale deployment claimdeploy --cpu-percent=50 --min=1 --max=5

# Current state + how far from the target we are
kubectl get hpa

# Live view and full detail (conditions, events, metrics)
kubectl get hpa -w
kubectl describe hpa claimdeploy
```

### HPA manifest used

``` yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: claimdeploy-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: claimdeploy
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

`scaleTargetRef` points at the Deployment (not at pods) — the HPA edits the
Deployment's replica count, and the ReplicaSet does what it always does.
`minReplicas`/`maxReplicas` are the guard rails so a spike can neither drop us
to zero nor runaway-bill us.

---

## Part 2 — Vertical Pod Autoscaler (VPA)

### What it is

The VPA leaves the replica count alone and instead adjusts the **CPU and memory
`requests`/`limits`** of the containers, learning from observed and historical
consumption. It answers "are the pods sized correctly?" rather than "how many
pods do we need?".

### The three update modes

| Mode | Behaviour |
| :--- | :--- |
| `Off` | Recommendation only — computes right-sized values, touches nothing |
| `Initial` | Applies recommendations to pods **as they are (re)created** |
| `Auto` | Evicts running pods so they come back with the new resource sizes |

### VPA manifest used

``` yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: claimdeploy-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: claimdeploy
  updatePolicy:
    updateMode: "Auto"
```

### Checking it

``` bash
kubectl get vpa                     # recommendations + status
kubectl describe vpa claimdeploy-vpa
```

### The one clash to avoid

If HPA and VPA are both in `Auto` and both react to **CPU**, they fight:
HPA adds pods to spread load, VPA inflates the request of the remaining pods —
the utilisation percentage moves for both of them at once and the loop never
settles. Safe combination: HPA on CPU + VPA in `Off` mode, so the VPA acts as a
sizing advisor while the HPA does the scaling.

---

## HPA vs VPA at a glance

| | HPA | VPA |
| :--- | :--- | :--- |
| Changes | How **many** pods run | How **big** each pod is |
| Reacts to | Load spread across pods | Per-container usage patterns |
| Fits best | Stateless apps with variable traffic | Single-instance / stateful workloads that need right-sizing |
| Cost to the workload | Pods appear and disappear, seamlessly | `Auto` mode recreates pods to apply new sizes |
| Together | Never scale the same metric (e.g. CPU) with both on `Auto` | Keep VPA on `Off` as a recommendation engine next to an HPA |

---

## Part 3 — AWS RDS via Terraform

### Goal

Day 4's Postgres ran inside the cluster with `emptyDir` storage — data died
with the pod. The fix: a managed **Amazon RDS PostgreSQL** instance, created
from Terraform files so it can be reproduced, versioned and destroyed
cleanly. Networking is part of the same code: a dedicated security group
(`aws_security_group.rds`) and a DB subnet group.

### Terraform workflow

``` bash
terraform init      # 1. download providers / initialise backend
terraform validate  # 2. catch syntax + config errors early
terraform plan      # 3. dry-run: preview every add/change/destroy
terraform apply     # 4. actually create the resources
terraform output    # 5. read back the values we need (e.g. the RDS endpoint)
```

### What the code creates

- **`aws_security_group.rds`** — inbound rule on port **5432** only, and only
  from trusted sources (e.g. the Kubernetes worker nodes / the EC2 security
  group). The database is unreachable from the internet by construction.
- **`aws_db_subnet_group`** — the list of VPC subnets RDS is allowed to launch
  into (RDS needs subnets from at least two AZs).
- **`aws_db_instance`** — the managed PostgreSQL instance itself: engine
  version, instance class, storage, credentials and whether it is publicly
  reachable.

---

## Troubleshooting — the `terraform apply` that seemed frozen

The browser terminal sat on
`aws_security_group.rds: Still creating... [14m00s elapsed]` and stopped
scrolling. What we established:

1. **Refreshing the tab destroys nothing.** A reload only repaints the
   terminal in the browser — the Terraform process on the EC2 instance and the
   AWS resources it is creating continue regardless.
2. **Check from a second EC2 Instance Connect tab** whether the process is
   really alive:

   ``` bash
   ps aux | grep terraform
   ```

3. **Check the AWS side directly** to see whether the security group already
   landed:

   ``` bash
   aws ec2 describe-security-groups --region eu-central-1 \
     --query "SecurityGroups[*].[GroupId,GroupName]" --output table
   ```

4. **Never `kill -9` terraform.** A hard kill can leave a stale state lock
   behind and a half-applied change. If it must be stopped: `Ctrl+C` or
   `kill -TERM <pid>` (graceful), then run `terraform plan` afterwards — plan
   reads the state file and shows exactly which resources are still missing.

Takeaway: "terminal looks stuck" and "apply failed" are different claims —
verify the process and the real infrastructure before acting on either.

---

## Key Learnings

- **Scaling has two axes.** HPA moves horizontally (more/fewer pods), VPA
  moves vertically (bigger/smaller pods). Knowing which axis the workload needs
  is the decision; the manifests are the easy part.
- **Requests are the contract everything measures against.** HPA percentages,
  VPA recommendations and scheduler placement all depend on `requests` being
  set honestly.
- **Metrics Server is the fuel for autoscaling.** No metrics server → HPA
  cannot compute anything.
- **Don't automate the same metric twice.** HPA + VPA both on CPU in `Auto`
  mode fight each other; run VPA in `Off` mode as an advisor instead.
- **Terraform's state file is the source of truth.** `plan` after an
  interruption tells you the real remaining work — and the state lock exists
  precisely so two applies can't collide, which is why it must be released
  gracefully (TERM, not KILL).
- **Infra as code pays off on bad days too:** when the apply looked frozen, we
  could independently inspect both the process (`ps`) and the infrastructure
  (`aws ec2 describe-security-groups`) and reconcile them with `plan`.

## Completed Checks

- [x] Metrics Server present; `claimdeploy` containers declare resource
      requests (HPA preconditions)
- [x] HPA created via `kubectl autoscale` (50% CPU, 1–5 replicas) and via
      manifest (`minReplicas: 2`, `maxReplicas: 6`); status read with
      `kubectl get hpa` / `describe`
- [x] VPA manifest written for `claimdeploy` with all three update modes
      understood (`Off` / `Initial` / `Auto`)
- [x] HPA-vs-VPA differences and the shared-metric conflict documented
- [x] Terraform `init → validate → plan → apply → output` run for the RDS
      stack (security group on 5432, DB subnet group, `aws_db_instance`)
- [x] Frozen-looking apply diagnosed safely: process checked in a second tab,
      SG verified with the AWS CLI, no `kill -9` used
- [ ] Commit these notes alongside the Terraform files
