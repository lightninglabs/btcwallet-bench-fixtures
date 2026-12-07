# btcwallet-bench-fixtures

Prebuilt benchmark fixture datasets for [`btcwallet`][btcwallet]. Archives are
published as GitHub Release assets alongside Git-tracked manifests and SHA-256
checksums under `releases/`.

## Release v1

- **Release tag**: [`v1`][release-v1]
- **Source commit**: `e7306574dd4793f807e78ee0c613321d08a2026a`
- **Bitcoin Core version**: `30.2`
- **Manifest**: [releases/v1/manifest.json](releases/v1/manifest.json)
- **Checksums**: [releases/v1/SHA256SUMS](releases/v1/SHA256SUMS)

### Read benchmark snapshots (`lnd-wallet`)

- `lnd-wallet-v1-sqlite-b0ed0766.tar.gz`: SQLite `smoke`, `small-node`,
  `medium-node`, and `large-node` snapshots (schema
  `b0ed0766c1f7c62a291cf8a9a8e221ea9744712b09ea8dc8904193e8c977f178`)
- `lnd-wallet-v1-postgres-48e84c5a.tar.gz`: PostgreSQL `smoke`, `small-node`,
  `medium-node`, and `large-node` snapshots (schema
  `48e84c5a21b3126469782606455e519c37d3a815dddfa3d34fa1651ad8a5fb67`)
- `lnd-wallet-v2-kvdb.tar.gz`: kvdb `smoke`, `small-node`, `medium-node`, and
  `large-node` snapshots shared by maintained and legacy kvdb backends

### Startup targets and baselines (`start-to-synced/v1/bitcoin-30.2`)

- `start-to-synced-v1-chain-smoke.tar.gz`: closed 10-block `smoke` target chain
- `start-to-synced-v1-chain-empty.tar.gz`: closed 1,000-block coinbase-only
  `empty` target chain
- `start-to-synced-v1-chain-populated.tar.gz`: closed 1,000-block shared
  `populated` target chain (carrying background lanes and staggered tx history
  across all 11 populated cases)
- `start-to-synced-v1-sqlite-b0ed0766.tar.gz`: SQLite height-104 wallet
  baselines for all 15 startup cases
- `start-to-synced-v1-postgres-48e84c5a.tar.gz`: PostgreSQL height-104 wallet
  baselines for all 15 startup cases
- `start-to-synced-v1-kvdb.tar.gz`: kvdb height-104 wallet baselines for all 15
  startup cases

## Download, verify, and unpack into a Docker volume

All paths unpack relative to the fixture volume root (`/fixtures` inside the
benchmark runner container) without requiring `chain/base`:

```sh
(
  set -eu
  VOL="${BENCH_FIXTURE_VOLUME:-btcwallet-bench-fixtures}"
  RELEASE_URL="https://github.com/lightninglabs/btcwallet-bench-fixtures/releases/download/v1"
  RUNNER_IMG="golang:1.27.3-bookworm@sha256:dc0963f32053e4bc451d24d87e3892d42d01021b61f093e98eb95c0352bb84b0"

  DL_DIR=$(mktemp -d)
  trap 'rm -rf "$DL_DIR" >/dev/null 2>&1 || true' EXIT

  (
    cd "$DL_DIR"
    curl -fsSLO --retry 5 "$RELEASE_URL/SHA256SUMS"
    for asset in \
      lnd-wallet-v1-sqlite-b0ed0766.tar.gz \
      lnd-wallet-v1-postgres-48e84c5a.tar.gz \
      lnd-wallet-v2-kvdb.tar.gz \
      start-to-synced-v1-chain-smoke.tar.gz \
      start-to-synced-v1-chain-empty.tar.gz \
      start-to-synced-v1-chain-populated.tar.gz \
      start-to-synced-v1-sqlite-b0ed0766.tar.gz \
      start-to-synced-v1-postgres-48e84c5a.tar.gz \
      start-to-synced-v1-kvdb.tar.gz; do
      curl -fsSLO --retry 5 "$RELEASE_URL/$asset"
    done
  )

  docker volume create "$VOL" >/dev/null
  docker run --rm -v "$DL_DIR:/downloads:ro" -v "$VOL:/fixtures" "$RUNNER_IMG" sh -ec '
    set -eu
    cd /downloads
    sha256sum -c --ignore-missing SHA256SUMS
    for archive in *.tar.gz; do
      tar -C /fixtures -xzf "$archive"
    done
  '
)
```

Select only the archives needed for a run when testing a subset of backends or
workloads, keeping `sha256sum -c --ignore-missing SHA256SUMS` intact.

[btcwallet]: https://github.com/btcsuite/btcwallet
[release-v1]: https://github.com/lightninglabs/btcwallet-bench-fixtures/releases/tag/v1
