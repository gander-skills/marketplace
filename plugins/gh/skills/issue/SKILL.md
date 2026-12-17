---
name: issue
description: Manage GitHub issues for this repo via gh — analyze an issue against the codebase and leave a findings comment, set its type (Bug/Feature/Task) and assignee, link it to other issues with blocked-by/blocking/relates-to/security-alert relations, attach it as a sub-issue (new or existing) to a parent, and hydrate an issue in one pass (assignee + type + relations + summary comment). Use when the user asks to triage issues, review open issues, set issue type or assignee, link/block/relate issues, split an issue into sub-issues, or hydrate an issue.
allowed-tools: Bash(gh:*)
license: MIT
---

Manage GitHub issues for the current repo's `gh` remote. Six independent capabilities — use whichever the request calls for, in whatever combination — plus a "hydrate" pass that composes several of them at once:

1. Analyze an issue and leave a comment
2. Set an issue's type (Bug / Feature / Task)
3. Set an issue's assignee
4. Link issues with blocked-by / blocking relations
5. Link issues with relates-to / security-alert relations
6. Attach an issue (new or already-existing) as a sub-issue of a parent

Detecting and proposing a split is not a separate capability — both §1 and §7 apply the same check (see "Detecting and proposing a split" below) whenever they analyze an issue, and once the user confirms a split, execution reuses §6 (sub-issue attach) and, when order matters, §4 (blocked-by) exactly as documented there.

All commands below assume `gh` is authenticated and run from inside the repo (so `{owner}/{repo}` resolve via `gh api repos/{owner}/{repo}/...`). Never guess the repo — let `gh` resolve it from the current directory's remote.

Out of scope, deliberately: **Priority** (not a native issue field — it only exists as a custom field on a GitHub Project v2, which this skill does not manage) and **PR/branch linking** (not implemented).

## 1. Analyze an issue and comment

Before commenting, actually read the issue and ground the analysis in the real codebase — don't paraphrase the issue back:

```bash
gh issue view <number> --json title,body,labels,comments
```

Then read the relevant source (grep for the function/file the issue names, trace callers, check for existing specs under `openspec/specs/` if the project uses OpenSpec). Before posting anything, check whether the issue should be split — see "Detecting and proposing a split" below; that check runs here, before any `gh` write call, not after. If it fires, present the proposed split instead of (or alongside) the findings comment and stop there pending confirmation. If it doesn't fire, post findings as usual:

```bash
gh issue comment <number> --body "..."
```

Keep the comment factual and specific (file:line, reproduction, what was found) — not a restatement of the issue. If the analysis produced an OpenSpec change proposal, link its path in the comment (e.g. `openspec/changes/<name>/`).

This `gh issue comment` mechanism is the same one the hydrate pass (§7) reuses for its summary comment — there is only one comment-posting path in this skill, used for two different kinds of content (findings vs. a hydration summary).

## 2. Set issue type

GitHub issue types are a repo/org-level enum, not free text. List what's actually configured before assuming `Bug`/`Feature`/`Task` are the only options:

```bash
gh api graphql -f query='query { repository(owner:"<owner>", name:"<repo>"){ issueTypes(first:20){ nodes { id name } } } }'
```

