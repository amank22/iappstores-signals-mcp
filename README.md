# iappstores Signals MCP server

Search iOS apps and track App Store signals from any MCP client: rating momentum, chart movers, price drops, apps that went free, new and removed apps, and developer portfolios.

This repository holds the documentation for the hosted server. The server itself runs at iappstores.com; there is nothing to install or run locally.

- Server address: `https://iappstores.com/mcp/signals`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1. The first time you connect, your MCP client opens a sign-in page where you enter your email and a six-digit code. There is no API key to copy.
- Registry name: `com.iappstores/signals`
- Website and plans: https://iappstores.com/developers/api

## Tools

| Tool | What it returns | Credits |
| --- | --- | --- |
| `search_apps` | Apps matching a plain-words description, with each app's App Store ID | Free |
| `app_signals` | An app's computed signals: rating growth, rating trend, price status, update cadence and best chart rank | 1 |
| `rating_history` | An app's daily rating and rating count (up to 365 days) | 3 |
| `price_history` | An app's price changes, worldwide or for one country (up to 730 days) | 3 |
| `rank_history` | An app's daily top-chart positions (up to 400 days) | 3 |
| `movers` | Apps gaining the most ratings over 7 or 30 days | 3 |
| `price_drops` | Apps selling below their 180-day high price | 3 |
| `went_free` | Paid apps that are now free | 3 |
| `new_apps` | The newest apps | 3 |
| `removed_apps` | Apps removed from the App Store in the last 90 days | 3 |
| `developer_signals` | A developer's portfolio size, total ratings and growth | 1 |
| `credit_usage` | Credits used this month and your plan's limits | Free |

Most list tools take an optional country (two-letter App Store code, like `us`), genre (like `Finance`), `limit` (1 to 25) and `offset`. App tools take the App Store ID, the number after `id` in an App Store link; `search_apps` shows it for each app.

## Set it up

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` (or your user MCP settings):

```json
{
  "servers": {
    "iappstores-signals": {
      "type": "http",
      "url": "https://iappstores.com/mcp/signals"
    }
  }
}
```

Start the server from the MCP view and sign in when VS Code asks.

### Claude

iappstores is in Claude's connector directory. You can also add it as a custom connector with the server address above.

### Other MCP clients

Add `https://iappstores.com/mcp/signals` as a remote (Streamable HTTP) server. Any client that supports OAuth for remote servers will start the sign-in the first time.

## Use it

Ask your assistant things like:

- "Which finance apps gained the most ratings this week in the US?"
- "Show price drops on paid productivity apps."
- "How has this app's rating changed over the last six months?" (give the app name; the assistant finds its ID with `search_apps`)
- "Which apps went free today?"
- "How many credits have I used this month?"

## Plans and limits

The free plan includes 1,000 credits a month. Paid plans with more credits are on https://iappstores.com/developers/api. Calls that find no data are not charged.

## About the data

Signals are iappstores' own calculations from public App Store information. iappstores is not affiliated with or endorsed by Apple.

## Support

Email hello@iappstores.com.
