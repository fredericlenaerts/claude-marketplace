# claude-marketplace

The marketplace for my Claude Code plugins. It holds no plugin code. Each
entry points to the plugin's own repository. The repo is private, because
`mv-skills` is private.

## Install

```
/plugin marketplace add fredericlenaerts/claude-marketplace
/plugin install coding-skills@fredericlenaerts
/plugin install mv-skills@fredericlenaerts
```

Enable one plugin or both. `mv-skills` uses skills from `coding-skills`.

## Plugins

| Plugin | Repository | Use |
|---|---|---|
| `coding-skills` | `fredericlenaerts/coding-skills` (public) | Build, debug, grill, clean up, review and answer reviews. |
| `mv-skills` | `fredericlenaerts/mv-skills` (private) | Mobile Vikings processes: start a ticket, and create or update a Jira ticket. |

To ship a plugin change, merge it in the plugin's repository, then run
`claude plugin marketplace update fredericlenaerts` and
`claude plugin update <plugin>@fredericlenaerts`. This repository changes
only when a plugin is added, removed or renamed.
