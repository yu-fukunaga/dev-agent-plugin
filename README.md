# dev-agent-plugin

Development skills that work in Claude Code and Antigravity (`agy`). This repository is a single plugin named `yu-dev`.

## Install

### Claude Code

```
/plugin marketplace add yu-fukunaga/dev-agent-plugin
/plugin install yu-dev@dev-agent-plugin
```

### Antigravity CLI (agy)

```
agy plugin install https://github.com/yu-fukunaga/dev-agent-plugin
```

## Layout

| Path | Read by |
| --- | --- |
| `skills/<name>/SKILL.md` | All tools (the only place content lives) |
| `plugin.json` | Antigravity (agy) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude Code |
| `.pre-commit-config.yaml` | [pre-commit](https://pre-commit.com/) (hooks this repository uses on itself) |

The `plugin.json` files have no `version` on purpose: every push to `main` is a new release.

## Adding a skill

Create `skills/<name>/SKILL.md` with `name` (same as the folder) and `description` in the frontmatter.

This repository is meant to be public. Keep skills tied to a client, a company or a personal setup out of it.

## License

MIT
