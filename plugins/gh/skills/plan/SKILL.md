---
name: plan
description: Turn a goal, spec, or roadmap into a structured set of GitHub issues and milestones — read the repo's current issues for context, break the work into issues, then persist and wire them up by delegating batch writes to gh:issues (hydrate, uniform linking) and gh:milestones (create, assign). Use when the user wants to plan a feature or release, break an epic down into issues, lay out a body of work with dependencies and milestones, or otherwise says "plan this", "break this into issues", "zaplanuj prace", or "rozpisz to na issues".
allowed-tools: Bash(gh:*)
license: MIT
---

Turn a body of work into a plan that lives on GitHub: a set of issues, their type/assignee/relations, an epic where one is warranted, and milestones grouping it all. This skill owns the **planning judgment** — how to slice the work, what blocks what, what deserves an epic. It owns almost nothing about the GitHub API directly: batch writes over the confirmed set (hydrate, uniform-target linking, milestone create/assign) go through `gh:issues` or `gh:milestones`, using those skills exactly as documented. A relation that genuinely varies per issue pair (e.g. each child blocked by a *different* other issue) doesn't fit `gh:issues`' "same operation, same parameters" batch model — `gh:issues` itself says so — so that one case still calls `gh:issue` capability 4 directly, per pair. If `gh:issues` or `gh:milestones` is unavailable in the session, say which one is missing rather than hand-rolling `gh api` calls or falling back to the singular skill.

Five capabilities — a normal planning run uses several in order, but each stands alone:

1. Pull current issues as planning context
2. Fetch specific issues named in the request
3. Break the goal into issues and persist each one hydrated
4. Plan and create the milestones that group the work
5. Wire up structure — relations, blockers, and an epic when warranted

## 1. Pull current issues as context

When the user hasn't named specific issues, read what already exists so the plan doesn't duplicate open work or contradict it. These are the same read commands `gh:issue` is built on — use them directly here; route only writes through `gh:issue`:

```bash
gh issue list --state open --limit 200 --json number,title,labels,milestone,issueType \
  --jq '.[] | "#\(.number)\t\(.issueType.name // "-")\t\(.milestone.title // "-")\t\(.title)"'
```

Widen to `--state all` when the plan needs to account for recently-closed work. Skim titles for overlap with the goal before proposing any new issue — an existing issue that already covers a slice should be reused (and maybe re-milestoned in capability 4), not recreated.

## 2. Fetch specific issues

When the request names issues ("plan the follow-ups to #12 and #14"), read them in full so the plan builds on their actual content, not their titles:

```bash
gh issue view <number> --json title,body,labels,comments,milestone,issueType
```

## 3. Break the goal into issues and persist them hydrated

This is the core of a planning run.

1. **Slice the work.** Produce a list of independently-shippable issues — each one a single unit of work with a clear outcome, not a bucket of unrelated tasks. Ground the slicing in the spec/goal's own structure (its sections, acceptance criteria, OpenSpec `tasks.md` groups) rather than inventing a taxonomy. Apply the same judgment `gh:issue`'s "detecting and proposing a split" section uses — if a candidate issue itself spans multiple unrelated areas or is really two or three shippable pieces, split it further.
2. **Show the plan first.** Present the proposed issues — titles, one-line summaries, and the intended type/milestone/relations for each — in the conversation and get confirmation before creating anything on GitHub. A planning run makes many writes; a wrong slice is expensive to unwind.
3. **Create, then hydrate.** Create each confirmed issue, then hand the whole set of numbers to `gh:issues` for the hydrate pass (assignee, type, any relations, a one-line summary comment) — one batch call rather than a per-issue `gh:issue` invocation. `gh:issues` shows the resolved list and gates on confirmation itself; that's in addition to, not a replacement for, this skill's own plan-level confirmation in step 2. Don't set type/assignee/links with your own `gh` calls; that's what the hydrate pass is for.

## 4. Plan and create milestones

When the work spans more than one release or iteration, group the issues into milestones via `gh:milestones`:

- Hand it the milestone titles/due dates the plan needs to create (confirm titles and due dates with the user unless the goal states them) — it loops over `gh:milestone` capability 3 per milestone.
- Hand it the issue→milestone grouping the plan already established to file issues onto those milestones — it loops over `gh:milestone` capability 4 per milestone.

If the work fits a single existing milestone, skip creation and just pass the grouping straight to `gh:milestones`.

## 5. Wire up structure — relations, blockers, epics

Structure is a judgment call, not a default — add a link only where a real constraint exists.

- **Blocked-by / blocking**: when issue A genuinely can't be implemented or designed until B lands — shared code path, A's design assumes B's outcome. Not for issues that merely touch the same file. Each pair usually names a *different* B, which is per-issue variation `gh:issues` doesn't batch — call `gh:issue` capability 4 directly, once per pair.
- **Relates-to**: a soft cross-reference — same area, useful context, no ordering constraint. When every issue in a group relates to the *same* other issue, hand the group to `gh:issues` (capability 5, uniform target); when targets vary per pair, use `gh:issue` capability 5 directly per pair, same reasoning as blocked-by.
- **Epic**: create one when the plan produces several issues that together deliver one coherent capability and the user will want a single place to track their progress. An epic here is a **tracking issue with sub-issues** — create the parent, then attach the whole set of children to it in one `gh:issues` batch call (capability 6, uniform target: the same parent for every child), and link children with blocked-by (above) where order matters. Don't create an epic for a lone issue or for two unrelated issues that happen to share a milestone — a milestone is already the grouping mechanism for that.

Order the wiring after the issues exist (capability 3): relations and sub-issue links need both endpoints' numbers.

## 6. Report

Summarize the finished plan: each issue created (number, title, type, milestone), the epic and its children if one was created, the blocked-by/relates-to links added, the milestones and their contents, and any existing issues the plan reused instead of recreating. Note anything from the goal that was deliberately left out of scope.
