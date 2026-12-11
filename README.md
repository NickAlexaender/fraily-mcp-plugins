# Fraily for AI assistants

Fraily is a personal networking CRM. Connect it to Claude, ChatGPT, Grok, Gemini or any MCP client, tell your assistant about the people you meet, and Fraily remembers encounters, promises, plans and who knows whom. Fraily itself runs no AI: your assistant understands what you say, and Fraily stores it.

> The files in this repo are generated from the Fraily app repo (`scripts/buildMcpPlugins.js`); do not edit them here. The Claude and ChatGPT packages follow the platform docs as of 1 December 2026, the MCP Registry entry as of 11 December 2026; the Gemini extension is still *to verify*.

## Server

- URL: `https://mcp.fraily.app/mcp`
- Sign-in: OAuth 2.1. The sign-in page shows a 6-digit code; confirm it in the Fraily app under Settings → Connected assistants.
- Profiles: **Lite** (6 tools, about 1,800 tokens) or **Full** (20 tools plus resources, about 5,000 tokens). You choose when you confirm, and can change it later in the app.

## Connect

| App | How |
|---|---|
| Claude (web, desktop, mobile, Cowork) | Settings → Connectors → Add custom connector → paste the URL |
| Claude Code | `/plugin install fraily --marketplace NickAlexaender/fraily-mcp-plugins`, or only the server: `claude mcp add --transport http fraily https://mcp.fraily.app/mcp` |
| ChatGPT | chatgpt.com/plugins → Add custom MCP server → paste the URL (Business, Enterprise, Edu; Pro read-only) |
| Grok | grok.com/connectors → New Connector → Custom → paste the URL; Grok Build: `grok mcp add --transport http fraily <url>` |
| Gemini CLI | `gemini extensions install https://github.com/NickAlexaender/fraily-mcp-plugins --path gemini` (*to verify*) |
| Cursor, VS Code, others | add a remote MCP server with the URL |

## What is in here

| Folder | For |
|---|---|
| `.claude-plugin/marketplace.json`, `plugins/fraily/` | Claude Code and Cowork plugin (MCP connection and two skills); the same format for the Grok Build marketplace |
| `chatgpt/` | ChatGPT plugin directory submission in the Agent Plugins format (`plugin.json`, `mcp.json`, `skills/`, `assets/`); zip the folder's contents without a wrapping folder |
| `gemini/` | Gemini CLI extension |
| `registry/server.json` | official MCP Registry as `io.github.NickAlexaender/fraily` (checked with the registry's validator) |

Plugins contain only the MCP connection and skills: no hooks, no scripts.

## Privacy

What your assistant reads from Fraily goes to that assistant's provider (Anthropic, OpenAI, xAI, Google …) under their terms. This includes information about your contacts. You can disconnect any assistant at any time in the Fraily app. Privacy policy: [English](https://github.com/NickAlexaender/FRAILY-DATENSCHUTZ/blob/main/PRIVACY%20POLICY.md), [Deutsch](https://github.com/NickAlexaender/FRAILY-DATENSCHUTZ/blob/main/Datenschutz.md) (section 7, connected AI assistants).

## Deutsch

Fraily ist ein persönliches CRM fürs Netzwerken. Verbinde es mit Claude, ChatGPT, Grok oder Gemini, erzähle deiner KI von den Menschen, die du triffst, und Fraily merkt sich Begegnungen, Versprechen und wer wen kennt. Fraily selbst setzt dabei keine KI ein. Die Anmeldung bestätigst du in der App unter Einstellungen → Verbundene Assistenten.

## License

[MIT](LICENSE)
