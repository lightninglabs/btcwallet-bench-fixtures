# btcwallet-bench-fixtures

Prebuilt benchmark fixture datasets for [`btcwallet`][btcwallet]. Archives are
published as GitHub Release assets alongside Git-tracked manifests and SHA-256
checksums under `releases/`.

## Release v1

- **Release tag**: [`v1`][release-v1]
- **Source commit**: `dd8cfb9cd10cebf58f48d9efae3237e0fd247aef`
- **Bitcoin Core version**: `30.2`
- **Manifest**: [releases/v1/manifest.json](releases/v1/manifest.json)
- **Checksums**: [releases/v1/SHA256SUMS](releases/v1/SHA256SUMS)

### Read benchmark snapshots (`lnd-wallet`)

- `lnd-wallet-v1-sqlite-5d5c4bf1.tar.gz`: SQLite `smoke`, `small-node`,
  `medium-node`, and `large-node` snapshots (schema
  `5d5c4bf137a15b06b37003997b460f1e84581513c94058657e162097a666b7da`)
- `lnd-wallet-v1-postgres-9b0b7924.tar.gz`: PostgreSQL `smoke`, `small-node`,
  `medium-node`, and `large-node` snapshots (schema
  `9b0b7924570ff46620bf5f439c2c3407345f009902e8d4fa28b9159d0681bd09`)
- `lnd-wallet-v2-kvdb.tar.gz`: kvdb `smoke`, `small-node`, `medium-node`, and
  `large-node` snapshots shared by maintained and legacy kvdb backends

### Startup targets and baselines (`start-to-synced/v1/bitcoin-30.2`)

- `start-to-synced-v1-chain-smoke.tar.gz`: closed 10-block `smoke` target chain
- `start-to-synced-v1-chain-empty.tar.gz`: closed 1,000-block coinbase-only
  `empty` target chain
- `start-to-synced-v1-chain-populated.tar.gz`: closed 1,000-block shared
  `populated` target chain (carrying background lanes and staggered tx history
  across all 11 populated cases)
- `start-to-synced-v1-sqlite-5d5c4bf1.tar.gz`: SQLite height-104 wallet
  baselines for all 15 startup cases
- `start-to-synced-v1-postgres-9b0b7924.tar.gz`: PostgreSQL height-104 wallet
  baselines for all 15 startup cases
- `start-to-synced-v1-kvdb.tar.gz`: kvdb height-104 wallet baselines for all 15
  startup cases

## Download, verify, and unpack into a Docker volume

All paths unpack relative to the fixture volume root (`/fixtures` inside the
benchmark runner container) without requiring `chain/base`. The snippet below
defaults to a fresh empty volume `btcwallet-bench-fixtures-v1` and verifies
every downloaded archive against `SHA256SUMS` before extracting:

```sh
(
  set -eu
  VOL="${BENCH_FIXTURE_VOLUME:-btcwallet-bench-fixtures-v1}"
  RELEASE_URL="https://github.com/lightninglabs/btcwallet-bench-fixtures/releases/download/v1"
  RUNNER_IMG="golang:1.27.3-bookworm@sha256:dc0963f32053e4bc451d24d87e3892d42d01021b61f093e98eb95c0352bb84b0"

  DL_DIR=$(mktemp -d)
  trap 'rm -rf "$DL_DIR" >/dev/null 2>&1 || true' EXIT

  (
    cd "$DL_DIR"
    curl -fsSLO --retry 5 "$RELEASE_URL/SHA256SUMS"
    for asset in \
      lnd-wallet-v1-sqlite-5d5c4bf1.tar.gz \
      lnd-wallet-v1-postgres-9b0b7924.tar.gz \
      lnd-wallet-v2-kvdb.tar.gz \
      start-to-synced-v1-chain-smoke.tar.gz \
      start-to-synced-v1-chain-empty.tar.gz \
      start-to-synced-v1-chain-populated.tar.gz \
      start-to-synced-v1-sqlite-5d5c4bf1.tar.gz \
      start-to-synced-v1-postgres-9b0b7924.tar.gz \
      start-to-synced-v1-kvdb.tar.gz; do
      curl -fsSLO --retry 5 "$RELEASE_URL/$asset"
    done
  )

  docker volume create "$VOL" >/dev/null
  docker run --rm -v "$DL_DIR:/downloads:ro" -v "$VOL:/fixtures" "$RUNNER_IMG" sh -ec '
    set -eu
    cd /downloads
    # Require an empty destination volume so existing cached fixtures are not
    # overwritten.
    if [ -n "$(ls -A /fixtures)" ]; then
      echo "destination volume is not empty" >&2
      exit 1
    fi
    # Verify every downloaded archive against a matching SHA256SUMS entry
    # before any extraction so an unlisted or corrupt file cannot leave a
    # partial restore.
    for archive in *.tar.gz; do
      [ -f "$archive" ]
      matched=0
      while read -r sum name; do
        if [ "$name" = "$archive" ]; then
          printf "%s  %s\n" "$sum" "$name" | sha256sum -c -
          matched=1
        fi
      done < SHA256SUMS
      [ "$matched" -eq 1 ]
    done
    # Extract only after every downloaded archive has passed verification.
    for archive in *.tar.gz; do
      tar -C /fixtures -xzf "$archive"
    done
  '
)
```

Select only the archives needed for a run when testing a subset of backends or
workloads, verifying every selected archive against `SHA256SUMS`, and pass
`BENCH_FIXTURE_VOLUME` to `make bench`.

[btcwallet]: https://github.com/btcsuite/btcwallet
[release-v1]: https://github.com/lightninglabs/btcwallet-bench-fixtures/releases/tag/v1
