# Fraily for Claude

Fraily is a personal CRM for your professional network. This plugin connects Claude to your Fraily account so you can tell Claude about the people you meet, and Fraily remembers encounters, notes, promises, plans and who knows whom. Claude understands what you say; Fraily checks and stores it.

## Install

In Claude Code:

```
/plugin install fraily --marketplace NickAlexaender/fraily-mcp-plugins
```

## What the plugin contains

- The Fraily MCP server at `https://mcp.fraily.app/mcp` (remote, streamable HTTP). Sign-in uses OAuth: the sign-in page shows a code that you confirm in the Fraily app under Settings → Connected assistants. You choose read-only or read-and-write access there and can disconnect at any time.
- Two skills: `fraily-erfassen` (how to save what you tell Claude) and `fraily-onboarding` (a guided first setup).

The plugin contains no hooks, scripts or binaries and sends data only to the Fraily server above, and only when Claude calls one of its tools.

## Privacy

What Claude reads from Fraily is processed by Anthropic under its terms; this can include information about your contacts. Privacy policy: https://github.com/NickAlexaender/FRAILY-DATENSCHUTZ/blob/main/PRIVACY%20POLICY.md (section 7, connected AI assistants). Support: https://fraily.app/en/kontakt.

## License

MIT
