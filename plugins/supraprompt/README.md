# SupraPrompt.ai for Claude

Elevate rough product-marketing briefs into precision **SupraPrompt AI Briefings** — battle cards,
positioning frameworks, launch messaging, buyer personas, competitive analysis, win/loss guides,
demo scripts, email sequences and more — without leaving your Claude session.

> Requires a **paid SupraPrompt.ai plan**. The free tier is web-app only.

## Setup

The plugin authenticates with a SupraPrompt API key, so it works identically in Claude Desktop,
Claude Code, and Claude Cowork — no browser redirect, no re-authentication.

**1. Create an API key.** Sign in at [supraprompt.ai/mcp](https://supraprompt.ai/mcp) with the
account on your paid plan, click **Create key**, and copy it (it starts with `sp_live_` and is shown
only once).

**2. Set it as an environment variable** named `SUPRAPROMPT_API_KEY`:

```bash
# add to your shell profile (~/.zshrc, ~/.bashrc) so it persists
export SUPRAPROMPT_API_KEY="sp_live_xxxxxxxxxxxxxxxx"
```

In Claude Cowork, set `SUPRAPROMPT_API_KEY` where the app lets you provide connector/plugin
environment values.

**3. Install the plugin** and restart your client:

```
/plugin marketplace add jon933/supraprompt-plugins
/plugin install supraprompt@supraprompt-plugins
```

The plugin sends your key as `Authorization: Bearer ${SUPRAPROMPT_API_KEY}` to
`https://supraprompt.ai/api/mcp`. Rotate or revoke keys anytime at
[supraprompt.ai/mcp](https://supraprompt.ai/mcp).

## Usage

Just ask for a PMM output in plain language, for example:

> "Build me a battle card for New Relic vs Datadog focused on logs pricing."

Claude calls the `supraprompt_elevate` tool, which returns a structured AI Briefing. Depending on
your plan settings it will either run the briefing for you and return the finished artifact, or hand
you the briefing to run through your preferred LLM.

Use `supraprompt_list_content_types` to see every available content type.

## Tools

| Tool | What it does |
|---|---|
| `supraprompt_elevate` | Turns a brief into a structured AI Briefing for the requested content type. |
| `supraprompt_list_content_types` | Lists all available content types with descriptions. |

## Troubleshooting

- **Tool missing after install** — restart your client, and confirm `SUPRAPROMPT_API_KEY` is set in
  the environment your client launches from.
- **`Invalid API key`** — check for copy/paste errors, or confirm the key is still active at
  [supraprompt.ai/mcp](https://supraprompt.ai/mcp).
- **`MCP access requires a paid SupraPrompt plan`** — the key's account is on the free tier.

## Support

- Web app: https://supraprompt.ai
- Email: jon@supraprompt.ai
