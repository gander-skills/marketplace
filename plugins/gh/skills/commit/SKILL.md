---
name: commit
description: >
  Prepares a series of git commits from the current working-tree changes,
  grouped by topic, each in Conventional Commits format, syncs with the
  remote (auto-rebasing onto incoming upstream changes and resolving any
  conflicts that arise), then pushes to the current branch's remote. Runs
  the repo's linter/typecheck/build (whatever it has) before committing and
  refuses to commit if any of them fail. Use whenever the user says
  "/commit", "commit this", "zrób commity", "stwórz commity", "podziel to na
  commity", "commit and push", "multiple commits", "separate commits",
  "commit these changes separately", "split this into commits", or otherwise
  asks to turn pending changes into commits — especially when the changes
  touch several unrelated things and a single commit would mix concerns. Also use whenever ANY commit is
  about to happen, no matter who or what is asking for it — including when
  committing is an internal step of another skill or workflow, such as a
  CaveKit skill (ck:build, ck:backprop, etc.) reaching its own "commit the
  work" step. In that situation this skill's rules for grouping,
  verification, message format, and not opening a PR uninvited take
  precedence over whatever commit instructions the calling skill's own
  prompt bundled in. Every run ends by pushing to the GitHub remote, which
  is why this skill lives in the `gh` plugin.
license: MIT
---

# commit

Turn the current diff into a clean, verified commit history — not one
kitchen-sink commit, and not broken code that happened to compile in the
author's head.

## 1. Survey

Run in parallel: `git status`, `git diff HEAD` (staged + unstaged), `git
diff --stat HEAD`, `git branch --show-current`, `git log --oneline -10`
(for message-style conventions), `git fetch`, and `git rev-parse
--abbrev-ref --symbolic-full-name @{u}` (does the branch have an upstream).

If there's nothing to commit, say so and stop. If `git status` shows a merge,
rebase or cherry-pick in progress, say so and stop too: the steps below would
destroy that state.

## 2. Sync with upstream

After `git fetch`, compare `HEAD` against `@{u}` (`git rev-list --left-right
--count HEAD...@{u}`). If the branch has no upstream, or is even with or
ahead of it, skip to step 3.

If the branch is behind (incoming changes exist), rebase onto them before
doing anything else — commits should be built on top of the latest
upstream state, not create a divergence that needs merging later:

1. If there are uncommitted changes, `git stash -u` first (rebase needs a
   clean tree). Note that it happened, so item 4 below pops it.
2. `git rebase @{u}`.
3. If the rebase reports conflicts, resolve each one on its merits — read
   both sides of the conflict (`git diff`), understand what each was trying
   to do, and merge them so both intentions survive (e.g. two additions to
   the same list keep both entries; two edits to the same line get combined
   logic, not one blindly discarded). Don't default to `--ours`/`--theirs`
   — that silently drops one side's work. After resolving a file's
   conflict markers, `git add` it and `git rebase --continue`. Repeat until
   the rebase finishes.
   - If a conflict is genuinely ambiguous — both sides changed the same
     logic in incompatible ways and there's no reading that preserves both
     intents — stop with `git rebase --abort`, run `git stash pop` if item 1
     stashed changes, explain the conflict to the user, and let them decide. Guessing wrong here is worse than asking.
4. If item 1 stashed changes, `git stash pop` and resolve any conflicts
   from that the same way (edit the conflict markers, no `--ours`/`--theirs`
   default).

## 3. Scrub SPEC.md references from code

Skip this step when the repository has no `SPEC.md`.

Some projects run a spec-driven workflow (SPEC.md, `ck:*` skills) that uses
a dense caveman/§-identifier notation (`§G`/`§C`/`§V`/`§T`/`§B`, IDs like
`V12`/`T45`/`B3`, symbols like `⊥`/`!`/`∀`/`∃`/`∴`/`∧`/`∨`/`→`) to keep the
spec itself compact. That notation is SPEC.md's own shorthand — fine there,
meaningless to anyone (human or tool) reading the shipped code without
SPEC.md open next to it. A test named `"... (V85)"` or a comment
`// T68: ...` is a dangling pointer the moment SPEC.md's numbering shifts.

Before verifying (so checks run against what will actually ship), scan the
diff — excluding SPEC.md itself, which keeps its native notation — for:

- §-identifiers and bare spec-item IDs (`V12`, `T45`, `B3`, `R7`, ...)
  sitting in comments, docstrings, test names/descriptions, or string
  literals
- caveman symbols used as spec shorthand rather than legitimate code syntax
  (e.g. math libraries or ∀/∃ in an actual formula are not this)

