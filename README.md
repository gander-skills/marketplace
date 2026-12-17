# gander-skills

A Claude Code plugin marketplace with reusable developer tools.

## Install

Inside Claude Code:

```
/plugin marketplace add gander-skills/marketplace
/plugin install gh@gander-skills
```

Or from the shell:

```sh
claude plugin marketplace add gander-skills/marketplace
claude plugin install gh@gander-skills
```

## Plugins

| Plugin | What it offers | Prerequisites |
| --- | --- | --- |
| `gh` | GitHub workflow skills | `git`, authenticated [`gh`](https://cli.github.com) |
| `loop` | Detect-and-fix loops | the `ponytail` plugin |
| `docs` | Documentation MCP servers: [GitMCP](https://gitmcp.io/docs), [GitHub](https://gitmcp.io/github/docs), [Cloudflare](https://docs.mcp.cloudflare.com/mcp) | none |

The `docs` plugin sends your queries to those third-party servers. Turn off any
of them in `/mcp`.

### `gh` skills

| Skill | Description |
| --- | --- |
| `gh:issue` | Analyze an issue, set type and assignee, link, split into sub-issues |
| `gh:issues` | Run one operation over many issues |
| `gh:milestone` | List, fetch and create milestones, file issues onto them |
| `gh:milestones` | Run one operation over many milestones |
| `gh:plan` | Turn a goal or spec into issues and milestones |
| `gh:branch` | Create a `<type>/<issue#>-<slug>` work branch |
| `gh:commit` | Group changes into verified Conventional Commits and push |
| `gh:pr` | Open a PR that links the issues it closes |
| `gh:release` | Trigger the repository's own release workflow after confirmation |

### `loop` skills

Both commit each fix and never bump a version or push.

| Skill | Description |
| --- | --- |
| `loop:audit` | Audit the whole repository and fix until clean |
| `loop:review` | Review the current change and fix until clean |

## License

[MIT](LICENSE)
