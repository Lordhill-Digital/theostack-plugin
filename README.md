# Theostack plugin

Skills for theological research with the Theostack library, plus the Theostack MCP server (`https://api.theostack.com/mcp`). You sign in with your Theostack account the first time a tool runs.

| Skill | Use it for |
|---|---|
| `theostack-answer` | Answering a theological question from the library, with citations |
| `theostack-contested` | Surveying a question Christian traditions disagree on, without a verdict |
| `theostack-scripture` | Studying a Bible passage: text, translations, cross-references, commentary |
| `theostack-discovery` | Finding authors, works and collections |

## Install

**Claude Code**

```
claude plugin marketplace add Lordhill-Digital/theostack-plugin
claude plugin install theostack@theostack
```

**Cursor:** install Theostack from the Cursor marketplace.

**ChatGPT and Codex:** install Theostack from the OpenAI plugin directory.

Setup for other clients, limits and the free allowance: https://theostack.com/docs/mcp

## Already connected Theostack?

If you added Theostack as a connector before installing this plugin, you now have two Theostack servers at the same address. Remove one of them; the skills work with either.

## Changes to tools

The skills call the server's tools by name. A tool or argument they use is never removed without a note here first, in the release before it goes.

## Privacy and terms

https://theostack.com/privacy · https://theostack.com/terms

## License

MIT
