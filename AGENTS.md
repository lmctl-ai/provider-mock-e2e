# AGENTS.md

Provider mock E2E runs real coding tools (installed by lminstall) against a checksum-verified lmmock release, with no provider credentials. Read [README.md](README.md) and [MATRIX.md](MATRIX.md) first.

Durable project knowledge lives in [durable-memory/](durable-memory/index.md). Start at `durable-memory/index.md`, then open only the chapters you need. Update the chapters and the index in the same commit as a change that affects them.

## Relationships

```repo-map
repo: lmctl-ai/provider-mock-e2e
depends_on: lmctl-ai/lmctl, lmctl-ai/lminstall
tests: lmctl-ai/lmmock, lmctl-ai/miniplayer, lmctl-ai/kimi-code, lmctl-ai/deepseek-harness
```

## Rules

- Never commit or print secrets; the gate accepts no provider key.
- Run `python -m unittest discover -s tests -v` before pushing.
- CI is `.github/workflows/mock.yml` (3 OS x 13 providers). Check all of it, especially the Windows `.cmd` launcher path in `scripts/probe.py`.
