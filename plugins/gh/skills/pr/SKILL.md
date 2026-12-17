---
name: pr
description: Open a GitHub pull request whose body links the issues it closes — autodetects related issues from the branch name and commit history, shows the detected list for confirmation/edit, picks Fixes/Closes per issue type, and inherits the issues' milestone onto the PR when they all share one. Use when the user asks to open/create a PR.
allowed-tools: Bash(gh:*), Bash(git:*)
license: MIT
---

Open a pull request that actually links to the work it closes. This skill owns detecting related issues, gating on confirmation, picking the right closing keyword per issue, inheriting a shared milestone, and building the PR body — then makes one `gh pr create` call. It does not touch the linked issues themselves; GitHub's own merge-time behavior on the closing keywords handles closing them.

## 1. Detect related issues

Two sources, combined and deduped into one candidate set:

- **Branch name** — extract a leading or embedded issue number:

  ```bash
  git rev-parse --abbrev-ref HEAD
  ```

  A pattern like `42-fix-foo`, `issue-42`, or `feature/42-foo` yields `#42`. If no number is present in the branch name, this source contributes nothing — that's normal, not an error.

- **Commit messages since the base branch** — scan every commit made on this branch for `#N` references:

  ```bash
  git log <base>..HEAD --format=%B
  ```

  `<base>` is the branch this one started from (when unknown, use the upstream of the default branch, e.g. `git merge-base HEAD origin/main`). Extract every `#\d+` occurrence via a simple regex — Conventional Commits footers (`Closes #12`, `Fixes: #15`) and plain mentions both match.

For each candidate number, resolve it to confirm it's a real issue and pull the fields needed later:

```bash
gh issue view <number> --json number,title,issueType,milestone
```

If a candidate number doesn't resolve to a real issue (deleted, wrong repo, coincidental digits), drop it from the candidate list silently — don't surface it as an error, since a false positive from branch/commit text is expected background noise, not a failure.

## 2. Show the list and get confirmation

Print the resolved candidate list — number, title, type, milestone — and let the user add or remove entries before anything is written:

- **Zero candidates**: state that no related issues were detected and ask whether to proceed without any, or have the user name issues directly. Proceeding with an empty list is valid — see §5.
- **One or more candidates**: show them and wait for explicit confirmation (or edits) before calling `gh pr create`. Same gate `gh:issues`/`gh:milestones` use before their batch writes — a wrong closing tag closes the wrong issue at merge time, which is expensive to notice after the fact.

Everything from here on operates on the **confirmed** list, not the originally detected one.

## 3. Pick the closing keyword per issue

For each confirmed issue, look at `issueType.name` (the same field `gh:issue` capability 2 sets):

- `Bug` → `Fixes #N`
- Anything else, including untyped issues → `Closes #N`

GitHub treats every closing keyword identically at merge time — this split is purely for a reader glancing at the PR body, not a functional distinction.

## 4. Inherit a shared milestone

If every confirmed issue has the same `milestone.title`, pass it through to PR creation:

```bash
gh pr create --milestone "<title>" ...
```

If the confirmed issues have different milestones, or any has none, leave the PR's milestone unset — don't guess at a majority or first-seen value.

## 5. Build the body and open the PR

Compose the PR body:

- **Summary** — what the branch does, built from the commit history, not restated from the issues.
- **Test plan** — as a checklist.
- **Closing tags** — one line listing every confirmed issue's tag from §3 (e.g. `Fixes #12, Closes #15`), omitted entirely when the confirmed list is empty (§2's zero-candidate path).

If the current branch is the default branch (`gh repo view --json
defaultBranchRef`), stop: there is nothing to open a PR from, and pushing would
publish straight to it. Otherwise push first, so the PR has every commit and `gh` does not stop to ask where to
push:

```bash
git push -u origin HEAD
gh pr create --title "..." --body "..." --base <base-branch> [--milestone "<title>"]
```

Title stays under ~70 characters.

## 6. Report

State the PR URL, which issues it links (and with which keyword), and the inherited milestone if one was set.