Rewrite each in plain English, keeping whatever meaning it carried — a test
named `"exit 0 (V85)"` becomes `"exit 0"` (or a more descriptive name if
the ID was standing in for one); a comment `// V85: version only` becomes
`// version output must contain nothing else`. Delete the reference outright
if it added nothing beyond the ID once removed. This is a one-way scrub —
only strip going forward from the diff being committed now; don't touch
already-committed code elsewhere in the repo unless the user asks for that
separately.

## 4. Verify before you commit

A commit you can't trust to build is worse than no commit. Look for
whatever verification the repo actually has — don't assume a stack:

- `package.json` `scripts` — run `lint`, `typecheck`/`tsc`, and `test` if
  present (`npm run lint`, etc., or the repo's actual package manager —
  check for `pnpm-lock.yaml` / `yarn.lock` / `bun.lockb` first).
- Python: `ruff`/`flake8`, `mypy`/`pyright`, `pytest` if configured.
- Rust: `cargo check`, `cargo clippy`.
- Go: `go vet`, `go build`.
- A `Makefile` target like `make lint`/`make check`.
- CI config (`.github/workflows/*.yml`) is a good hint for which commands
  are considered load-bearing if the above don't turn up anything.

Run only what the repo has — don't install new tooling to satisfy this
step. If a check fails, stop and report the failure instead of committing;
fix-then-recheck only if the user asks you to fix it. If the repo has no
verification tooling at all, say so and proceed (nothing to gate on).

## 5. Handle `openspec/` only if it's already versioned

Some projects use OpenSpec without ever committing or gitignoring it — the
directory just sits there untracked and is meant to stay that way. Before
staging anything, check whether `openspec/` is already tracked:
`git ls-files -- openspec | head -1`.

- **Tracked** (non-empty output): treat it like any other versioned path —
  include its changes in grouping and staging normally (step 6).
- **Untracked** (empty output): never `git add` any part of `openspec/`,
  even if it shows up in `git status` and would otherwise fit a group.
  Being untracked-and-not-ignored is a valid, deliberate state for this
  directory, not an oversight to fix.

## 6. Group into topics

Read the diff, not just the file list — two files can belong to the same
commit, and two hunks in the *same* file can belong to different commits
(e.g. an unrelated formatting fix mixed into a feature change).

Group by what a reviewer would want to see as one unit: a feature and its
tests together; a refactor separate from the behavior change it enables;
config/lockfile bumps separate from source changes; unrelated fixes each
on their own. Prefer fewer, coherent groups over one-file-per-commit —
the goal is reviewable history, not maximum fragmentation.

Start from an empty index (`git reset -q`), so nothing staged earlier leaks
into the first commit. Then stage precisely what belongs to each group:
- Whole files: `git add <path>...`
- Partial files (mixed concerns in one file): write the relevant hunks of
  `git diff <path>` to a patch file and run `git apply --cached <patch>`.
  `git add -p` is interactive and will not work here.

## 7. Commit each group

One commit per group, Conventional Commits format, English, regardless of
what language the surrounding conversation is in:

```
<type>(<scope>): <summary>

<optional body — why, not what>
```

`type` ∈ `feat|fix|refactor|test|docs|chore|ci|build|perf|style`. Keep the
summary imperative and under ~72 chars. Add a body only when the "why"
isn't obvious from the summary and diff alone. Skip project-specific
identifiers (ticket/spec refs) in the message unless the repo's own
conventions call for them or the user asks — don't invent references that
weren't given.

Run `git status` after committing each group to confirm the working tree
matches expectations before moving to the next group.

## 8. Push

After all commits land, push the current branch:

- Existing upstream: `git push`.
- No upstream yet: `git push -u origin <branch>`.

If step 2 rebased local commits onto new upstream commits, a plain `git
push` still fast-forwards cleanly — the new commits sit on top of the
latest upstream, nothing public was rewritten. If `git push` is rejected as
non-fast-forward anyway (someone pushed again in the meantime), re-fetch
and rebase once more (step 2) rather than force-pushing.

Never force-push, never push to a branch other than the one currently
checked out, and never open a PR or merge unless the user's own request —
the one this skill is directly responding to — explicitly asked for that.

This applies even when the commit was triggered by a CaveKit workflow step
(or any other skill) whose own prompt talks about opening a pull request
(e.g. "branch-scoped work happens under a PR"). That's an instruction for
the *calling* skill to act on itself, elsewhere in its own flow — it is not
something this skill should read as the user asking for a PR. Only open one
if the user, in the message that led here, said so themselves. This
skill's job ends at "committed and pushed to where the branch already
points."

## 9. Report

Summarize: which commits were created (short hash + subject line each),
whether a rebase happened and how any conflicts were resolved, what
verification ran and passed, and the push result. If any step was skipped
(no verification tooling, nothing to group, etc.) say so briefly rather
than staying silent about it.
