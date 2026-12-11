# Overview

What provider-mock-e2e is and how its parts fit together.

- `scripts/run.py` obtains each provider binary from lminstall (never a global PATH fallback) and runs `scripts/probe.py`.
- `scripts/probe.py` holds each provider's isolated configuration, runs one prompt, and checks the exact reply `PROVIDER_MOCK_OK_129` plus the request audit.
- `scripts/prepare.py` fetches the checksummed lmmock release and compiles the private fixture; `scripts/wire.py` runs wire-shape probes.
- `scripts/cleanup-hermes.py` reaps the owned Hermes gateway.
- `tests/` holds oracle controls for the checker.
- Supported routing is in [MATRIX.md](../MATRIX.md).
