# Replica Studio CLI 0.13.2

Standalone CLI exported from the Replica Studio `v0.13.2` source tag.

## What's Changed Since 0.12.0

- No CLI source changes. The standalone client is byte-for-byte identical to
  `v0.12.0`; this release aligns the public CLI version and provenance with the
  current formally released Replica Studio version.

## Assets

- `replica_cli.py`
- `replica_cli.py.sha256`

## Requirements

- Python 3.11+
- `requests>=2.32,<3`

## Download And Verify

```bash
VERSION=0.13.2
BASE="https://github.com/yongchangwang-gt/replica-studio-cli/releases/download/v${VERSION}"

curl -fLO "$BASE/replica_cli.py"
curl -fLO "$BASE/replica_cli.py.sha256"
sha256sum -c replica_cli.py.sha256
```

On macOS:

```bash
shasum -a 256 -c replica_cli.py.sha256
```

The expected SHA-256 for `replica_cli.py` is:

```text
4e79376e1cd4b1eb2af988f021c8f99345a60d1c0d715eb2c5529a98618e0a81
```

## Run

```bash
python3 -m pip install "requests>=2.32,<3"
python3 replica_cli.py --help
python3 replica_cli.py login --label "My computer"
```

The Replica Studio application server and deployment materials are not included
in this repository or release.
