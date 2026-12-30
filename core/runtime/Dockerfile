# syntax=docker/dockerfile:1
# Runtime kernel (v0.12 P5.1) — realizes runtime.v1; spawns bot/agent workloads. The DockerBackend
# (default) talks to /var/run/docker.sock over the SOCKET API (requests_unixsocket), exactly like
# main's runtime-api — so it needs NO docker CLI and NO daemon; the compose mounts the socket + sets
# DOCKER_NETWORK. The K8sBackend (RUNTIME_BACKEND=k8s, used by deploy/helm) shells out to `kubectl`,
# which is why the static binary below is bundled — inert for the docker/process paths.
# Build context: runtime/ (pyproject.toml + uv.lock + src/ + kubectl/).
# kubectl: only invoked by the K8sBackend (RUNTIME_BACKEND=k8s) and the chart's hooks; inert for the
# docker/process backends. Built from the published Kubernetes modules in kubectl/go.mod rather than
# downloaded, because the 1.38.0 release binary carries golang.org/x/net 0.63.0 (CVE-2026-97044, fixed
# in 0.64.0) and no kubectl release has the fix yet. kubectl/README.md says when to go back.
# kubectl is supported within one minor version of the API server, so 1.38 covers API servers 1.37 to
# 1.39. Older clusters rely on the K8sBackend keeping to core v1 calls every cluster serves:
# `create -f -`, `get pod(s)`, `delete pod`.
FROM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS kubectl
WORKDIR /src
COPY kubectl/go.mod kubectl/go.sum kubectl/main.go ./
# The build tags are the release binary's. go.sum pins every module's hash; GOTOOLCHAIN=local keeps the
# compiler the one in the pinned image.
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOTOOLCHAIN=local go build -mod=readonly -trimpath \
      -tags selinux,notest,kustomize_disable_go_plugin_support,grpcnotrace \
      -ldflags "-s -w -X k8s.io/component-base/version.gitVersion=v1.38.0+quorum -X k8s.io/component-base/version.gitMajor=1 -X k8s.io/component-base/version.gitMinor=38" \
      -o /out/kubectl . \
    && /out/kubectl version --client

FROM python:3.12-slim@sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76

RUN set -eux; \
    apt-get update; apt-get upgrade -y --no-install-recommends; \
    apt-get install -y --no-install-recommends ca-certificates; \
    rm -rf /var/lib/apt/lists/*

COPY --from=kubectl /out/kubectl /usr/local/bin/kubectl

# uv via PyPI (ghcr.io is unreachable in this build env) — pinned for deterministic resolves, at a
# release past the advisories fixed in 0.11.15.
RUN pip install --no-cache-dir uv==0.13.4

ENV UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app/src \
    PATH=/opt/venv/bin:$PATH

WORKDIR /app

COPY pyproject.toml uv.lock ./
# --no-dev: the dev group (pytest) is host-side test tooling, not a runtime dep. The production group is
# the ASGI server, locked like every other package: nothing is installed outside uv.lock.
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-install-project --no-dev --group production

COPY src ./src

EXPOSE 8090
# python -m runtime_kernel → uvicorn over create_app(Runtime(DockerBackend(), default_registry())).
CMD ["python", "-m", "runtime_kernel"]
