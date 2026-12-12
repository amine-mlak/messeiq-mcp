# MesseIQ MCP server: exhibitor lists of German trade fairs

[![MesseIQ MCP connector](https://glama.ai/mcp/connectors/de.messeiq.app/messeiq/badges/score.svg)](https://glama.ai/mcp/connectors/de.messeiq.app/messeiq)

MesseIQ collects the exhibitor lists of German trade fairs (Messe is German for trade fair) and
serves them through a remote MCP server. An AI assistant or your own code can ask who exhibits at a
fair, in which hall, from which country, who exhibits there for the first time, and which companies
have been added to a fair's directory since a given date.

```
https://app.messeiq.de/api/mcp
```

This repository holds client configurations, the tool schemas, example prompts and a walkthrough. The
server itself is hosted by MesseIQ; there is nothing to install or run.

- Website: https://www.messeiq.de/en/trade-fair-leads-mcp-api (German: https://www.messeiq.de/messe-leads-mcp)
- Covered fairs as JSON: https://www.messeiq.de/fairs.json
- Summary for AI assistants: https://www.messeiq.de/llms.txt
- Setup guide in the app: https://app.messeiq.de/help/assistants

MesseIQ (messeiq.de) is not related to meshIQ or MOSAIQ.

## What you get

- **Lists that are already imported.** The assistant does not open or scrape fair websites. One call
  returns structured rows: company, country, city, website, hall, booth, product categories,
  description.
- **First-time and returning exhibitors.** Each exhibitor carries `first_time` (`true`, `false`, or
  `null` when it has not been checked yet) and `first_time_source` (`fair_list` = the fair's own
  edition data, `research` = MesseIQ's research into the company's fair history, which is a strong
  hint and not proof). Filter with `first_time_only` or `returning_only`.
- **What changed since a date.** `new_exhibitors` returns the companies that appeared in a fair's
  directory since a date, newest first.
- **Your own lists.** The assistant can read your company lists in MesseIQ, create a list, add
  companies, set status and notes, and remove companies.

Company-level data only. The server returns no contact persons.

Coverage as of 12 December 2026: 29 fairs with an exhibitor list, 25,972 companies. The current
figures are always in [fairs.json](https://www.messeiq.de/fairs.json), including how many exhibitors
of each fair have been checked for first-time status so far.

## Connect

You need a MesseIQ account. The free plan is enough: https://app.messeiq.de/auth. It includes 300
assistant requests per day, at most 60 per minute.

Sign-in is OAuth 2.1 with PKCE. There is no API key. The first time a client connects, a MesseIQ
page opens in the browser; sign in and choose Allow. Clients register themselves (dynamic client
registration), so there is no client ID to configure.

| Client | How | Status |
| --- | --- | --- |
| Claude (claude.ai, desktop app) | Settings → Connectors → Add custom connector → paste the URL | tested |
| ChatGPT | Settings → Apps & Connectors → Advanced settings → developer mode on → Create → URL, authentication OAuth (paid plan) | tested |
| Claude Code | `claude mcp add --transport http messeiq https://app.messeiq.de/api/mcp`, then `/mcp` to sign in | follows the client's documented setup |
| Cursor | [clients/cursor/mcp.json](clients/cursor/mcp.json) as `.cursor/mcp.json` in a project or `~/.cursor/mcp.json` | follows the client's documented setup |
| VS Code | [clients/vscode/mcp.json](clients/vscode/mcp.json) as `.vscode/mcp.json` | follows the client's documented setup |
| Windsurf | [clients/windsurf/mcp_config.json](clients/windsurf/mcp_config.json) as `~/.codeium/windsurf/mcp_config.json` | follows the client's documented setup |
| Clients that only start local servers | [clients/mcp-remote/claude_desktop_config.json](clients/mcp-remote/claude_desktop_config.json), which bridges through `mcp-remote` | follows the bridge's documented setup |

"Tested" means MesseIQ has verified the connection with that client. The other rows use each
client's documented format for remote MCP servers with OAuth. If one of them does not connect,
please open an issue with the client name and version.

## Tools

Full JSON schemas, as the server returns them from `tools/list`, are in [tools.json](tools.json).

Exhibitor data (read-only):

| Tool | Arguments | Returns |
| --- | --- | --- |
| `list_fairs` | `upcoming_only` | Fairs with dates, city, industry and number of exhibitors, and the slug the other tools take |
| `search_exhibitors` | `fair`, `query`, `country`, `hall`, `first_time_only`, `returning_only`, `limit`, `offset` | Exhibitors of one fair. 25 per call, 100 at most; `total_matches` tells you how many there are |
| `new_exhibitors` | `fair`, `since`, `limit` | Exhibitors added to a fair's directory since a date, newest first |
| `get_company` | `company_id` | One company's profile and every fair where it exhibits |
| `get_profile` | | The MesseIQ account the client is connected to |

Your own company lists in MesseIQ:

| Tool | Arguments | Does |
| --- | --- | --- |
| `list_my_lists` | | Your lists with the number of companies per status |
| `get_list` | `list_id`, `status`, `limit`, `offset` | Companies on a list with status (`todo`, `contacted`, `meeting`, `dismissed`) and your notes |
| `create_list` | `name` | Creates an empty list |
| `add_to_list` | `list_id`, `company_ids`, `note` | Adds up to 200 companies |
| `update_list_item` | `list_id`, `company_id`, `status`, `note`, `append_note` | Sets status or note; `append_note` adds a dated line |
| `remove_from_list` | `list_id`, `company_id` | Removes one company from a list |

The server tells the assistant to confirm with you before it removes companies or overwrites notes.

## Examples

- [Example prompts](PROMPTS.md)
- [Walkthrough: first-time exhibitors at BAU 2027](examples/bau-2027-first-time-exhibitors.md)

## Calling it from code

The server is a stateless JSON-RPC 2.0 endpoint over HTTPS POST (`initialize`, `ping`, `tools/list`,
`tools/call`). The official MCP SDKs for TypeScript and Python handle sign-in and token refresh.
OAuth metadata: `https://app.messeiq.de/.well-known/oauth-protected-resource/api/mcp`.

```http
POST https://app.messeiq.de/api/mcp
Authorization: Bearer <OAuth access token>
Content-Type: application/json
Accept: application/json, text/event-stream

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_exhibitors",
    "arguments": { "fair": "bau-2027", "country": "AT", "first_time_only": true, "limit": 50 }
  }
}
```

## Limits and privacy

- 300 requests per day on the free plan, 60 per minute. When the daily allowance is used up, the
  client gets a readable error; it refills at midnight, German time.
- MesseIQ receives the tool inputs (a fair, a keyword, a country, a hall, a company id, a change to
  one of your lists). It does not receive your conversation.
- Company names and descriptions are text published by the exhibitors themselves.
- Disconnect at any time in MesseIQ under Connect AI.

## Registry entry

MesseIQ is listed in the official MCP Registry (registry.modelcontextprotocol.io) as
`de.messeiq.app/messeiq`. [server.json](server.json) is the published entry. The name is tied to
app.messeiq.de, the host that serves the MCP server, and ownership of that host is verified by the
registry.

## License

The files in this repository are under the [MIT License](LICENSE). The license covers these files,
not the MesseIQ service or its data.
