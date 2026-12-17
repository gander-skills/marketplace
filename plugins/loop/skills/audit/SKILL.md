---
name: audit
description: Audit the whole repository and fix what is found, round after round without pausing, until an audit comes back clean. Commits each fix; no version bump, no push. Use when the user says "/loop:audit", "audit and fix in a loop", "audytuj i naprawiaj w pętli", "naprzemiennie audit i naprawa", or wants the whole codebase cleaned up unattended. For a single report with no changes, use ponytail-audit instead.
argument-hint: "[folder or extra instructions]"
---

Read `${CLAUDE_PLUGIN_ROOT}/references/fix-loop.md` and follow it.

- **Detector:** the `ponytail:ponytail-audit` skill. If it is not available,
  say that the ponytail plugin is required and stop.
- **Scope:** the whole repository, or the folder or package named in the
  arguments. Every round audits that full scope again.
