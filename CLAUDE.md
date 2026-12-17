# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **public** Claude Code plugin marketplace with the author's own tools (`github.com/gander-skills/marketplace`).

## Conventions

- Talk to the user in whatever language they write to you in.
- Write everything saved to the repository (code, comments, documentation, config descriptions) in English, whatever language the conversation is in.
- Write commit messages in English, in Conventional Commits format (`type(scope): description`).

## Public repository: no confidential data

Applies to everything committed or published: plugins, skills, examples, fixtures, docs, commit messages, issues and PRs.

- No secrets, tokens or personal data.
- Nothing about the author's private infrastructure: hostnames, IPs, domains, paths, service names, configuration.
- Do not copy content from private user-level config, skills, memory or MCP server results into the repository.
- Build only on what is publicly visible (e.g. public GitHub). Use neutral placeholders in examples (`example.com`, `owner/repo`).

## Current state

The `gander-skills` marketplace (`.claude-plugin/marketplace.json`) lists the plugins in `plugins/<name>/`. Change plugins and skills through the `/marketplace` project skill, which keeps versions and `README.md` in step. Ask the author about undecided scope, layout and tooling instead of assuming them.

OpenSpec (`spec-driven` schema) lives in `openspec/`. It is local only and gitignored: never commit it.

## Commands

There is no build, lint or test setup. Validate with:

```sh
claude plugin validate .
```
