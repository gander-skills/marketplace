---
name: marketplace
description: Creates or modifies a plugin or skill in this marketplace repository and keeps versions and README in step. Use when the user says "/marketplace", "add a plugin", "add a skill", "dodaj plugin", "dodaj skill", or asks to change anything under plugins/.
---

Own two things: routing the authoring to an existing skill, and the version and
README bookkeeping. The rules in `CLAUDE.md` apply.

## 1. Author

- New plugin: `plugin-dev:create-plugin` or `plugin-dev:plugin-structure`.
  Layout: `plugins/<name>/.claude-plugin/plugin.json` and
  `plugins/<name>/skills/<skill>/SKILL.md`.
- New or edited skill: `skill-creator:skill-creator` and
  `plugin-dev:skill-development`. Match an existing skill in the same plugin.
- Then run the `plugin-dev:plugin-validator` and `plugin-dev:skill-reviewer`
  agents on what changed and fix what they flag.

These come from the `plugin-dev` and `skill-creator` plugins. If one is not
available, say which and stop.

## 2. Pick the version bump

- Breaking change: major, or minor while the major version is `0`.
- New skill or capability: minor.
- Fix or behaviour tweak: patch.
- Mixed: the highest wins. Unclear: ask.

A new plugin starts at `0.1.0`, with author `Adam Gąsowski <gander-skills@gander.tools>`.

## 3. Bookkeeping (always)

1. A new plugin keeps `0.1.0` and gets a marketplace entry; only the
   marketplace takes the minor bump. Otherwise bump `version` in the plugin's `plugin.json`; update its `description` if a
   skill was added or removed.
2. Copy that `version` and `description` to the plugin's entry in
   `.claude-plugin/marketplace.json`.
3. Bump the marketplace's top-level `version` by the same level.
4. Update the plugin and skill tables and prerequisites in `README.md`.

## 4. Validate and report

Run `claude plugin validate .` and, if an OpenSpec change is active,
`openspec validate "<name>" --strict`. Report what changed, the new versions and
the results.
