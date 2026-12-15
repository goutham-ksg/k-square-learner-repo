# Day 1 notes — ClaimDesk in a production Docker image

## Image size before and after (`docker images`)

| Image | Size | What it is |
|---|---|---|
| claimdesk:before | 1.75GB | starter Dockerfile: full python:3.12 base, everything copied in, installed as root |
| claimdesk:day1 | 252MB | multi-stage build on python:3.12-slim, only app code + runtime packages |

Reduction: ~86%. Why it shrank:
- base image: python:3.12 (full Debian toolchain) -> python:3.12-slim
- multi-stage build: build stage stays behind; runtime copies only the installed
  packages (/install -> /usr/local) and the app/ package
- .dockerignore keeps .git, tests/, k8s/, scripts/, __pycache__, *.pyc out of the image
- pip --no-cache-dir and PYTHONDONTWRITEBYTECODE: no caches or .pyc baked in

## User the image runs as

`docker run --rm claimdesk:day1 whoami`
appuser

`docker inspect --format "{{.Config.User}}" claimdesk:day1` -> appuser (uid 10001).
Not root: a compromised container cannot change system files or install packages.

## Image in the registry

Pushed to Docker Hub (instead of the task's Google Artifact Registry, so the whole
flow ran locally without gcloud):
- image:   docker.io/gouthameppili/claimdesk:day1
- digest:  sha256:cc980f486e1df1041691a2513bc638b5f896e1d821fe48a62acd64d2884f69f1
- verified with `docker manifest inspect gouthameppili/claimdesk:day1`
- registry login used a personal access token, not the account password

## What the new Dockerfile does

- Stage 1 (build): python:3.12-slim, `pip install --prefix=/install` into an isolated folder
- Stage 2 (runtime): python:3.12-slim, copies only /install -> /usr/local and app/
- Non-root user appuser (uid 10001), HEALTHCHECK calls /health via Python stdlib
- No secrets baked in: DATABASE_URL is provided via env at runtime

## Kubernetes steps 3–5

Done on AWS (EKS `vilas-cluster`, Mumbai) — the Kubernetes write-up, including the
pod-deletion answers this task's notes are graded on, is in
[days/day-02/notes.md](../day-02/notes.md).
