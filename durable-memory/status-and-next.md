# Status and next

Current state and known pitfalls.

- 2026-12-11: the Windows miniplayer job failed with a missing `node_modules/miniplayer/package.json`. Miniplayer 2.0.0 is published as `@lmctl-ai/miniplayer` and the unscoped name is not on npm. Fixed by updating `PACKAGES['miniplayer']` in `scripts/probe.py`.
- Lesson: when lminstall or an upstream tool renames its npm package, update `PACKAGES` here. Upstream latest packages can change, so a red run without a repository change is usually an upstream change.
- Next: keep the matrix green; add providers only after a real local prompt, audit and negative control pass.
