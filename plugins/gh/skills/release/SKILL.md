---
name: release
description: Starts the current repo's own release process — detects whether a GitHub Actions release workflow (tag-triggered or workflow_dispatch-triggered) exists, works out the correct semver bump from Conventional Commits since the last release, and triggers that workflow after explicit confirmation. Never edits version files, CHANGELOG.md, or any other repo content itself. Use when the user says "/release", "release this", "cut a release", "zrób release", "wypuść release", "wersja X.Y.Z", or otherwise asks to ship a new version of the current repo.
allowed-tools: Bash(git:*), Bash(gh:*)
license: MIT
---

Trigger the current repo's own release automation — never perform the
release yourself. This skill's job ends at "the right workflow ran with
the right version"; bumping version files, writing changelogs, and
publishing artifacts are the target repo's release workflow's job, not
this skill's.

Out of scope, deliberately: repos with more than one independent version
source (monorepos/multi-package repos), and release automation that isn't
GitHub Actions.

## 1. Detect whether a release workflow exists

```bash
ls .github/workflows/*.yml .github/workflows/*.yaml 2>/dev/null
```

Read each workflow file found. A workflow counts as a release workflow if
its `on:` block has either:

- `push.tags` (commonly a pattern like `v*` or `*.*.*`), or
- `workflow_dispatch` **and** the workflow's file name, `name:`, or job
  names suggest release (`release`, `publish`, `tag`)

If no workflow file matches either shape (including when
`.github/workflows/` doesn't exist at all), tell the user no release
workflow was detected in this repo and stop. Do not fall back to `gh
release list` as a substitute signal — past releases (possibly created by
hand) don't prove that pushing a tag or dispatching a workflow now will
produce a new one.

## 2. Check for multiple version sources

Look for more than one independent version manifest in the repo root (and
one level into any obvious package dirs): `package.json`, `Cargo.toml`,
`pyproject.toml`, `*.gemspec`, `VERSION`, per-plugin `plugin.json` files
under a `plugins/*/` layout, etc. If more than one independent version
source is found, tell the user multi-package repos aren't supported by
this skill and stop — don't guess which one to release.

## 3. Find the last release point

```bash
git fetch --tags
git tag --sort=-v:refname
```

Filter to stable semver tags (`vX.Y.Z` or `X.Y.Z`); ignore pre-release
tags. The first (highest) one is the last release point.

If no local tags exist, fall back to `gh release list --limit 1` and use
that release's tag name. If that's also empty, tell the user there's no
prior release to diff against, and ask whether to treat the entire commit
history as "since last release" (this can be a lot — confirm before
proceeding) or to pick a specific starting point.

Note whether existing tags use a `v` prefix or not — the new tag this
skill creates later must match that convention.

## 4. Classify the change since the last release

```bash
git log <last-tag>..HEAD --format='%h %s%n%b'
```

A commit is "on-scope" for classification if its subject matches
`^(feat|fix|perf|refactor|docs|style|test|chore|ci|build)(\(.+\))?(!)?:`.

If fewer than half of the commits since the last tag match that shape,
the history doesn't reliably follow Conventional Commits — don't guess.
Tell the user classification isn't reliable and ask them directly which
bump type (patch/minor/major) to use, then skip to step 5 with their
answer.

Otherwise, classify from the on-scope commits, most severe wins:

- Any type with `!` (`feat!`, `refactor!`, ...) or a `BREAKING CHANGE:` footer → **major** — except
  when the current version's major component is `0`, where this becomes
  **minor** instead (pre-1.0 convention: nothing is stable enough yet for
  a "major" to mean anything, so breaking changes still bump minor).
- Any `feat` (no `!`) → **minor**.
- Only `fix`/`perf` (no `feat`, no breaking marker) → **patch**.
- Only `docs`/`style`/`refactor`/`test`/`chore`/`ci`/`build` → nothing
  release-worthy; tell the user there's nothing to release and stop.

Show the user the proposed bump type and the commits that justified it
before moving on.

## 5. Confirm before triggering anything

Triggering a release is externally visible and effectively irreversible
(published tag, possibly a public release artifact) — never skip
confirmation.

- **Patch or minor bump**: ask for one explicit confirmation ("proceed
  with a `<type>` release, `<old>` → `<new>`?"). Don't trigger anything
  until the user confirms.
- **Major bump, not explicitly requested by the user's own original
  request**: ask for confirmation twice, separately — the second ask
  should make clear this is a major/breaking release, not a rubber-stamp
  repeat of the first question.
- **Major bump the user's own request already named explicitly** (e.g.
  they said "do a major release" or "bump to 2.0.0"): one confirmation is
  enough — but still ask at least once. Never trigger a major release
  unconfirmed, even when the user asked for major by name.

Before triggering, check that the current branch is the default branch and
matches `origin` (`git rev-list --left-right --count HEAD...@{u}` prints
`0 0`). If not, stop and say why: a tag or dispatch would release the wrong
commit.

If the user declines at any point, stop without triggering anything.

## 6. Trigger the workflow

Compute the new version from the last release point and the confirmed
bump type (standard semver increment).

**Tag-triggered workflow:**

```bash
git tag -a <new-tag> -m "Release <new-tag>"
git push origin <new-tag>
```

Use the tag prefix convention detected in step 3 (`v1.2.3` vs `1.2.3`).

**`workflow_dispatch`-triggered workflow:**

Read the workflow file's `on.workflow_dispatch.inputs` to see what it
expects. If it declares a version-shaped input (e.g. `version`,
`release_version`, `tag`), pass it:

```bash
gh workflow run <workflow-file> -f <input-name>=<new-version>
```

If it declares no inputs, run it with none. If it declares a required
input the skill can't infer from context, ask the user for that value
before running.

Never edit any file in the repo as part of this step — version bumping,
changelog generation, and publishing are the triggered workflow's
responsibility.

## 7. Report

Summarize: which release workflow was detected (file + trigger type), the
last release point, the classified (or user-chosen) bump type and why,
what was confirmed, and the exact action taken (tag pushed, or workflow
run and its URL from `gh run list --workflow <workflow-file> --limit 1`).
