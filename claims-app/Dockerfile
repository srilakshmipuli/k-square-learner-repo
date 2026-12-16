# Day 1 start: this works on a laptop, but it is not ready for production.
# Today's task is to find what is wrong with it and fix it.
# Multi-stage build.
# Stage 1 (builder) does the installing: pip downloads, unpacks wheels.
# Stage 2 (runtime) gets only the finished result — no pip work, no build
# tools, no caches. If a dependency ever needs gcc to compile, it goes here
# in the builder stage and the final image stays small.

# ---------- Stage 1: builder ----------
FROM python:3.12-slim AS builder

# Build dependencies into an isolated virtualenv that we can copy wholesale
ENV VIRTUAL_ENV=/opt/venv
RUN python -m venv $VIRTUAL_ENV
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---------- Stage 2: runtime ----------
FROM python:3.12-slim

# Don't write .pyc files, stream logs straight out
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# Pull in just the built virtualenv. Same Python version and same paths in
# both stages, so the venv works as-is in the runtime image.
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /app
COPY app/ app/
COPY scripts/ scripts/

# Run as an unprivileged user, not root
RUN useradd --create-home appuser
USER appuser

EXPOSE 8000

# Docker checks liveness itself; /health answers without the database.
# The slim image has no curl, so use Python's standard library.
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

