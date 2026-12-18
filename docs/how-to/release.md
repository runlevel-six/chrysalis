# Cut a release

This guide shows you how to release a new version of Chrysalis: choose the version number, update the changelog in a
release pull request, tag the merge commit, check the published image and deploy it. A release is a `vX.Y.Z` git tag;
there's no version file to edit. Every change is recorded in [CHANGELOG.md](../../CHANGELOG.md).

The examples use `0.17.0` as the new version and `0.16.0` as the previous one. Change them to match yours.

## Before you start: keep Go current

Go is pinned in two places: the `toolchain` line in `go.mod` and the build stage (`golang:X.Y.Z-alpine`) in the
`Dockerfile`. CI runs govulncheck (`make vuln`), so when a new advisory is published for the pinned toolchain or a
dependency, CI fails until it's fixed. If it does, bump both pins (and the affected dependency) in a separate pull
request and merge that before you start the release.

## Choose the version

Chrysalis follows [Semantic Versioning](https://semver.org/). Compared with the last release:

- **Patch** (`0.16.1`): fixes only.
- **Minor** (`0.17.0`): new features, or any new database migration, even with no new feature.
- **Major** (`1.0.0`): breaking changes, such as a removed setting or an API change existing clients can't handle.

## Open a release pull request

On a new branch from `main`, edit `CHANGELOG.md`:

1. Move the entries under `## [Unreleased]` to a new heading with the version and today's date, for example
   `## [0.17.0] - 2027-01-15`, and leave `## [Unreleased]` empty above it.
2. Add an `### Upgrade notes` section for anything people must do or know before upgrading. Always mention a new
   database migration: its number, that it runs automatically at startup, that they should
   [back up](back-up-and-restore.md) first, and that going back to an older image afterwards means restoring that
   backup.
3. Update the links at the bottom:

   ```markdown
   [Unreleased]: https://github.com/runlevel-six/chrysalis/compare/v0.17.0...HEAD
   [0.17.0]: https://github.com/runlevel-six/chrysalis/compare/v0.16.0...v0.17.0
   ```

Open a pull request with only these changes.

## Merge it and wait for main

Merge the pull request once its CI checks pass. The merge to `main` runs CI again; wait for every check on that merge
commit to pass before tagging.

## Tag the merge commit

Create an annotated tag on exactly the release pull request's merge commit, and push it:

```sh
git fetch origin
git log --oneline -1 origin/main   # check this is the release PR's merge commit
git tag -a v0.17.0 -m "v0.17.0" <merge-commit-sha>
git push origin v0.17.0
```

Pushing a `v*` tag runs every CI job again on the tagged commit. Only when the Go, Web, End-to-end and Secret scan jobs
pass does the Container image job build `linux/amd64` and `linux/arm64` and push them to
`ghcr.io/runlevel-six/chrysalis`, with the version from the tag passed in as the `VERSION` build argument.

## Check the image

1. Check that the tag's CI run passed in the repository's Actions tab.
2. Check that the image tags `0.17.0` and `0.17` exist on GHCR (the job also adds a `sha-…` tag). For example:

   ```sh
   docker buildx imagetools inspect ghcr.io/runlevel-six/chrysalis:0.17.0
   docker buildx imagetools inspect ghcr.io/runlevel-six/chrysalis:0.17
   ```

   Each should list both `linux/amd64` and `linux/arm64`.

## Deploy it

If the release has a database migration, [make a backup](back-up-and-restore.md#make-a-backup-now) first and copy it
somewhere safe.

Then pin the new image tag in your deployment:

- **Docker Compose:** set `CHRYSALIS_VERSION=0.17.0` in your `.env` (see `deploy/compose/.env.example`), then run
  `docker compose up -d`.
- **Kubernetes:** set `newTag: 0.17.0` for the image in your overlay's `kustomization.yaml` (see the overlays in
  `deploy/k8s/overlays`), then apply it with `kubectl apply -k`.
