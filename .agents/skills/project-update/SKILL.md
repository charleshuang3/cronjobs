---
name: project-update
description: >-
  Runbook for updating dependencies, toolchains, Docker base images, and GitHub
  Actions in the cronjobs repository. Use when the user asks to update project
  dependencies, upgrade Go/Docker/CI versions, or perform a routine dependency
  audit and bump.
---

# Project Update Runbook

Use this workflow when updating dependencies, the Go toolchain, Docker images,
or GitHub Actions in the `cronjobs` repository.

Never edit `go.sum` by hand.

## 1. Go Dependencies

1. **Check current & outdated dependencies**:
   ```bash
   go list -u -m -f '{{if and (not .Indirect) .Update}}{{.Path}}: {{.Version}} -> {{.Update.Version}}{{end}}' all
   ```
2. **Update Go dependencies**:
   - Routine compatible updates:
     ```bash
     just update-deps
     ```
     (`just update-deps` runs `go get -u ./...` and then `just tidy`.)
   - For targeted or major version bumps, run `go get <pkg>@<version>` and then
     `just tidy`.
3. **Check for Go vulnerabilities**:
   ```bash
   go run golang.org/x/vuln/cmd/govulncheck@latest ./...
   ```
4. **Check Go toolchain version**:
   - Check the `go X.Y.Z` directive in `go.mod`.
   - Keep the Go version aligned across `go.mod`, `Dockerfile`
     (`FROM golang:<ver>-alpine AS builder`), and
     `.github/workflows/test-on-push.yml` (`env.GO_VERSION`).

## 2. Docker Dependencies & Base Images

Inspect and update `Dockerfile`:

- `FROM golang:<ver>-alpine AS builder`
- `FROM alpine:<ver>` (installs `rclone`, `rsync`, `ca-certificates`, `tzdata`, `bash`)

Checklist:
- Verify the latest stable tags for `golang:*-alpine` and `alpine:*`.
- Ensure the `golang` image version matches `go.mod` and
  `.github/workflows/test-on-push.yml` (`GO_VERSION`).
- Build the image locally to verify:
  ```bash
  docker build -t cronjobs:local .
  ```

## 3. GitHub Actions & CI-Installed Dependencies

Inspect all workflow files under `.github/workflows/` (`test-on-push.yml`,
`docker-img.yml`) and `.github/dependabot.yml`.

1. **CI-installed tool & runtime versions** (`.github/workflows/test-on-push.yml` `env:`):
   - `GO_VERSION`
   - `GOIMPORTS_VERSION` (`golang.org/x/tools/cmd/goimports@...`)
   - `GOLANGCI_LINT_VERSION`
2. **GitHub Action versions**:
   - `.github/workflows/test-on-push.yml`:
     - `actions/checkout`
     - `actions/setup-go`
   - `.github/workflows/docker-img.yml`:
     - `actions/checkout`
     - `docker/login-action`
     - `docker/metadata-action`
     - `docker/build-push-action`
     - `actions/attest-build-provenance`
   - Check latest action releases with `gh`:
     ```bash
     for repo in \
       actions/checkout \
       actions/setup-go \
       docker/login-action \
       docker/metadata-action \
       docker/build-push-action \
       actions/attest-build-provenance
     do
       tag=$(gh api "repos/$repo/releases/latest" --jq '.tag_name')
       echo "$repo: $tag"
     done
     ```

## 4. Verification

Run the full local suite after all updates:

```bash
just fmt lint test build
```

If `Dockerfile` was modified, also verify the Docker build:

```bash
docker build -t cronjobs:local .
```

Check `git status` and `git diff` to verify only expected files changed, and
commit using conventional commits (e.g., `build(deps): ...` or `ci: ...`).
