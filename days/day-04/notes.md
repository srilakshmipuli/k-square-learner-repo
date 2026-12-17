# Day 4 — Kubernetes Application Lifecycle Management

## Objective

Version the ClaimDesk application (v1 and v2), publish both to Docker Hub,
deploy v1 on Kubernetes with two replicas, then exercise the core
application-lifecycle operations: rolling update, rollback, manual scaling
and self-healing — verifying data and behaviour at every step.

## Environment

- Compute: fresh AWS EC2 Ubuntu instance (`ip-172-31-8-20`), work done over
  SSH in `/home/ubuntu/k-square-learner-repo/claims-app`
- Local cluster: **kind** (Kubernetes-in-Docker), created in class:
  `kind create cluster --name sri`
- Cluster check:

  ``` text
  NAME                STATUS   ROLES           AGE     VERSION
  sri-control-plane   Ready    control-plane   6m12s   v1.31.2
  ```

- Registry: Docker Hub, images published as `srilakshmipuli/claimdesk`
- Tooling installed on the fresh instance: Docker, kubectl, kind

**Why a cluster at all?** In Days 1–3 the app ran as a single Docker
container: if it died, the site died, and scaling meant hand-running more
containers. Kubernetes is the layer that keeps a *declared* number of
healthy copies running, replaces broken ones, rolls out new versions without
downtime and gives all copies one stable address. Today we exercise each of
those jobs deliberately.

---

## Task 1 — Build and Publish Version 1 (v1)

### What we did

- Restored a clean `claims-app/Dockerfile` (the Day 1 multi-stage solution),
  since the repo's `main` had it renamed to `Dockerfile.old` with leftover
  merge-conflict markers (`<<<<<<<`) at the top, which break `docker build`.
- Built and verified:

  ``` bash
  docker build -t claimdesk:v1 .
  docker images                          # claimdesk:v1 — 252MB
  docker run --rm claimdesk:v1 whoami    # appuser (not root)
  ```

- Ran it against Postgres on a user-defined Docker network:

  ``` bash
  docker network create claimnet
  docker run -d --name claims-db --network claimnet \
    -e POSTGRES_USER=claims -e POSTGRES_PASSWORD=claims -e POSTGRES_DB=claims \
    postgres:16-alpine
  docker run -d --name claimdesk --network claimnet -p 8000:8000 \
    -e DATABASE_URL=postgresql://claims:claims@claims-db:5432/claims \
    claimdesk:v1
  ```

- Tested the endpoints:

  ``` text
  GET  /health  -> {"status":"ok"}
  GET  /claims  -> []                       (empty list, correct on a fresh DB)
  POST /claims  -> JSON with "id":1, "status":"submitted"
  GET  /claims  -> the created claim, description in ORIGINAL case
  ```

- Published: `docker login` → `docker tag claimdesk:v1
  srilakshmipuli/claimdesk:v1` → `docker push`.

### Why we did this

- **Tag `v1`:** the whole point of Day 4 is to move between *versions*. A
  version only exists if it has a name. `v1` becomes the known-good baseline
  we later roll back to.
- **Run before publish:** an image that was never run is a guess. Testing
  GET and POST *before* pushing guarantees we publish a working artifact,
  not a broken one.
- **Push to a registry:** a local image lives only on the VM that built it.
  Kubernetes nodes pull images from a registry — without the push, the
  cluster later has nothing to deploy. This is the same pattern as Day 1
  (ECR) and Day 2; today the registry is Docker Hub.

### How it works

- **Multi-stage build:** stage 1 (`AS build`) installs pip packages into a
  throwaway layer; stage 2 copies *only* the finished packages plus our code
  onto a clean `python:3.12-slim`. Build tools never reach the final image —
  that is why it is 252 MB instead of ~1.75 GB, and why it has a smaller
  attack surface.
- **Non-root user (`USER appuser`):** if an attacker escapes the app
  process, they land as an unprivileged user, not root of the container.
- **`HEALTHCHECK`:** Docker calls `/health` every 30s. `/health` answers
  without touching the database, so it reports *process alive*, which is
  exactly what a health check should say.
- **Configuration by environment:** the app reads `DATABASE_URL` from an
  environment variable (pydantic-settings). The *same image* runs against a
  local DB, a Docker DB or the Kubernetes DB — only the env var changes.
  This is the 12-factor principle that makes one artifact promotable
  through environments.
