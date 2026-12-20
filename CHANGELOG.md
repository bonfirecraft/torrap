# Changelog

Every release has one section here, titled `## [X.Y.Z] - YYYY-MM-DD`. The
release workflow publishes that section as the release notes and refuses a
release without it.

## [0.1.1] - 2026-12-20

- Updated Go module path, container image (`ghcr.io/bonfirecraft/torrap`), and repository references to `bonfirecraft`.
- Pinned shared GitHub Actions workflows to `bonfirecraft/.github@v2.0.0`.

## [0.1.0] - 2026-12-10

- Added Bun-powered JSON transforms, webhook forwarding, a local rule editor,
  and isolated hosted endpoints with selectable operator-defined presets.
- First release: the `torrap` request-echo server with its live web UI, as
  binaries for Linux, macOS and Windows and as the image
  `ghcr.io/bonfirecraft/torrap`.
