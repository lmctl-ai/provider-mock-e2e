# Build and test

How to check the repository locally and in CI.

- Local: `python -m unittest discover -s tests -v` (no network needed).
- CI: workflow "Real provider mock matrix" (`.github/workflows/mock.yml`) runs on push, pull request and manual dispatch across ubuntu-24.04, macos-15 and windows-2022 for each provider. Use `gh run list -R lmctl-ai/provider-mock-e2e` and `gh run view <id> --log-failed`.
- On Windows npm installs a `.cmd` shim; `tool_argv` in `scripts/probe.py` resolves the real entry from `node_modules/<package>/package.json`. The `PACKAGES` map must hold the exact npm package name that lminstall installs.
