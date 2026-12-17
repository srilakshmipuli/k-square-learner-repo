# Day 3 notes — Proving ClaimDesk can be rebuilt from code (Terraform)

## Objective

Show that anyone (Ramesh's engineer Kavya) can rebuild the ClaimDesk server
from the repo's Terraform files alone, that a hand-made change ("drift") is
caught and reverted by `terraform plan`, and measure how long a clean rebuild
takes.

## Environment

- Cloud: AWS lab account, region `ap-south-1`
- Working host: course VM, folder `~/day3/server`
- Starting state: `terraform state list` showed 3 lines — the Ubuntu AMI
  lookup (data source), the EC2 server, and the security-group "door"

## Job A — a home for claim documents (S3 bucket)

**My guess before planning:** the server and the door already exist and
Terraform remembers them in its state file, so adding one bucket to the files
should make the plan add exactly **1** thing.

``` text
$ terraform plan
Plan: 1 to add, 0 to change, 0 to destroy.
```

``` text
$ terraform apply
Apply complete! Resources: 1 added.
# the output printed the bucket name: claimdesk-documents-… (AWS appends a
# unique ending; my VM session reset before I could copy the full name)
```

**Why Terraform did not build the server again:** Terraform keeps a state
file (`terraform.tfstate`) that records everything it created. `plan` compares
three things — the code, the state file, and the real world — and only
proposes changes for differences. The server in the code matches the state,
so it is left alone; the bucket is new, so it is "1 to add".

**Why claim documents belong in a bucket, not on the server's disk:** the
server is disposable — Job C proves that deleting and rebuilding it is
routine, and anything on its disk dies with it. An S3 bucket has its own
lifecycle, is durable on its own, and stays private by default. Code rebuilds
infrastructure; it does not bring data back.

## Job B — somebody left the door open (drift)

Opened port 80 to the whole internet by hand, as the "colleague":

``` bash
aws ec2 authorize-security-group-ingress --group-id $(terraform output -raw door_id) --protocol tcp --port 80 --cidr 0.0.0.0/0
```

- Result: `"Return": true`, and the app opened on my phone with Wi-Fi off
  (with the expected not-secure warning, since the lab uses `http`).

Monday check — what `terraform plan` showed:

``` text
$ terraform plan
~ the door (in-place change)     - 0.0.0.0/0 (the hand-made rule removed)
Plan: 0 to add, 1 to change, 0 to destroy.
```

Then `terraform apply` closed the door, and a final `terraform plan` showed
"No changes". The phone could no longer open the page.

**What drift is:** the real infrastructure no longer matches what the code
says it should be, because somebody changed it outside the code (console,
CLI, another tool). Terraform calls it out on the next `plan`.

**Why it happens in real companies:** emergency hotfixes done directly in the
console at 2 a.m., people experimenting, different teams using different
tools against the same account, and no rule that the code is the only way in.

**Close it or ask first?** My answer: close it first — an internal app open
to the whole internet is an active exposure — and tell the team immediately
afterwards. At a real client I would first check who made the change and
why: if it turned out to be an emergency fix that something still depended
on, closing it outright could break that thing, so I would confirm with the
change owner or the change ticket before reverting. Then I would make the
code the only way to change access, so the next `plan` is always quiet.

## Job C — the handover test (delete everything, rebuild as Kavya)

1. `terraform destroy` in `~/day3/server` — destroyed 3 things: server, door,
   bucket. (In this lab that is safe; at a client you never do this without a
   written yes.)
2. Fresh copy as Kavya:
   `git clone --branch day-03-start https://github.com/ayushrajsd/k-square-learner-repo ~/handover`
3. `cp ~/day3/server/storage.tf ~/handover/server/` — needed because my
   Job A file was never committed to Git; a file only I have is not handed
   over. This is the handover lesson of the day.
4. Copied `terraform.tfvars.example` to `terraform.tfvars` and put my
   laptop's current IP in place of `YOUR_IP` (from
   https://checkip.amazonaws.com).
5. `terraform init`, then:

``` text
$ time terraform apply
Plan: 3 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 3 added.
```

**Timing:** about five minutes from starting `apply` to ClaimDesk answering
on the new address. (The exact `real` seconds were recorded in the VM
session, which reset before I could copy them.)

6. Waited ~5 minutes, opened the new `app_url` (Chrome warned again — new
   address, `http`) — ClaimDesk was back. `GET /claims` → **Try it out** →
   **Execute** returned `[]`.

**What came back and what did not:** the server, the door, and the bucket all
came back from code in about five minutes. The
claims I added this morning did not — `GET /claims` was `[]`. Code is not a
backup of data: the database lived on the server's disk, and the server was
destroyed.

**How a real client keeps data safe across rebuilds:** keep data out of the
replaceable layer — managed databases (RDS) with automated backups and
snapshots, persistent volumes instead of instance disks, object storage with
versioning, and tested restore runbooks.

## Job D (extra) — reading a dangerous plan

Added `app_env = "demo"` to `terraform.tfvars`.

**My guess before planning:** a replacement (`-/+`), not an in-place change —
the setting feeds the server's startup configuration, which cannot be edited
on a running machine.

``` text
$ terraform plan
-/+ must be replaced
Plan: 1 to add, 0 to change, 1 to destroy.
```

I did **not** apply it. Undid the line with `sed -i '$d' terraform.tfvars`,
and the plan went back to "No changes".

**Why such a small change forces a replacement:** `app_env` feeds the EC2
instance's startup script (`user_data`), and Terraform cannot change that on
a running instance — it must destroy the instance and create a new one. The
database lives on that server, so every claim would have been destroyed with
it. One word in a settings file, one very big effect — which is why you read
the plan before typing `yes`.

## Key learnings

- Terraform's state file is how it knows what already exists; `plan` only
  shows the difference between code, state, and reality.
- A resource defined in code but living outside Git is a handover failure —
  `storage.tf` had to be copied by hand, which Kavya could never have known.
- Drift is detectable and reversible only because the code is the source of
  truth; `terraform plan` is the drift detector, `apply` is the fix.
- Rebuilding infrastructure from code takes minutes; recovering data needs
  backups designed in advance.
- Read every plan before `yes` — a one-word variable change can mean
  "destroy the server".

## Completed checks

- [x] My Job A plan said 1 to add
- [x] I caught the open door with `terraform plan` and closed it
- [x] ClaimDesk opened again after the rebuild, from `~/handover`
- [ ] Field report filled in as `days/day-03/report.md` in my fork
- [ ] AI Companion conversation finished
- [ ] Everything deleted: `~/handover/server`, `~/day3/warmup`, VM powered off
