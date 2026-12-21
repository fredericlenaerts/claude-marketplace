# claude-marketplace

The marketplace for my Claude Code plugins. It holds no plugin code. Each
entry points to the plugin's own repository.

This repository is private, because `mv-skills` is private. You need GitHub
access to both this repository and `fredericlenaerts/mv-skills`.

## Install

```
/plugin marketplace add fredericlenaerts/claude-marketplace
/plugin install coding-skills@fredericlenaerts
/plugin install mv-skills@fredericlenaerts
```

Install `coding-skills` alone for general coding work. Install `mv-skills`
for Mobile Vikings work. `mv-skills` calls `coding-skills:grill` and
`coding-skills:tdd`, so install both.

## Plugins

| Plugin | Repository | Use |
|---|---|---|
| `coding-skills` | [`fredericlenaerts/coding-skills`](https://github.com/fredericlenaerts/coding-skills) (public) | General coding skills: build, debug, clean up, review and answer reviews. |
| `mv-skills` | `fredericlenaerts/mv-skills` (private) | Mobile Vikings processes: start an FE ticket, and create or update a Jira ticket. |

### coding-skills

| Skill | Use |
|---|---|
| `tdd` | Build a feature or bug fix test-first. |
| `diagnose` | Find the root cause of a bug with competing hypotheses, then fix it. |
| `grill` | Ask questions one round at a time until no decision is open. |
| `simplify` | Clean up the code that a branch changes. |
| `ready` | Make a branch ready for review. |
| `review` | Review a pull request or branch for bugs and rule breaks. |
| `address-review` | Verify, fix, answer and resolve the review comments on a pull request. |
| `delegate` | Plan and review a task. Send all execution to Sonnet subagents. |

### mv-skills

| Skill | Use |
|---|---|
| `start-ticket` | Start an FE ticket: read its context, map the criteria onto the code, settle the open decisions, write a spec, then build it test-first. |
| `jira-ticket` | Create or update a ticket on the FE board in house style, with a duplicate search and a checked write. |

`mv-skills` also ships a hook. It checks every Jira create, edit and link
against the house rules, also when no skill runs.

## Requirements

- `mv-skills` needs the Atlassian connector (Jira and Confluence).
- `diagnose` and `jira-ticket` can read Sentry. They need the Sentry MCP
  server for that.

## Update

Merge the change in the plugin's own repository. Then run:

```
claude plugin marketplace update fredericlenaerts
claude plugin update <plugin>@fredericlenaerts
```

This repository changes only when a plugin is added, removed or renamed.
For the details of one plugin, read the README in its repository.