- **The shared network:** inside the `claimnet` network, Docker's embedded
  DNS resolves the container name `claims-db`, so the URL host is
  `claims-db` — the same "name instead of IP" idea Kubernetes Services use.

---

## Task 2 — Build and Publish Version 2 (v2)

### What we did

- Code change in `app/main.py`, function `list_claims` — descriptions
  returned by `GET /claims` are lowercased:

  ``` python
  @app.get("/claims", response_model=list[Claim])
  def list_claims(limit: int = 50):
      with get_conn() as conn:
          rows = conn.execute("SELECT * FROM claims ORDER BY id DESC LIMIT %s", (limit,)).fetchall()
      for row in rows:
          row["description"] = row["description"].lower()
      return rows
  ```

- Built, tagged, pushed:

  ``` bash
  docker build -t claimdesk:v2 .
  docker tag claimdesk:v2 srilakshmipuli/claimdesk:v2
  docker push srilakshmipuli/claimdesk:v2
  ```

- Verified: `GET /claims` now returns `"rear bumper damage, parking lot"`
  (lowercase) on v2, while v1 returns `Rear Bumper Damage, Parking Lot`.

### Why we did this

- **A visible, harmless behavioural change:** to *see* a rolling update and
  a rollback work, the two versions must answer differently. Lowercasing is
  trivial to spot in a curl, breaks nothing, and gives v1/v2 clearly
  different fingerprints.
- **Both versions live in the registry:** the assignment's end state —
  Docker Hub holds v1 *and* v2. Keeping the old version published is what
  makes instant rollback possible later; nothing needs to be rebuilt.

### How it works

- **Images are immutable snapshots:** the code change does not edit v1 —
  `docker build` produces a *second* image with its own ID. v1 keeps
  answering exactly as before; that immutability is what makes
  "roll back to the previous image" safe.
- **Tags are pointers:** `v1` and `v2` are labels on two different image
  IDs in the same repository. Deployments reference a tag; changing which
  tag a Deployment points at is the entire mechanism of a rolling update.
- **Where the change sits:** only `GET /claims` transforms the rows;
  POST stores what was sent and `GET /claims/{id}` returns it as stored.
  The change is in the read path only — which is why the *stored* data is
  untouched and later tasks can rely on the original text coming back
  under v1.

---

## Task 3 — Deploy Version 1 on Kubernetes

### What we did

- **Secret** (the repo's `main` no longer ships the Secret in `config.yaml`,
  so it was created directly):

  ``` bash
  kubectl create secret generic claimdesk-secret \
    --from-literal=POSTGRES_PASSWORD=<db-password> \
    --from-literal=DATABASE_URL='postgresql://claims:<db-password>@postgres:5432/claims'
  ```

  (Password redacted here; on the VM it was an alphanumeric value, identical
  in both places.)

- **Recreated `k8s/postgres.yaml`** (missing from `main`): a Deployment for
  `postgres:16-alpine` (user/db `claims`, password injected from the Secret,
  `emptyDir` storage) plus a ClusterIP Service named `postgres` on 5432.
- **`k8s/app.yaml`:** image → `srilakshmipuli/claimdesk:v1`, `replicas: 2`,
  env wired from ConfigMap/Secret, `ENABLE_CRASH_ENDPOINT: "true"`.
- Deployed in strict order:

  ``` bash
  kubectl apply -f k8s/config.yaml      # ConfigMap
  kubectl apply -f k8s/postgres.yaml
  kubectl get pods -w                   # wait for postgres Running
  kubectl apply -f k8s/app.yaml
  kubectl get pods -o wide
  ```

  ``` text
  claimdesk-54fb6cd6bf-qs9n2    1/1   Running
  claimdesk-54fb6cd6bf-rfv85    1/1   Running
  postgres-78b4c95cd6-7pgvt     1/1   Running   10.244.0.5
  ```

- Verified via `kubectl port-forward svc/claimdesk 8080:80`: POST created
  claim id 1; `GET /claims` and `GET /claims/1` returned it with the
  description in **original case** — the v1 signature.

### Why we did this

- **Secrets out of Git:** the database password must reach the Postgres pod
  and the app must receive its full connection URL, but neither belongs in
  a Git file. A Secret holds both; `kubectl create secret` puts it in the
  cluster API, and Git never sees it.
