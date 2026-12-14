# Both stages start from Chainguard's Wolfi base: glibc, few packages, patched
# daily, so the venv is built against the libc and the Python it runs on.
# The image is pinned by digest: a tag can move to other content. Dependabot
# (docker) updates the digest.
# Not cgr.dev/chainguard/python: its free tags (latest, latest-dev) follow the
# newest Python minor (3.15 today), and pyproject.toml pins 3.14.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:4e576f566f8cc4dba371eeb9fc83e919c39287a4ef70262ae1ecf02067db224d AS builder

# git fetches lmc-openbdf, a git dependency until it is on PyPI; builder only.
RUN apk add --no-cache python-3.14 uv git

WORKDIR /app
# uv uses the Python of the image, the one the runtime stage installs too.
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy \
    UV_PYTHON=/usr/bin/python3.14 UV_PYTHON_DOWNLOADS=never

# Manifests first: the dependency layer is reused until uv.lock changes.
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

COPY alembic.ini ./
COPY alembic/ alembic/
COPY app/ app/

# Runtime: Python only, no uv, no pip, no git.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:4e576f566f8cc4dba371eeb9fc83e919c39287a4ef70262ae1ecf02067db224d

RUN apk add --no-cache python-3.14

WORKDIR /app
COPY --from=builder /app /app

# The image's nonroot user, numeric so k8s runAsNonRoot can verify it.
USER 65532:65532
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
