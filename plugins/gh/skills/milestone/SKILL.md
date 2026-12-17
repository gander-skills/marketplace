---
name: milestone
description: Manage GitHub milestones for this repo via gh — list every milestone (when none is named), fetch specific milestones by title or number, create one or more new milestones, and take a plan of work and file its issues onto the milestones that match (creating milestones as needed). Use when the user asks to see milestones, check milestone progress, create a milestone, plan a release/iteration into milestones, or assign issues to milestones.
allowed-tools: Bash(gh:*)
license: MIT
---

Manage GitHub milestones for the current repo's `gh` remote. Four independent capabilities — use whichever the request calls for, in whatever combination:

1. List all milestones (the default when the user names none)
2. Fetch specific milestones by title or number
3. Create one or more new milestones
4. Take a plan of work and assign its issues to the milestones that match

GitHub has no `gh milestone` subcommand — milestones are a REST-only resource (`gh api repos/{owner}/{repo}/milestones`). Issue↔milestone assignment is the one part `gh` exposes directly, via `gh issue edit --milestone`. Never guess `{owner}/{repo}` — let `gh` resolve it from the current directory's remote.

Milestones carry `title`, `state` (`open`/`closed`), `description`, `due_on`, and computed `open_issues`/`closed_issues` counts. The REST API keys a single milestone by its **number**, not its title — capability 2 covers resolving a title to a number.

## 1. List all milestones

When the user asks about milestones without naming one, list them all. Default to open milestones; pass `state=all` only when the user wants closed ones too:

```bash
gh api repos/{owner}/{repo}/milestones --paginate -X GET -f state=open \
  --jq '.[] | "#\(.number)\t\(.title)\t\(.open_issues) open / \(.closed_issues) done\t\(.due_on // "no due date")"'
```

Sort by due date when the user is asking "what's next" rather than "what exists":

```bash
gh api repos/{owner}/{repo}/milestones --paginate -X GET -f state=open -f sort=due_on -f direction=asc \
  --jq '.[] | "#\(.number)\t\(.title)\t\(.due_on // "no due date")"'
```

Report the title, the open/closed issue split (that's the progress signal), and the due date. If there are no milestones at all, say so plainly rather than printing an empty table.

## 2. Fetch specific milestones

When the user names milestones ("show me the v2.0 milestone", "how's the Q3 milestone doing"), fetch just those.

If given a **number**, fetch directly:

```bash
gh api repos/{owner}/{repo}/milestones/<number>
```

If given a **title** (the common case), resolve it to a number first — the API has no lookup-by-title endpoint, so filter the list client-side. Match case-insensitively and tell the user if nothing matched rather than silently returning empty:

```bash
gh api repos/{owner}/{repo}/milestones --paginate -X GET -f state=all \
  --jq '.[] | select((.title | ascii_downcase) == ("<title>" | ascii_downcase)) | {number, title, state, description, due_on, open_issues, closed_issues}'
```

To also show which issues sit under a milestone, use `gh issue list` — it accepts the milestone title or number:

```bash
gh issue list --milestone "<title>" --state all --limit 200 --json number,title,state \
  --jq '.[] | "#\(.number)\t\(.state)\t\(.title)"'
```

## 3. Create new milestones

Only `title` is required. Add `description` and `due_on` when the user gives them — `due_on` must be ISO 8601 UTC (`2026-12-31T23:59:59Z`); if the user says "end of Q2" or "June", convert it and state the concrete date you used so they can correct it.

```bash
gh api repos/{owner}/{repo}/milestones -X POST \
  -f title="<title>" \
  -f description="<description>" \
  -f due_on="2026-06-30T23:59:59Z"
```

Before creating, list existing milestones, closed ones included (`state=all`), and skip any whose title already exists — creating a duplicate title is allowed by the API but almost never what the user wants. For a batch ("make milestones for v1.1 through v1.4"), create them one call at a time and report each number as it's assigned.

To adjust one afterward (close it, shift the due date, edit the text), PATCH by number:

```bash
gh api repos/{owner}/{repo}/milestones/<number> -X PATCH -f state=closed
```

## 4. Assign a plan's issues to matching milestones

The input is a plan of work that groups issues — an OpenSpec change's `tasks.md`, a roadmap doc, a release checklist, or just a list the user pastes ("#12 and #14 go in v2.0, #15–#17 in v2.1"). The job is to file each issue onto the milestone that fits.

1. **Establish the target milestones.** For each group in the plan, find the matching existing milestone (capability 2). If a group has no milestone yet, create it (capability 3) — confirm the title and due date with the user first unless the plan states them explicitly.
2. **Map issues to milestones.** Ground the mapping in the plan's own grouping, not a guess. If the plan references issues only by description, resolve them to numbers with `gh issue list --search "<text>" --json number,title` and show the user the resolved mapping before writing anything.
3. **Assign.** One issue at a time — `gh issue edit` takes the milestone by title, not number:

   ```bash
   gh issue edit <number> --milestone "<title>"
   ```

   To move an issue out of a milestone, `gh issue edit <number> --remove-milestone`.
4. **Verify and report.** List each target milestone's issues (`gh issue list --milestone "<title>" --state all --limit 200`) and report the final grouping — which issues landed where, and any plan entries that couldn't be resolved to a real issue.

Never assign an issue to a milestone that doesn't exist yet — `gh issue edit --milestone` errors on an unknown title. Create the milestone in step 1 first.

## Out of scope

- **Projects (v2)** — a separate GitHub feature with its own API; this skill only touches classic milestones.
- **Priority / custom fields** — those live on Projects, not milestones.
- **Cross-repo milestones** — GitHub milestones are per-repo; a plan spanning several repos needs one run per repo.
