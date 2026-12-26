# Other sources over MCP

4 Dataspryva Actors have uncategorised tools as their main topic and read 4 websites. The URLs below load them into Apify's hosted MCP server, ready for an assistant to call.

[Back to the README](../README.md)

| Source | Actor | What a record holds | MCP tool |
| --- | --- | --- | --- |
| **DeviantArt** | [DeviantArt Artwork Search, Gallery & Trending Feed](https://apify.com/dataspryva/deviantart-artwork-search-gallery-and-trending) | Returns deviationId, title, artistUsername and 5 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/deviantart-artwork-search-gallery-and-trending/) | `dataspryva/deviantart-artwork-search-gallery-and-trending` |
| **Songkick** | [Songkick, MusicBrainz, Ticketmaster & Eventbrite Concerts](https://apify.com/dataspryva/songkick-concert-finder-and-artist-gigography) | Returns recordType, eventName, artistName and 12 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/songkick-concert-finder-and-artist-gigography/) | `dataspryva/songkick-concert-finder-and-artist-gigography` |
| **Vehicle** | [Vehicle Recalls, Complaints & Crash Ratings: NHTSA & More](https://apify.com/dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper) | Returns source, recordType, make and 19 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/nhtsa-recalls-complaints-and-crash-ratings-scraper/) | `dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper` |
| **Zillow** | [Zillow County Home Value Trends — ZHVI 6 & 12-Month Change](https://apify.com/dataspryva/zillow-research-county-home-value-trend-scraper) | Returns countyName, stateCode, stateName and 13 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/zillow-research-county-home-value-trend-scraper/) | `dataspryva/zillow-research-county-home-value-trend-scraper` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=dataspryva/deviantart-artwork-search-gallery-and-trending,dataspryva/songkick-concert-finder-and-artist-gigography,dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper,dataspryva/zillow-research-county-home-value-trend-scraper
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

In **Settings > Connectors**, select **Add custom connector**, enter the address and sign in to Apify when Claude asks. The connector serves claude.ai and Claude Desktop alike.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=dataspryva/deviantart-artwork-search-gallery-and-trending,dataspryva/songkick-concert-finder-and-artist-gigography,dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper,dataspryva/zillow-research-county-home-value-trend-scraper" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/deviantart-artwork-search-gallery-and-trending,dataspryva/songkick-concert-finder-and-artist-gigography,dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper,dataspryva/zillow-research-county-home-value-trend-scraper"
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
      "url": "https://mcp.apify.com?tools=dataspryva/deviantart-artwork-search-gallery-and-trending,dataspryva/songkick-concert-finder-and-artist-gigography,dataspryva/nhtsa-recalls-complaints-and-crash-ratings-scraper,dataspryva/zillow-research-county-home-value-trend-scraper",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Runs an assistant starts are charged to your Apify account at the price published for each Actor.
