# SupraPrompt.ai for Claude

Elevate rough product-marketing briefs into precision **SupraPrompt AI Briefings** — battle cards,
positioning frameworks, launch messaging, buyer personas, competitive analysis, win/loss guides,
demo scripts, email sequences and more — without leaving your Claude session.

> Requires a **paid SupraPrompt.ai plan**. The free tier is web-app only.

## Install

```
/plugin marketplace add jon933/supraprompt-plugins
/plugin install supraprompt@supraprompt-plugins
```

On first use Claude will open SupraPrompt's OAuth consent screen. Sign in with the account tied to
your paid plan, authorize, and you're connected — no API key or JSON editing required.

## Usage

Just ask for a PMM output in plain language, for example:

> "Build me a battle card for New Relic vs Datadog focused on logs pricing."

Claude calls the `supraprompt_elevate` tool, which returns a structured AI Briefing. Depending on
your plan settings it will either run the briefing for you and return the finished artifact, or hand
you the briefing to run through your preferred LLM.

Use `supraprompt_list_content_types` to see every available content type (premium types are tagged).

## Tools

| Tool | What it does |
|---|---|
| `supraprompt_elevate` | Turns a brief into a structured AI Briefing for the requested content type. |
| `supraprompt_list_content_types` | Lists all content types with descriptions and the premium flag. |

## Fallback: API key (stdio)

If you prefer a key over OAuth, generate one in the SupraPrompt app (Credits/MCP tab) and use the
`supraprompt-mcp` npm bridge with `SUPRAPROMPT_API_KEY`. OAuth via this plugin is the recommended path.

## Support

- Web app: https://supraprompt.ai
- Email: jon@supraprompt.ai
