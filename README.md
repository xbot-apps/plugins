# xbot-plugins

A private plugin marketplace for Claude Code.

## Install

```bash
claude plugin marketplace add xbot-apps/plugins
claude plugin install example-plugin@xbot-plugins
```

## Plugins

| Plugin | Description |
| :- | :- |
| `example-plugin` | Anthropic's example plugin, copied from [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/example-plugin) at commit `c9308d8`. Licensed under Apache-2.0; see its `LICENSE` |

## Adding a plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` with a `name` equal to the folder name.
2. Add an entry to `.claude-plugin/marketplace.json`.
3. Add a row to the table above.
4. Open a pull request. The `validate` check must pass before merging.

## Releasing

Change `version` in `plugins/<name>/.claude-plugin/plugin.json` only. Users receive updates only when the version changes.
