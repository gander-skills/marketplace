---
name: branch
description: Create and check out a recognizably-named git branch for a piece of work — `<type>/<issue#>-<slug>` from a GitHub issue number, the active OpenSpec change's slug, or `<type>/<slug>` from a freeform description — so `gh:pr` can later autodetect the issue it closes. Fetches first, warns when the base branch is behind its remote, and pushes the branch with upstream tracking. Use when the user asks to start a branch, "zrób brancha", "start work on issue N", "create a feature/bug branch", or otherwise begins branch-scoped work.
allowed-tools: Bash(git:*), Bash(gh:*)
license: MIT
---

Start branch-scoped work with a branch name that later tooling can read. This skill owns resolving the work context into a `<type>/<slug>` name, gating branch creation on a clean base, and creating and pushing the branch. It does not commit, and it does not create issues — an issue number is an input, not an output.

## 1. Resolve the work context

Determine three things — a **type** (`feature` / `bug` / `chore`), a **slug**, and an optional **issue number** — from whichever source the invocation provides. Check in this order:

- **Issue number given** (`branch 42`, "start work on #42"):

  ```bash
  gh issue view <number> --json number,title,issueType
  ```

  Type comes from `issueType.name`: `Bug` → `bug`, `Feature` → `feature`, `Task` or untyped → `chore`. Slug comes from the title (see §2). Issue number is that number.

- **No number, but an OpenSpec change is active** for this work: derive the slug from the change's slug directly. Type is `feature` unless the slug already starts with `fix-` or `bug-`, then `bug`. No issue number.

- **Freeform description only** (`branch fix login crash`): slug from the description. Guess the type from its wording — "fix / bug / crash / broken / regression" → `bug`; "add / new / support / implement" → `feature`; otherwise `chore` — and state the guess when reporting §5 so the user can correct it. No issue number.

If none of these apply (bare `branch` with no argument and no active change), ask the user for a description or issue number. Never invent a name — no timestamps, no `wip`.

## 2. Build the branch name

Slugify the source text: lowercase, replace every run of non-alphanumeric characters with a single `-`, trim leading/trailing `-`, and cap at ~50 characters on a word boundary. Drop a leading Conventional-Commit-style prefix from an issue title (`feat: `, `fix: `) before slugifying — the type segment already carries that.

Assemble:

- With an issue number: `<type>/<issue#>-<slug>` — e.g. `feature/42-add-oauth-login`, `bug/17-fix-null-crash`.
- Without: `<type>/<slug>` — e.g. `feature/add-oauth-login`.

If that branch already exists locally or on the remote, stop and tell the user — don't append a suffix to force uniqueness.

## 3. Fetch and check the base branch

The base is the branch currently checked out (whatever context the user is in — `main` or another branch). Fetch without touching the local branch:

```bash
git fetch
```

If the base has an upstream and is behind it:

```bash
git rev-list --count HEAD..@{upstream}
```

A non-zero count means the base is stale. Report it and ask whether to update the base first or branch from the current HEAD anyway — never rebase or merge the base automatically. A base with no upstream (e.g. a local-only branch) is fine; proceed.

## 4. Create, check out, and push the branch

```bash
git switch -c <branch>
git push -u origin <branch>
```

The push sets upstream tracking so `gh:commit` and `gh:pr` work without extra flags.

## 5. Report

State the branch name created, the base it started from (and whether the base was stale), the resolved type and — for the freeform path — that the type was guessed, and that the PR opens once the first commits land, via `gh:commit` then `gh:pr`.
