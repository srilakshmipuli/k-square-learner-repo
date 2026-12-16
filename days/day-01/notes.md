# Day 1 notes — ClaimDesk in production shape

## Image size before and after (`docker images`)

| | before (starter Dockerfile) | after (my Dockerfile) |
|---|---|---|
| Base image | `python:3.12` (full) | `python:3.12-slim` |
| Build | single stage | multi-stage (builder → runtime) |
| Size | **1.75GB** | **269MB** |
| Compressed size | 456MB | 64.6MB |

**Why it was so big:** `docker history` showed ~90% of the old image was the
base image itself — ~843MB of compilers and `-dev` libraries (gcc, make...),
~202MB of git/mercurial/openssh and ~65MB of build tools. My actual app code
was 74KB. The full `python:3.12` image exists to *build* Python from source,
not to run an app.

## What my Dockerfile does now

- **Multi-stage build.** Stage 1 (builder) installs `requirements.txt` into a
  virtualenv at `/opt/venv`. Stage 2 copies in only that finished venv plus
  `app/` and `scripts/`. Everything pip does — downloads, unpacking, any
  compiling — stays in stage 1 and never ships. In `docker history` of the
  final image there is no `pip install` layer at all, just
  `COPY /opt/venv` (70.4MB).
- **Only the needed files.** `.dockerignore` keeps `tests/`, `k8s/`, `.git`,
  caches and local junk out of the build context.
- **Non-root user.** `RUN useradd --create-home appuser` then `USER appuser`.
- **Health check.** `HEALTHCHECK --interval=30s --timeout=3s CMD python -c
  "import urllib.request; urllib.request.urlopen('http://localhost:8000/health',
  timeout=2)" || exit 1` — Python stdlib, because the slim image has no curl.
  `/health` answers without the database, so it measures process liveness.
- **Faster rebuilds.** `requirements.txt` is copied and installed before the
  app code, so editing code no longer re-installs dependencies.

## Proof it works

- `docker run --rm claimdesk:day1 whoami` → `appuser` (not root)
- `docker inspect --format '{{.State.Health.Status}}'` → `healthy`
- Against a real Postgres: `GET /health` → ok, `GET /ready` → ready,
  `POST /claims` creates a claim, `GET /claims` lists it.

## Registry

Pushed to Docker Hub: `srilakshmipuli/claims:latest` and
`srilakshmipuli/claims:day1`, digest `sha256:cfa3371859b7...`,
~65MB compressed (was 456MB).
