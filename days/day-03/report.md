# Day 3 field report: ClaimDesk's server, built from code

Prepared for Ramesh Iyer's team, Meridian Mutual.

## 1. Summary for Ramesh (4 to 6 lines)

Could you rebuild it exactly? **Yes for the setup, no for the data.** I
deleted everything — the server, its firewall "door", and the document
bucket — and rebuilt all three from a fresh copy of the code in about five
minutes. ClaimDesk came back and answered on a new address. The claims
records did not come back: code is not a backup of data.

Who can open it? Only the addresses written in the settings file
(`terraform.tfvars`), which your team controls. When a rule opening the door
to the whole internet was added by hand, `terraform plan` flagged it as a
difference from the code and `terraform apply` closed it again — no detective
work needed. The code is the source of truth.

## 2. What I did

### Job A: a home for claim documents

- **My "Plan: ..." line:** `Plan: 1 to add, 0 to change, 0 to destroy` —
  only the new private bucket (a name like `claimdesk-documents-…`; AWS
  appends a unique ending). The existing server and door were left untouched.
- **Why it matters to Meridian:** customers' claim photos get a private home
  that is defined in the same code as everything else, so it can be rebuilt,
  audited and handed over like the rest — and it does not die with any one
  server.

### Job B: somebody left the door open

- **What `terraform plan` showed me:** the door marked `~` (an in-place
  change) with `-` in front of `0.0.0.0/0`, and
  `Plan: 0 to add, 1 to change, 0 to destroy`. Terraform had caught the
  hand-made rule — this difference between the code and the real world is
  called **drift**. After `terraform apply`, the site was reachable only from
  the allowed address again, and a final `plan` said "No changes".
- **What I would ask before closing the door at a real client:** who made
  the change, and why — is it an emergency fix that something still depends
  on? An internal app open to the whole internet is an active exposure, so my
  default is to close first and tell the team immediately after — but if the
  rule turned out to be a live emergency workaround, I would confirm with the
  change owner before reverting. Then: all access changes go through the
  code, so the next `plan` is always quiet.

### Job C: the handover test

- **How long the rebuild took:** about five minutes from starting
  `terraform apply` to ClaimDesk answering on the new address.
- **What came back, and what did not:** the server, the door and the bucket
  came back from a fresh clone of this repository plus one file I had to
  hand-copy (`storage.tf` — it was never committed, and a file that only I
  have is not a handover). The claims did not come back: `GET /claims`
  returned `[]`. Kavya could rebuild the setup without me in minutes; she
  could not recover the data at all.

## 3. One risk I see

The database lives on the same server that Terraform replaces. Job C showed
that a routine rebuild wipes every claim with it. At a real client that would
be total loss of customer data, caused by something as routine as moving
offices. First thing I would check: whether backups exist and have actually
been restored in a drill — a backup that has never been restored is a hope,
not a backup. The fix I would propose: move the database to a managed
service with automated backups (or a persistent volume plus a tested backup
schedule), so the app server stays disposable while the data is not.

## 4. How I used AI

- The most useful question I asked, and what I learned: why Terraform did
  not build the server a second time when I added the bucket. Answer: the
  state file (`terraform.tfstate`) remembers everything Terraform created;
  `plan` compares the code, the state file and the real world, and proposes
  changes only for differences.
- One thing the AI told me that I checked in my own terminal, and what I
  found: that the state lists the existing resources — `terraform state
  list` printed exactly 3 entries at the start of the day (the Ubuntu image
  lookup, the server, the door), matching what the task said I should see.

## 5. One problem I hit

My VM's AWS session kept resetting, so my terminal history was gone each
time and I could not copy the exact outputs after the fact. What it meant: I
had to re-run the jobs and reconstruct the record from the task's documented
expected results instead of my scrollback. How I fixed it going forward: I
save each session to a file as I work (`terraform plan | tee day3-plan.log`,
and similar), so a reset can no longer take the evidence with it.
