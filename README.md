# postgresql-binaries-mirror

Byte-identical mirror of [EnterpriseDB](https://www.enterprisedb.com/download-postgresql-binaries)
PostgreSQL binaries, consumed by [`resolve-pricing-core`](https://github.com/ResolvePricing/resolve-pricing-core)
via mise's `github:` backend.

## Why this exists

EDB's binaries zips are the postgresql.org-endorsed binary channel for macOS and
Windows. Mirroring them into a repo we control removes any third party from the
day-to-day install path: developer machines and CI only ever download from here,
pinned to sha256 checksums in the consumer's `mise.lock`. Assets are uploaded
**byte-identical** to EDB's originals (renamed only), so each one stays
independently verifiable — re-download the EDB zip named in the release notes and
compare its sha256 to ours.

## Scope

- **macOS** (universal arm64 + x86_64) and **Windows x64** only.
- No Linux: EDB ships no relocatable Linux archive, and the consumer uses the
  official `postgres` Docker image for Linux CI/test.
- The macOS zip is uploaded twice, under `aarch64-apple-darwin` and
  `x86_64-apple-darwin` names (identical universal bytes), so mise's per-platform
  autodetection resolves both.

## Available versions

`16.14.0`, `17.9.0`, `18.4.0`. Each release's notes list the exact EDB source URLs
and their sha256 hashes.

## Adding / updating a version

Run `scripts/mirror-postgres-binaries.sh <version>` in `resolve-pricing-core` — it
downloads the EDB zips, records their hashes, and publishes a release here. Do not
upload assets to this repo by any other process. Full procedure (including the
consumer-side `mise.toml` / `mise.lock` update):
[postgres-architecture.md §3.5.1](https://github.com/ResolvePricing/resolve-pricing-core/blob/main/docs/tech/postgres/postgres-architecture.md).
