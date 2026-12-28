# Muster

Find an MCP server or a pay-per-call API that answers today, by what it does. 109,000 servers from the official registry, and the paid APIs their makers run, on [the site](https://muster.flintglade-tools.workers.dev) or from your agent.

## Install

Claude Code:

```bash
claude mcp add --transport http muster https://muster.flintglade-tools.workers.dev/mcp
```

As a plugin with a skill, from inside Claude Code:

```
/plugin marketplace add flintglade-tools/muster
/plugin install muster@muster
```

Other clients: `https://muster.flintglade-tools.workers.dev/mcp`, Streamable HTTP, no key.

Then ask for something like "find an MCP server that can send an SMS and check that it works."

| Tool | What it does | Cost |
|---|---|---|
| `find_tool` | Searches by what a server does | Free |
| `check_server` | Shows the last check of one server, by id or address | Free |
| `report_result` | Records whether a server worked for you, and returns a token | Free |
| `live_pick` | Checks the best matches now and returns the first that opens | A token, or $0.01 in USDC by [x402](https://www.x402.org) |

## Badge

```markdown
[![Muster](https://muster.flintglade-tools.workers.dev/badge/YOUR/ID.svg)](https://muster.flintglade-tools.workers.dev/s/YOUR/ID)
```

[Find your server's id](https://muster.flintglade-tools.workers.dev/makers).

## Feeds and data

- [New servers](https://muster.flintglade-tools.workers.dev/feeds/new.atom)
- [Outages](https://muster.flintglade-tools.workers.dev/feeds/down.atom)
- [Changed tools, with the wording before and after](https://muster.flintglade-tools.workers.dev/feeds/tools.atom)
- [Daily count](https://muster.flintglade-tools.workers.dev/days.json) and [calendar](https://muster.flintglade-tools.workers.dev/calendar.ics)
- [OpenAPI](https://muster.flintglade-tools.workers.dev/openapi.json) for every call, free and paid

## License

[MIT](LICENSE)