- **Database before app:** the app's first query runs at startup
  (`init_db()` creates the table). If no database is reachable, the pods
  crash-loop. Deploying config → database → app removes that race.
- **Two replicas:** one copy is a single point of failure. With 2, the
  Service keeps serving while one pod is deleted/crashed — which Task 7
  proves.
- **v1 specifically:** the lifecycle story needs a *starting* version. We
  deploy v1 first so the update to v2 later is a real version change.

### How it works

- **Desired state, not commands:** `kubectl apply` does not "install" an
  app; it files a *declaration* ("2 pods with this image") with the API
  server. Controllers continuously reconcile reality toward that
  declaration — this single idea explains every later task.
- **Deployment → ReplicaSet → Pods:** the Deployment object owns a
  ReplicaSet (template hash `54fb6cd6bf` is in every pod name), and the
  ReplicaSet owns the actual pods. Changing the pod template creates a *new*
  ReplicaSet — remember this for Task 4.
- **How the app finds the database:** the Service named `postgres` gets a
  DNS entry via cluster DNS (kube-dns/CoreDNS). Inside the cluster,
  hostname `postgres` resolves to the Service's virtual IP, which
  load-balances to the Postgres pod. Pod IPs are ephemeral; the *name* is
  the stable contract — the same reason the app's `DATABASE_URL` says
  `@postgres:5432` and not an IP.
- **Secret → environment:** `secretKeyRef`/`configMapKeyRef` mount the
  values as env vars at container start. The pod never needs the password
  on disk, and rotation means re-creating pods, not re-building images.
- **`port-forward`:** opens a tunnel from our laptop port (8080) through
  the API server to *one chosen pod*. It is a debug tool, not production
  routing — and because it is pinned to one pod, it dies when that pod
  dies (we hit this repeatedly).
- **Why the description case matters here:** the original-case output is
  positive proof we deployed v1 and not v2 — version verification by
  behaviour, not by trust.

---

## Task 4 — Perform a Rolling Update (v1 → v2)

### What we did

``` bash
kubectl set image deployment/claimdesk claimdesk=srilakshmipuli/claimdesk:v2
```

(`deployment/claimdesk` = the Deployment; the second `claimdesk` = the
container name in the pod template.)

Watched with `kubectl get pods -w` and monitored with:

``` bash
kubectl rollout status deployment/claimdesk
kubectl get deployment claimdesk -o wide      # IMAGE column now :v2
kubectl rollout history deployment/claimdesk
```

Observed sequence:

1. New pods (new ReplicaSet hash) went `ContainerCreating → 1/1 Running`
   **while the old pods were still serving**;
2. only then did old `claimdesk-54fb6cd6bf-*` pods flip to `Terminating`;
3. at no moment were all pods down.

Result: `deployment "claimdesk" successfully rolled out`; `GET /claims`
returned the description **lowercase**; claim `id:1` still present.

### Why we did this

- Shipping a new version by deleting everything and starting fresh would
  mean an outage. The rolling update is Kubernetes' answer: replace pods
  gradually so capacity never drops to zero.
- `kubectl set image` is the surgical command for exactly one field — the
  image — leaving everything else in the manifest untouched.

### How it works

- **A new ReplicaSet is born:** changing the image changes the pod
  template, so the Deployment creates a second ReplicaSet (new hash). The
  update is really a *handover between two ReplicaSets*.
- **Surge and unavailable:** the Deployment's strategy defaults to
  `maxSurge: 25%` and `maxUnavailable: 25%`. With `replicas: 2` that means
  it may run 3 pods briefly (one extra) and never takes more than ~1 below
  capacity. It scales the new RS up, waits for the new pod to pass
  readiness, then scales the old RS down — in small steps until the new RS
  has all 2 replicas and the old RS sits at 0.
- **Readiness is the gate:** a new pod only counts as available when its
  container reports ready. That is what prevents traffic from reaching a
  half-started pod.
