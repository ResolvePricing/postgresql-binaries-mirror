# postgresql-binaries-mirror

Verified mirror of selected [theseus-rs/postgresql-binaries](https://github.com/theseus-rs/postgresql-binaries) release assets, consumed by `resolve-pricing-core` via mise's `github:` backend.

## Why this exists

Upstream is a single-maintainer project and GitHub release assets are mutable. Mirroring the assets into a repo we control removes upstream from the day-to-day trust path: developer machines only ever download from this mirror, pinned to sha256 checksums in `mise.lock`.

Provenance of the mirrored assets:
- **Linux / macOS**: built from postgresql.org source in upstream's public GitHub Actions.
- **Windows**: upstream repackages EnterpriseDB's binary distribution (weaker provenance — no build from source).

## Verification performed at mirror time

Each asset's sha256 was verified against upstream's published `.sha256` release assets **and** against the pins in `resolve-pricing-core/mise.lock` before upload. The `.sha256` files in each release here are regenerated from the verified local bytes, not copied from upstream.

## Bumping to a new version

Run `scripts/mirror-postgres-binaries.sh <version>` in `resolve-pricing-core`. It downloads the new assets from upstream, verifies them against upstream's published checksums, uploads them to a new release here, and prints the checksums to pin. Then update `mise.toml` and run `mise lock -p macos-arm64,macos-x64,linux-x64,windows-x64` and commit the `mise.lock` diff.

Do not upload assets to this repo by any other process.
