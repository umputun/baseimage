# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Docker base images for building and deploying Go applications. Three images provided:
- `ghcr.io/umputun/baseimage/buildgo` - Go build image with compiler, golangci-lint, moq, goreleaser, statik
- `ghcr.io/umputun/baseimage/app` - Alpine-based runtime with dumb-init, runs as non-root `app` user (uid 1001)
- `ghcr.io/umputun/baseimage/scratch` - Minimal scratch-based runtime (~512KB) with zoneinfo and CA certs

## Build Commands

```bash
# build all images locally
make all

# build individual images
make build_app       # base.alpine runtime
make build_go        # Go build image
make build_scratch   # scratch-based runtime

# smoke test init.sh against the image built by build_app
make test_app

# multi-platform builds (amd64, arm64)
make build_app_multi
make build_go_multi
make build_scratch_multi
```

## Repository Structure

- `base.alpine/` - Alpine runtime image
  - `Dockerfile` - image definition
  - `files/init.sh` - entrypoint script, handles timezone, UID, and docker GID setup, drops to app user
  - `files/init-root.sh` - alternative entrypoint for root execution
  - `test.sh` - smoke test for `init.sh`, takes the image name as its argument
- `base.scratch/` - Scratch runtime image (builds /nop wait program from C)
- `build.go/` - Go build image
  - `Dockerfile` - Go 1.27-alpine with tools (golangci-lint, moq, goreleaser, statik, goveralls)
  - `git-rev.sh` - parse git revision without .git/objects (for minimal builds)
  - `coverage.sh` - coverage reporting script
- `dk.sh` - debug helper: injects busybox shell into scratch containers

## CI/CD

Single GitHub Actions workflow (`.github/workflows/docker.yml`):
- PRs: build validation only (3 images × 2 platforms, no push), plus `base.alpine/test.sh` against the app image
- master: the same app smoke test before the registry logins, then build + push to ghcr.io and DockerHub
- tags: build + push to ghcr.io and DockerHub
- Uses native ARM64 runners (ubuntu-24.04-arm) - no QEMU
- Parallel matrix: 3 images × 2 platforms (amd64, arm64)
- Tags: `master` for master branch, tag name + `latest` for version tags

## Version Bumping

Go build image version is controlled by env vars in `build.go/Dockerfile`:
- `GOLANGCI` - golangci-lint version
- `GORELEASER` - goreleaser version
- `GOVERALLS`, `STATIK` - other tool versions
- Base Go version in FROM directive (e.g., `golang:1.27.5-alpine`)

Both parents, `golang` in `build.go` and `alpine` in `base.alpine`, are pinned to the full patch release; never bump one to a
floating tag such as `alpine:3.25`, or Dependabot stops seeing its patch releases. Dependabot checks both weekly and
proposes the latest eligible release as a PR: Go patches only (minor bumps are done by hand with the tools), Alpine patches
and minors.

Before pushing a release tag, make sure the tagged commit carries the intended pins, merging any open Dependabot parent
bump first: a tag builds exactly the pinned versions, so `:latest` does not pick up a newer patch on its own.
