# Real Estate sources over MCP

7 Dataspryva Actors have real estate as their main topic and read 6 websites. The URLs below load them into Apify's hosted MCP server, ready for an assistant to call.

[Back to the README](../README.md)

| Source | Actor | What a record holds | MCP tool |
| --- | --- | --- | --- |
| **HousingAnywhere** | [HousingAnywhere, Spotahome & Nestpick Rental Finder](https://apify.com/dataspryva/housinganywhere-rental-listing-and-price-scraper) | Returns source, title, city and 20 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/housinganywhere-rental-listing-and-price-scraper/) | `dataspryva/housinganywhere-rental-listing-and-price-scraper` |
| **Irish** | [Irish Property Search: Daft.ie, MyHome.ie & Sold Price Register](https://apify.com/dataspryva/daft-ie-irish-property-search-by-county-and-price) | Returns Source, Type, Title and 11 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/daft-ie-irish-property-search-by-county-and-price/) | `dataspryva/daft-ie-irish-property-search-by-county-and-price` |
| **MagicBricks** | [MagicBricks, SquareYards & PropTiger India Property Finder](https://apify.com/dataspryva/indian-property-listings-finder-by-city-and-bhk) | Returns source, title, price and 9 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/indian-property-listings-finder-by-city-and-bhk/) | `dataspryva/indian-property-listings-finder-by-city-and-bhk` |
| **Numbeo** | [Numbeo Global Living-Cost Index and Price Explorer](https://apify.com/dataspryva/numbeo-global-living-cost-index-and-price-explorer) | Returns recordType, cityName, city and 10 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/numbeo-global-living-cost-index-and-price-explorer/) | `dataspryva/numbeo-global-living-cost-index-and-price-explorer` |
| **SE** | [SE Asia Property Listings: PropertyGuru, Homedy, Mudah & HDB](https://apify.com/dataspryva/southeast-asia-property-listings-by-country) | Returns source, recordType, listingId and 18 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/southeast-asia-property-listings-by-country/) | `dataspryva/southeast-asia-property-listings-by-country` |
| **SeLoger** | [SeLoger, PAP.fr & More French Property Listings with DPE](https://apify.com/dataspryva/seloger-listings-with-dpe-energy-class) | Returns source, id, title and 8 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/seloger-listings-with-dpe-energy-class/) | `dataspryva/seloger-listings-with-dpe-energy-class` |
| **General-purpose tools** | [US Walkability, Transit & Bike Score Extractor](https://apify.com/dataspryva/us-walkability-transit-and-bike-score-extractor) | Returns address, locationType, city and 10 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/us-walkability-transit-and-bike-score-extractor/) | `dataspryva/us-walkability-transit-and-bike-score-extractor` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=dataspryva/housinganywhere-rental-listing-and-price-scraper,dataspryva/daft-ie-irish-property-search-by-county-and-price,dataspryva/indian-property-listings-finder-by-city-and-bhk,dataspryva/numbeo-global-living-cost-index-and-price-explorer,dataspryva/southeast-asia-property-listings-by-country,dataspryva/seloger-listings-with-dpe-energy-class,dataspryva/us-walkability-transit-and-bike-score-extractor
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

In **Settings > Connectors**, select **Add custom connector**, enter the address and sign in to Apify when Claude asks. The connector serves claude.ai and Claude Desktop alike.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=dataspryva/housinganywhere-rental-listing-and-price-scraper,dataspryva/daft-ie-irish-property-search-by-county-and-price,dataspryva/indian-property-listings-finder-by-city-and-bhk,dataspryva/numbeo-global-living-cost-index-and-price-explorer,dataspryva/southeast-asia-property-listings-by-country,dataspryva/seloger-listings-with-dpe-energy-class,dataspryva/us-walkability-transit-and-bike-score-extractor" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/housinganywhere-rental-listing-and-price-scraper,dataspryva/daft-ie-irish-property-search-by-county-and-price,dataspryva/indian-property-listings-finder-by-city-and-bhk,dataspryva/numbeo-global-living-cost-index-and-price-explorer,dataspryva/southeast-asia-property-listings-by-country,dataspryva/seloger-listings-with-dpe-energy-class,dataspryva/us-walkability-transit-and-bike-score-extractor"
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
      "url": "https://mcp.apify.com?tools=dataspryva/housinganywhere-rental-listing-and-price-scraper,dataspryva/daft-ie-irish-property-search-by-county-and-price,dataspryva/indian-property-listings-finder-by-city-and-bhk,dataspryva/numbeo-global-living-cost-index-and-price-explorer,dataspryva/southeast-asia-property-listings-by-country,dataspryva/seloger-listings-with-dpe-energy-class,dataspryva/us-walkability-transit-and-bike-score-extractor",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Runs an assistant starts are charged to your Apify account at the price published for each Actor.
