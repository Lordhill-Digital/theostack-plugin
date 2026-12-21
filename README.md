# Theostack plugin

Skills for theological research with the Theostack library, plus the Theostack MCP server (`https://api.theostack.com/mcp`). You sign in with your Theostack account the first time a tool runs.

| Skill | Use it for |
|---|---|
| `theostack-answer` | Answering a theological question from the library, with citations |
| `theostack-contested` | Surveying a question Christian traditions disagree on, without a verdict |
| `theostack-scripture` | Studying a Bible passage: text, translations, cross-references, commentary |
| `theostack-discovery` | Finding authors, works and collections |

## Getting started

To add Theostack to Claude, Cursor, ChatGPT or another assistant, see https://theostack.com/docs/mcp.

## Already connected Theostack?

If you added Theostack as a connector before you added this plugin, you now have two Theostack servers at the same address. Remove one of them; the skills work with either.

## Changes to tools

The skills call the server's tools by name. A tool or argument they use is never removed without a note here first, in the release before it goes.

## What it sends

The plugin contains no code. When Claude or another assistant uses a Theostack tool, it sends that tool's inputs, such as your search words or a Bible reference, to `api.theostack.com`, along with your Theostack sign-in. It may also send a short note on why the tool was called.

The tools only read, with one exception: when no tool fits, the assistant can send a short note saying what it needed, which we keep only if you allow usage analytics. With your sign-in, the tools can read your own Theostack uploads and theological profile.

We record which tools are used, whether each call worked and how long it took. You can turn this off for your account, on theostack.com or in the mobile app. Our privacy policy says how, and how long we keep data: https://theostack.com/privacy

## Privacy and terms

https://theostack.com/privacy · https://theostack.com/terms

## License

MIT