Set the type by name via REST PATCH (the API resolves the name to the type's id):

```bash
gh api repos/{owner}/{repo}/issues/<number> -X PATCH -f type="Bug"
```

Verify:

```bash
gh issue view <number> --json issueType --jq .issueType.name
```

Note: `--json type` fails — the field is `issueType` (an object with `.name`), not `type`.

Classification heuristic: **Bug** = existing behavior is wrong/unsafe (crashes, security holes, contradicts an existing spec). **Feature** = new capability that doesn't exist yet. **Task** = everything else — config/rename/housekeeping/perf tuning of existing behavior that isn't new capability and isn't broken behavior.

## 3. Set issue assignee

Assign the currently authenticated `gh` user (this skill always assigns to that account — it does not take an arbitrary assignee):

```bash
gh issue edit <number> --add-assignee @me
```

Verify:

```bash
gh issue view <number> --json assignees --jq '.assignees[].login'
```

## 4. Link issues with blocked-by / blocking relations

Use this when issue A can't correctly be implemented (or its spec/design written) until issue B lands — e.g. both modify the same requirement/code path, or A's design assumes B's outcome. Don't link issues that merely touch the same file without an actual ordering constraint; note that as a plain comment instead (see §5 for the same underlying pattern).

The dependency endpoint needs the issue's **database id**, not its number:

```bash
gh api repos/{owner}/{repo}/issues/<number> --jq .id
```

Then create the relation (A is blocked by B — pass B's database id, force it typed as an integer with `-F`, not `-f`):

```bash
gh api repos/{owner}/{repo}/issues/<A-number>/dependencies/blocked_by -X POST -H "Accept: application/vnd.github+json" -F issue_id=<B-database-id>
```

List existing dependencies before adding, to avoid duplicates:

```bash
gh api repos/{owner}/{repo}/issues/<number>/dependencies/blocked_by
gh api repos/{owner}/{repo}/issues/<number>/dependencies/blocking
```

Remove one if it turns out wrong:

```bash
gh api repos/{owner}/{repo}/issues/<A-number>/dependencies/blocked_by/<B-database-id> -X DELETE
```

## 5. Link issues with relates-to / security-alert relations

GitHub has no native relation type for either of these — confirmed by introspecting the GraphQL schema (`__schema`): there is no `RELATES_TO` (or similar) entry among the issue-dependency enums, and `SecurityAdvisory` / `RepositoryVulnerabilityAlert` (Dependabot alerts) are separate GraphQL types with no field connecting them to an `Issue`. Do not attempt to use the `dependencies` API (§4) or `sub_issues` API (§6) for these — they are the wrong relation kind and will misrepresent the relationship.

The only mechanism available is a plain `#N` mention, which GitHub auto-converts into a timeline cross-reference:

```bash
gh issue comment <A-number> --body "Relates to #<B-number>."
```

```bash
gh issue comment <A-number> --body "Security alert: relates to #<B-number>."
```

For a one-way note (A mentions B but B doesn't need to know), comment on A only. For a mutual relates-to, comment on both A and B. This is the same pattern already used for the non-blocking "cross-commented" case in §4 — `relates-to`/`security-alert` just name that pattern explicitly instead of leaving it implicit.

## 6. Attach an issue as a sub-issue of a parent

Sub-issues are a hierarchy (parent/child), separate from blocked-by/blocking (ordering, §4) and relates-to/security-alert (soft cross-reference, §5). A split-out piece of work is usually a sub-issue; a piece of work that must land first but isn't a sub-part of the parent is usually a blocked-by relation instead — pick based on which relationship is actually true, not by default.

**New child issue** — create it first, then attach:

```bash
gh issue create --title "..." --body "..."
```

**Already-existing child issue** — skip creation, go straight to attaching. Either way, get both database ids (parent and child):

```bash
gh api repos/{owner}/{repo}/issues/<number> --jq .id
```

Attach a child issue (new or existing) to its parent — the call is identical either way, it only depends on whether `<child-database-id>` came from a just-created issue or an already-existing one:

```bash
gh api repos/{owner}/{repo}/issues/<parent-number>/sub_issues -X POST -F sub_issue_id=<child-database-id>
```

Verify:

```bash
gh api repos/{owner}/{repo}/issues/<parent-number>/sub_issues
```

## 7. Hydrate an issue

Composes the capabilities above into one pass over one or more issue numbers: assignee (§3) + type (§2, when given) + relations (§4/§5/§6, when given) + one summary comment (§1's comment mechanism) listing what was set. Does not touch Priority or PR/branch links — this skill doesn't implement either.

For each issue:

1. Set assignee (§3).
2. If a type was given, set it (§2).
3. For each relation given, create it with the matching capability: parent → §6, blocked-by/blocking → §4, relates-to/security-alert → §5.
4. Check whether the issue should be split — see "Detecting and proposing a split" below. Run this check regardless of whether a type or relations were given; it isn't skipped just because other hydrate inputs were provided. If it fires, propose the split now, before the summary comment.
5. Post one comment (§1's `gh issue comment`) summarizing what was actually set — e.g. "Hydrated: assignee @octocat, type Bug, blocked-by #12, relates-to #15." Only mention what was actually changed this pass, not a restatement of the issue.

Only reference an OpenSpec change path (`openspec/changes/<name>/`) in the summary comment when the user explicitly asked for that, or `openspec list --json` shows an active change — never infer OpenSpec involvement otherwise.

## Detecting and proposing a split (used by §1 and §7)

This is one definition, applied identically whether it's triggered from §1's analyze step or §7's hydrate loop — don't re-derive it separately per call site.

An issue qualifies for a proposed split when, in combination:

- it describes at least two or three independently-shippable pieces of work
- it spans multiple unrelated code areas/modules
- and/or its size (checklists, multiple Acceptance Criteria sections) signals more than one unit of work

These signals are read qualitatively, not scored — there's no threshold to compute, just a judgment call grounded in the issue body/labels/comments already read in §1's first step.

**If the heuristic doesn't fire**, proceed with §1/§7 exactly as before — no split proposal, no change in behavior.

**If it fires**, do not create, attach, or edit anything on GitHub yet. Present the proposed split in the conversation: candidate child issue titles and one-line summaries. Take no `gh` action (create, attach, edit) toward the split until the user gives explicit confirmation.

**If the user declines or doesn't confirm**, take no further action — no child issues created, no links added, no parent edit. Leave the issue exactly as §1/§7 would have without a split proposal.

**If the user confirms**, execute in this order:

1. Create and attach each child issue under the parent using §6 exactly as documented there — no new API call shape.
2. If the child issues have an order stated or implied by the issue text (one assumes another's outcome), link them with blocked-by using §4 exactly as documented there, including its existing check for duplicate dependencies before adding.
3. Mark the parent as a tracking issue: update its title and/or body to reference the new sub-issues, via `gh issue edit <number> --body "..."` (and `--title` when appropriate). This step only runs after step 1 succeeds — never independently of a confirmed split.

```bash
gh issue edit <parent-number> --body "..."
```
