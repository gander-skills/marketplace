---
name: review
description: Review the current change (uncommitted work and branch commits) and fix what is found, round after round without pausing, until a review comes back clean. Commits each fix; no version bump, no push. Use when the user says "/loop:review", "review and fix in a loop", "przejrzyj i naprawiaj w pętli", or wants a branch or diff polished unattended before a PR. For a single report with no changes, use ponytail-review instead.
argument-hint: "[commit range, PR number, or extra instructions]"
---

Read `${CLAUDE_PLUGIN_ROOT}/references/fix-loop.md` and follow it.

- **Detector:** the `ponytail:ponytail-review` skill. If it is not available,
  say that the ponytail plugin is required and stop.
- **Scope:** what the arguments name. Otherwise the uncommitted changes plus
  the commits on this branch that are not on the default branch. Fix the range's
  starting point before the first round, so every later round reviews the
  original change together with the fixes. If there is nothing to review, say
  so and stop.
- For a PR, its branch has to be checked out before anything is fixed.
