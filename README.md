# Dayverie MCP server

[Dayverie](https://dayverie.com) writes you a short daily brief about the topics you choose. You describe in plain
words what to watch; every morning an agent reads the new items from your sources and sends the brief by email or
Telegram.

This is the public companion for Dayverie's hosted MCP server. It lets Claude (or any MCP client) read your briefs.

## Connect

The server is hosted at `https://mcp.dayverie.com`. You sign in with your Dayverie account in the browser; no key to
paste.

Claude Code:

```bash
claude mcp add --transport http dayverie https://mcp.dayverie.com
```

Then run `/mcp`, choose `dayverie` and Authenticate.

Claude Desktop and claude.ai: add a custom connector with the URL `https://mcp.dayverie.com`.

## Tools

All three tools only read. Briefs are created and changed at [app.dayverie.com](https://app.dayverie.com).

| Tool | What it does |
| --- | --- |
| `whats_new` | Today's briefs, ready to read out: each brief's newest issue with every point, why it matters and its source link. Optional `brief` limits it to one. |
| `list_briefs` | Your briefs: what each one watches, when it arrives, where it is delivered and when it last had something to say. |
| `get_brief` | Earlier issues of one brief, newest first, with every point and source link (up to 14 days back). |

Ask things like "what's new today?", "what did my AI brief say on Tuesday?" or "catch me up on this week".

## Pricing

Try one brief free for 3 days. A card is required, but the trial does not automatically charge or subscribe you.
Basic is $9 a month or $90 a year for up to 3 briefs. Pro is $19 a month or $190 a year for up to 5 briefs.
See [Dayverie pricing](https://dayverie.com/pricing/).

## Support

admin@dayverie.com
