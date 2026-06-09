# SupraPrompt.ai plugins

Official Claude plugin marketplace for [SupraPrompt.ai](https://supraprompt.ai) — connect the
SupraPrompt MCP to Claude and turn rough briefs into precision PMM AI Briefings.

## Install

1. Create an API key at [supraprompt.ai/mcp](https://supraprompt.ai/mcp) and set it as
   `SUPRAPROMPT_API_KEY` in your environment.
2. Add the marketplace and install:

   ```
   /plugin marketplace add jon933/supraprompt-plugins
   /plugin install supraprompt@supraprompt-plugins
   ```

Authentication uses your API key (`Authorization: Bearer ${SUPRAPROMPT_API_KEY}`), so it works the
same in Claude Desktop, Claude Code, and Claude Cowork — no browser redirect or re-auth. See
[`plugins/supraprompt/README.md`](plugins/supraprompt/README.md) for full setup and usage.

> Requires a paid SupraPrompt.ai plan. The free tier is web-app only.

## Updates

This marketplace is git-hosted. To pull new plugin versions:

```
/plugin marketplace update
```

## Contents

| Plugin | Description |
|---|---|
| `supraprompt` | Elevate briefs into SupraPrompt AI Briefings (battle cards, positioning, launch messaging, personas, competitive intel, and more). |

## License

MIT © SupraPrompt.ai
