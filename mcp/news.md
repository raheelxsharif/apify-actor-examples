# News sources over MCP

3 Dataspryva Actors have news as their main topic and read 2 websites. The URLs below load them into Apify's hosted MCP server, ready for an assistant to call.

[Back to the README](../README.md)

| Source | Actor | What a record holds | MCP tool |
| --- | --- | --- | --- |
| **Baidu** | [Baidu Web, Image & News Results Extractor](https://apify.com/dataspryva/baidu-web-image-and-news-results-extractor) | Returns query, position, resultType and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/baidu-web-image-and-news-results-extractor/) | `dataspryva/baidu-web-image-and-news-results-extractor` |
| **FlashScore** | [FlashScore, Soccerway & Cricbuzz Live Score Tracker](https://apify.com/dataspryva/flashscore-live-match-score-and-status-tracker) | $0.99 per 1,000 results on the Free plan. [Fields and docs](https://raheelxsharif.github.io/apify-actor-examples/actors/flashscore-live-match-score-and-status-tracker/) | `dataspryva/flashscore-live-match-score-and-status-tracker` |
| **General-purpose tools** | [World Rugby Rankings & Results Scraper](https://apify.com/dataspryva/world-rugby-rankings-and-results-scraper) | Returns recordType, competition, season and 12 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/world-rugby-rankings-and-results-scraper/) | `dataspryva/world-rugby-rankings-and-results-scraper` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=dataspryva/baidu-web-image-and-news-results-extractor,dataspryva/flashscore-live-match-score-and-status-tracker,dataspryva/world-rugby-rankings-and-results-scraper
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

In **Settings > Connectors**, select **Add custom connector**, enter the address and sign in to Apify when Claude asks. The connector serves claude.ai and Claude Desktop alike.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=dataspryva/baidu-web-image-and-news-results-extractor,dataspryva/flashscore-live-match-score-and-status-tracker,dataspryva/world-rugby-rankings-and-results-scraper" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/baidu-web-image-and-news-results-extractor,dataspryva/flashscore-live-match-score-and-status-tracker,dataspryva/world-rugby-rankings-and-results-scraper"
    }
  }
}
```

### n8n

Add the **MCP Client Tool** node to an AI Agent workflow, enter the address as its endpoint, choose the HTTP Streamable transport where the node offers it, and select **Bearer** authentication with your Apify API token.

### Any other MCP client

Where a client cannot complete the OAuth sign-in, an Apify API token sent as a header works too. Keep it out of shared files and repositories.

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/baidu-web-image-and-news-results-extractor,dataspryva/flashscore-live-match-score-and-status-tracker,dataspryva/world-rugby-rankings-and-results-scraper",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Runs an assistant starts are charged to your Apify account at the price published for each Actor.