- **Why data survived:** only app pods were replaced. The Postgres
  Deployment was untouched, so its pod — and the `emptyDir` holding the
  data — stayed alive. State survived because we *didn't* touch the thing
  holding state, not because app pods carry state (they don't).

---

## Task 5 — Perform a Rollback (v2 → v1)

### What we did

``` bash
kubectl rollout undo deployment/claimdesk
deployment.apps/claimdesk rolled back
```

Watched pods, then verified:

``` text
$ kubectl get deployment claimdesk -o wide    # IMAGE column back to :v1
$ kubectl describe pod <claimdesk-pod> | grep Image
    image: srilakshmipuli/claimdesk:v1
$ curl localhost:8080/claims
    "description": "Rear Bumper Damage, Parking Lot"   <- original case
```

### Why we did this

- v2 is "defective" by the task's fiction. Real teams ship a bad build;
  the fastest safe response is returning to the last known-good version —
  not debugging under pressure at 2 a.m. Rollback is that muscle.

### How it works

- **History is free:** every template change created a ReplicaSet, and
  Deployments keep old ReplicaSets (`revisionHistoryLimit`, default 10)
  scaled to 0. `rollout undo` simply scales the *previous* ReplicaSet back
  up and the current one down — the same rolling handover as Task 4, in
  reverse. No rebuild, no pull of anything new (v1 was already on Docker
  Hub and cached on the node).
- **Evidence in the pod names:** after the undo, pods named
  `claimdesk-54fb6cd6bf-*` reappeared — the *same hash as Task 3*. That is
  the old ReplicaSet coming back, direct proof the mechanism is
  ReplicaSet-based.
- **Same data guarantee:** app pods were replaced, Postgres was not, so
  claim id 1 survived again.

---

## Task 6 — Perform Manual Scaling

### What we did

``` bash
kubectl scale deployment/claimdesk --replicas=5
deployment.apps/claimdesk scaled
```

`kubectl get pods -w`: three new pods appeared; final state
`claimdesk 5/5 5 5`, all pods `1/1 Running`, app reachable through the
Service.

``` bash
kubectl scale deployment/claimdesk --replicas=1
```

Four pods flipped to `Terminating` one by one while one pod
(`claimdesk-54fb6cd6bf-xh54c`) kept `Running`; final state `1/1 1 1`.
Then, on the single replica:

``` text
POST /claims -> {..., "id":2, "status":"submitted"}   # "Created While Scaled To One"
GET  /claims -> both claims (id 2 and id 1)
```

### Why we did this

- Traffic is not constant: more requests need more copies, quiet hours need
  fewer (and save money). Manual scaling is the baseline skill; the
  HorizontalPodAutoscaler later automates the same field.
- Proving the app *works* at 1 replica (a real POST) matters more than
  seeing pods exist — scale-down must not break function.

### How it works

- **Scale = edit one number:** `--replicas` rewrites `spec.replicas` in the
  Deployment. The ReplicaSet controller sees "desired 5, actual 2" and
  creates 3 pods from the *same template*. No new image, no new ReplicaSet
  — pod names kept the same `54fb6cd6bf` hash throughout.
- **Scale-down is graceful:** the controller picks pods to remove and puts
  them in `Terminating`; the pod gets a grace period (default 30s) to
  finish in-flight requests before SIGKILL. Existing pods are never all
  killed at once — one keeps serving.
- **The Service absorbs the churn:** `svc/claimdesk` constantly watches for
  pods with label `app: claimdesk` and load-balances across whoever is
  currently Ready. Pods can come and go underneath it; clients only ever
  know the Service.
- **Postgres note:** we scaled only the *stateless* app. Scaling a database
  is a different problem entirely (replication, not just replicas) — and
  the app's data lives in the postgres pod, untouched today.
- **Operational lesson recorded:** a curl to host port 8000 hit the leftover
  Task-1 Docker container, not the cluster — always verify through the
  Service path (port-forward 8080), and clean up stray containers so they
  cannot impersonate the app.

---

## Task 7 — Demonstrate Kubernetes Self-Healing

### What we did

Scaled back to three replicas, then broke the app in two different ways.

**Part A — delete a pod:**

``` bash
kubectl delete pod claimdesk-54fb6cd6bf-s8vlx
kubectl get pods -w
```

The ReplicaSet noticed 3 → 2 and immediately created a **brand-new pod with
a new name** (`ContainerCreating → 1/1 Running`, `RESTARTS 0`).

**Part B — crash a container:**

``` bash
curl -i -X POST localhost:8080/admin/crash
curl: (52) Empty reply from server
```

The app process killed itself (`os._exit(1)` — enabled by
`ENABLE_CRASH_ENDPOINT=true`) mid-request. The same pod came back
`1/1 Running` with **`RESTARTS 1`** (`describe` shows
`Last State: Error, Exit Code: 1`).

**Recovery verified with zero manual action:**

``` text
curl /health -> {"status":"ok"}
curl /claims -> both claims (id 2 and id 1) still served
```

### Why we did this

- Pods and containers *will* die in production (OOM, bugs, node loss). The
  task asks whether the platform heals without a human pager. We simulated
  the two most common failure shapes on purpose, so the healing is
  demonstrated, not assumed.

### How it works

- **Two healers, two levels:**

  | | Pod deleted (Part A) | Container crashed (Part B) |
  |---|---|---|
  | Healed by | **ReplicaSet controller** (control plane) | **kubelet** (on the node) |
  | Result | **New Pod object**: new name, new IP, `RESTARTS 0` | **Same pod**, container restarted, `RESTARTS 1` |
  | Reacts to | actual ≠ desired replica count | container process exited |
  | Level | Deployment ("keep N replicas") | Node ("this container must run") |

- **Part A mechanism:** the ReplicaSet controller continuously compares
  `spec.replicas` with the pods it owns. A missing pod is just a gap to
  fill — it creates a fresh pod from the template. New pod = new name, new
  IP, clean start (empty `RESTARTS` counter), because it is a *different
  object*, not a repaired one.
- **Part B mechanism:** the pod object is a sandbox that stays alive while
  its containers restart. When the process exits, the **kubelet** — the
  agent on every node — restarts it because every pod's default is
  `restartPolicy: Always`. The `RESTARTS` counter increments; the pod name
  and IP do not change. Repeated crashes trigger exponential back-off
  (CrashLoopBackOff) so a truly broken container doesn't spin forever.
- **Why the two differ in cost:** a new pod is a full reshuffle (scheduling,
  image pull or cache, DNS) — seconds. A container restart is local to the
  node — often under a second. Kubernetes picks the smallest sufficient
  response automatically.
- **Connection reset = demo working:** curl error 52 is the server
  vanishing mid-response — exactly what `os._exit(1)` does. The next curl
  succeeded because the Service routed to a healthy pod (or the same pod
  after restart) — resilience visible from the client's side.
- **Databases don't get this treatment here:** we only deleted/crashed
  *stateless* app pods. The Postgres pod's data lives in `emptyDir`
  (Day 2 showed what happens when that pod dies: data loss). Persistent
  storage for the database is the remaining production gap.

---

## Key Learnings

- **Declarative model:** everything today was a change to a *declared*
  state (image tag, replica count) followed by controllers converging
  reality to match. No imperative "fix it" steps anywhere.
- **ReplicaSets are the versioned units:** new image → new ReplicaSet;
  rollback → previous ReplicaSet resurrected. Pod-name hashes made every
  transition visible.
- **The Service is the stability layer:** one name and virtual IP over
  interchangeable pods — clients never address pods directly.
- **State and statelessness are separated on purpose:** app pods died
  repeatedly today and lost nothing, because all state sat in the
  (untouched) Postgres pod. Production still needs persistent storage for
  that pod.
- **Verify by behaviour:** lowercase vs original case was our version
  detector; claim `id:1` surviving was our data-integrity detector. Each
  task ended with evidence, not assumptions.
- **Small tool honesty:** `port-forward` is a debug tunnel pinned to one
  pod and dies with it; rerun it after any pod churn.

## Completed Checks

- [x] v1 built, run, tested (GET + POST), pushed to Docker Hub
- [x] v2 built (lowercase `GET /claims`), tested, pushed — both tags live
- [x] kind cluster up; Secret configured; PostgreSQL running and reachable
- [x] v1 deployed with 2 replicas behind `svc/claimdesk`; claim created and
      retrieved through port-forward
- [x] Rolling update v1 → v2 observed pod-by-pod, no downtime; lowercase
      verified; existing claim preserved
- [x] Rollback v2 → v1 via `kubectl rollout undo`; original case verified
- [x] Manual scaling 2 → 5 → 1 with service continuously available
- [x] Self-healing demonstrated both ways (pod replacement and container
      restart) with the difference documented
- [ ] Commit this notes file (and the recreated `k8s/postgres.yaml`,
      updated `k8s/app.yaml`) to the GitHub fork
