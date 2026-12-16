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

**Cursor, ChatGPT and other clients:** see https://theostack.com/docs/mcp for setup.

## Already connected Theostack?

If you added Theostack as a connector before installing this plugin, you now have two Theostack servers at the same address. Remove one of them; the skills work with either.

## Changes to tools

The skills call the server's tools by name. A tool or argument they use is never removed without a note here first, in the release before it goes.

## What it sends

The plugin runs no code on your computer. When Claude or another assistant uses a Theostack tool, it sends that tool's inputs, such as your search words or a Bible reference, to `api.theostack.com`, along with your Theostack sign-in. It may also send a short note on why the tool was called.

The tools only read. With your sign-in, they can read your own Theostack uploads and theological profile.

We record which tools are used, whether each call worked and how long it took. You can turn this off in your Theostack settings. How long we keep data is in our privacy policy: https://theostack.com/privacy

## Privacy and terms

https://theostack.com/privacy · https://theostack.com/terms

## License

MIT
