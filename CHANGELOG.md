# Changelog

All notable changes to Chrysalis are recorded here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and Chrysalis follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). How a release is cut is in
[Cut a release](docs/how-to/release.md).

## [Unreleased]

## [0.16.0] - 2026-12-18

### Upgrade notes

- This release adds database migration 00016 (`boards.icon_image`), which runs automatically when Chrysalis starts.
  [Back up](docs/how-to/back-up-and-restore.md) before upgrading. Once the migration has run, going back to an older
  image means restoring that backup.

### Added

- An optional per-board "Done checkbox" on cards, shown even when cards are collapsed, that marks a card done. It's
  off by default (see [ADR-0002](docs/adr/0002-done-checkbox-on-collapsed-cards.md)). Press `D` on a focused card to
  toggle done.
- Six richer, mid-tone solid background colours: Ochre, Olive, Lake, Rose, Violet and Terracotta, each with a
  dark-mode variant.
- A board's icon can be an uploaded image (PNG, JPEG, GIF or WebP) as an alternative to an emoji. Animated GIFs stay
  animated, and the still frame is shown when reduced motion is on.

### Security

- Go toolchain 1.27.5 (in `go.mod` and the image's build stage) and go-jose v4.1.6, fixing the standard library
  advisories and the go-jose advisories that govulncheck reports for Go 1.27.4 and go-jose v4.1.4.

Earlier releases are listed only as git tags.

[Unreleased]: https://github.com/runlevel-six/chrysalis/compare/v0.16.0...HEAD
[0.16.0]: https://github.com/runlevel-six/chrysalis/compare/v0.15.0...v0.16.0
