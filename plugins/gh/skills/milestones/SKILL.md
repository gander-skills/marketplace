---
name: milestones
description: Run one operation across many GitHub milestones in a single batch — create, edit, close, or assign issues to every milestone in an explicit list or every milestone matching a filter over state / due date / title. Resolves the set, shows it, and waits for confirmation before any write, then delegates each milestone to gh:milestone and ends with one consolidated report. Use when the user asks to act on "all", "every", or a filtered set of milestones — "create milestones v1.1 through v1.4", "close every milestone past its due date", "bump the due date on all Q3 milestones". For a single milestone, use gh:milestone instead.
allowed-tools: Bash(gh:*)
license: MIT
---

Apply one operation to many milestones at once. This skill owns only the batch wrapper — resolving the target set, gating on confirmation, looping, and reporting. Every per-milestone operation is performed by invoking `gh:milestone`, never by calling the GitHub API here. If `gh:milestone` isn't available in the session, say so and stop.

For anything about a single milestone, `gh:milestone` is the right skill — this one exists for when the request is inherently plural.

## 1. Establish the target set

Two ways in:

- **Explicit list** — titles or numbers spelled out ("v1.1, v1.2, v1.3, v1.4", "milestones 3 and 5"), or a to-create list ("v1.1 through v1.4"). Use as-is.
- **Filter** — a description of a set ("every open milestone past its due date", "all milestones with 'Q3' in the title"). Resolve it client-side against the milestone list (`gh:milestone` capability 1 covers the fetch), matching on `state`, `due_on`, and title — the same fields `gh:milestone` already works with. No new filter syntax.

  ```bash
  gh api repos/{owner}/{repo}/milestones --paginate -X GET -f state=all \
    --jq '.[] | "#\(.number)\t\(.title)\t\(.state)\t\(.due_on // "no due date")"'
  ```

## 2. Show the list and get confirmation

Print the fully resolved list — title (and number, for existing ones) — and state what will be done to each. Wait for explicit confirmation before the first write.

- **Zero matches:** report it and stop, no confirmation prompt.
- **One match:** proceed as a batch of one, still shown and still confirmed.

## 3. Loop, delegating each milestone to `gh:milestone`

After confirmation, for each milestone in the list invoke `gh:milestone` with the requested operation — create (capability 3), edit/close via PATCH (capability 3), or file a group of issues onto it (capability 4). Same parameters for every milestone in the batch; per-milestone variation of intent means it's a plan (`gh:plan`), not a batch.

## 4. Consolidated report

One report at the end: each milestone with its outcome (created / updated / skipped-already-exists / failed + reason). No rollback of milestones already processed; `gh:milestone` skips titles that already exist, so a re-run is safe.
