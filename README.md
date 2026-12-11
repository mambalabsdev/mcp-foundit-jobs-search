# Foundit Jobs Search MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-foundit-jobs-search/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-foundit-jobs-search) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-foundit-jobs-search%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-foundit-jobs-search&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-foundit-jobs-search)](https://www.npmjs.com/package/@mambalabsdev/mcp-foundit-jobs-search) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-foundit-jobs-search)](https://www.npmjs.com/package/@mambalabsdev/mcp-foundit-jobs-search) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-foundit-jobs-search)](https://github.com/mambalabsdev/mcp-foundit-jobs-search/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-foundit-jobs-search) <a href="https://serverdex.io/server/com-mambabuilt-mcp-foundit-jobs-search?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Foundit Jobs Search: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs Foundit Jobs Search actor on Apify. Foundit jobs in India, Singapore, and Malaysia by keyword and city.

![Foundit Jobs Search output sample](docs/screenshots/foundit-jobs-search.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give search terms and optional cities. The actor reads Foundit's public job search and returns one row per job: title, company, location, salary range, experience, skills, industries, functions, posting date, applicants, and links. Each term and city pair is one search. Pick the India, Singapore, or Malaysia site and filter by days since posting.

New on 2026-12-11: every row also carries `posted_days_ago` and `applicants_per_day`.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-foundit-jobs-search": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-foundit-jobs-search"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_foundit_jobs` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find sales manager jobs in Bangalore posted in the last 7 days on Foundit."
- "Which companies are hiring python developers in Singapore on Foundit?"
- "List data analyst jobs in Mumbai with salary ranges."

## Tool

`search_foundit_jobs`. One tool. Example arguments:

```json
{
  "search_terms": [
    "sales manager"
  ],
  "locations": [
    "Bangalore"
  ],
  "max_jobs_per_search": 25
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `search_terms` | array | no | Job titles, skills, or keywords to search, for example sales manager or python developer. Each term is one search. One term per line. In Clay, put the column inside a one item list. |
| `locations` | array | no | Optional. Cities or regions, for example Bangalore, Mumbai, or Delhi. Each search term runs once per location. Leave empty to search the whole site. |
| `site` | string | no | Which Foundit site to search: india (foundit.in, default), singapore (foundit.sg), or malaysia (foundit.my). |
| `posted_within_days` | number | no | Optional. Only jobs posted within this many days: 1, 2, 3, 7, 15, 30, or 45. Leave empty for any date. |
| `max_jobs_per_search` | number | no | At most this many jobs per search (each term and location pair), up to 5,000. Default 100. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `job-row`, one job | $0.003 | $0.00285 | $0.0027 | $0.00255 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Searches with no job, repeats across searches in a run, refusals, rate limits, API errors, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/foundit-jobs-search](https://apify.com/mambalabs/foundit-jobs-search)

## License

MIT. See [LICENSE](LICENSE).
