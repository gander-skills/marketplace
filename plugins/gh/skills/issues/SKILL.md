---
name: issues
description: Run one operation across many GitHub issues in a single batch — hydrate, set type/assignee, link, or comment on every issue in an explicit list or every issue matching a `gh` search filter. Resolves the filter to a concrete list, shows it, and waits for confirmation before any write, then delegates each issue to gh:issue and ends with one consolidated report. Use when the user asks to do something to "all", "every", "these", or a filtered set of issues — "hydrate every untyped open issue", "assign #12 #15 #20 to me", "comment on all issues in milestone v1". For a single issue, use gh:issue instead.
allowed-tools: Bash(gh:*)
license: MIT
---

Apply one operation to many issues at once. This skill owns only the batch wrapper — resolving the target set, gating on confirmation, looping, and reporting. Every per-issue operation is performed by invoking `gh:issue`, never by calling the GitHub API here. If `gh:issue` isn't available in the session, say so and stop.

For anything about a single issue, `gh:issue` is the right skill — this one exists for when the request is inherently plural.

## 1. Establish the target set

The user gives the batch one of two ways:

- **Explicit list** — issue numbers spelled out (`#12 #15 #20`, "12, 15 and 20"). Use them as-is.
- **Filter** — a description of a set ("all open issues with no type", "everything in milestone v1.2", "issues labelled bug assigned to nobody"). Translate it to GitHub issue search qualifiers and resolve it to a concrete list:

  ```bash
  gh issue list --search "<qualifiers>" --limit 200 --json number,title,labels,milestone,issueType \
    --jq '.[] | "#\(.number)\t\(.title)"'
  ```

  Common qualifiers: `is:open`/`is:closed`, `no:type`, `no:assignee`, `no:milestone`, `label:"bug"`, `milestone:"v1.2"`, `assignee:@me`. Don't invent a filter syntax of your own — pass GitHub's through.

## 2. Show the list and get confirmation

Print the fully resolved list — number and title for every issue — and state what will be done to each. Wait for explicit user confirmation before the first write. A batch write is expensive to unwind, so this gate is not optional.

- **Zero matches:** report that nothing matched and stop. Don't ask the user to confirm an empty batch.
- **One match:** proceed as a batch of one (no special-casing), but still show it and still confirm.

## 3. Loop, delegating each issue to `gh:issue`

After confirmation, for each issue in the list, invoke `gh:issue` with the operation the user asked for — most often the hydrate pass (assignee + type + relations + summary comment), but any `gh:issue` capability applies (set type, set assignee, link blocked-by/relates-to, attach as sub-issue, analyze + comment).

Pass the same operation parameters to every issue in the batch. If the user asked for per-issue variation (different types, different parents), that's a plan, not a batch — point them at `gh:plan`.

## 4. Consolidated report

When the loop finishes — including when some items failed — emit one report: each issue number with its outcome (done / skipped / failed + reason). Do not roll back issues already processed; a re-run over the same filter is safe because `gh:issue`'s operations re-apply the same values.
