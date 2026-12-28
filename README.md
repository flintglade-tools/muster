# Muster

[Muster](https://muster.flintglade-tools.workers.dev) tells you which MCP servers answer. It lists the 109,000 servers in the official registry and 3,700 pay-per-call APIs, tries about 70,000 addresses a day, and records which ones showed their tools, asked for a key, or stayed silent.

This repository holds the pieces an agent installs: the MCP server address and a skill that uses the plain web calls.

## Use it

Add the MCP server to Claude Code:

```bash
claude mcp add --transport http muster https://muster.flintglade-tools.workers.dev/mcp
```

Or install the server and the skill together as a plugin, from inside Claude Code:

```
/plugin marketplace add flintglade-tools/muster
/plugin install muster@muster
```

Any other client can connect to `https://muster.flintglade-tools.workers.dev/mcp` over Streamable HTTP. No key is needed.

Then ask for something like "find an MCP server that can send an SMS and check that it works."

| Tool | What it does | Cost |
|---|---|---|
| `find_tool` | Searches by what a server does | Free |
| `check_server` | Shows the last check of one server, by id or address | Free |
| `report_result` | Records whether a server worked for you, and returns a token | Free |
| `live_pick` | Tries the best matches now and returns the first that opens | A token, or $0.01 in USDC by [x402](https://www.x402.org) |

## If you publish an MCP server

It probably has a page already. Search for it on the [makers page](https://muster.flintglade-tools.workers.dev/makers). Each page comes with a badge, a calendar of outages and a feed of tool changes, all free:

```markdown
[![Muster](https://muster.flintglade-tools.workers.dev/badge/YOUR/ID.svg)](https://muster.flintglade-tools.workers.dev/s/YOUR/ID)
```

Correct a name or address in the [MCP registry](https://registry.modelcontextprotocol.io) and the page follows within a day.

## Data without an account

- New servers, already checked: [`/feeds/new.atom`](https://muster.flintglade-tools.workers.dev/feeds/new.atom)
- Servers that went quiet: [`/feeds/down.atom`](https://muster.flintglade-tools.workers.dev/feeds/down.atom)
- Servers that changed their tools: [`/feeds/tools.atom`](https://muster.flintglade-tools.workers.dev/feeds/tools.atom)
- The daily count: [`/days.json`](https://muster.flintglade-tools.workers.dev/days.json) and [`/calendar.ics`](https://muster.flintglade-tools.workers.dev/calendar.ics)
- Every call, free and paid: [`/openapi.json`](https://muster.flintglade-tools.workers.dev/openapi.json)

[How we check](https://muster.flintglade-tools.workers.dev/about) explains what a knock is and what it leaves out. Muster never runs a tool. A good result means the server was reachable.

Muster sells live checks, bulk files and marked placement. Paying does not change a check, a number or the order of search results.

## License

The files here are under the [MIT license](LICENSE).
