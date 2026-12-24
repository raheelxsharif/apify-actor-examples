# AI sources over MCP

4 Dataspryva Actors have AI as their main topic and read 3 websites. The URLs below load them into Apify's hosted MCP server, ready for an assistant to call.

[Back to the README](../README.md)

| Source | Actor | What a record holds | MCP tool |
| --- | --- | --- | --- |
| **Crypto** | [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](https://apify.com/dataspryva/decrypt-crypto-news-finder-by-category-and-keyword) | Returns title, authors, category and 6 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/decrypt-crypto-news-finder-by-category-and-keyword/) | `dataspryva/decrypt-crypto-news-finder-by-category-and-keyword` |
| **Google Scholar** | [Google Scholar Paper & Citation Search Scraper](https://apify.com/dataspryva/google-scholar-paper-and-citation-search-scraper) | Returns Record, Title, Author and 10 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/google-scholar-paper-and-citation-search-scraper/) | `dataspryva/google-scholar-paper-and-citation-search-scraper` |
| **Skool** | [Skool Community Directory, Pricing & Member Finder](https://apify.com/dataspryva/skool-community-directory-pricing-and-member) | Returns name, slug, memberCount and 7 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/skool-community-directory-pricing-and-member/) | `dataspryva/skool-community-directory-pricing-and-member` |
| **General-purpose tools** | [Company Intelligence Finder: Enrichment, ICP & Lookalikes](https://apify.com/dataspryva/company-intelligence-finder) | Returns brandName, domain, industry and 7 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/company-intelligence-finder/) | `dataspryva/company-intelligence-finder` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=dataspryva/decrypt-crypto-news-finder-by-category-and-keyword,dataspryva/google-scholar-paper-and-citation-search-scraper,dataspryva/skool-community-directory-pricing-and-member,dataspryva/company-intelligence-finder
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

In **Settings > Connectors**, select **Add custom connector**, enter the address and sign in to Apify when Claude asks. The connector serves claude.ai and Claude Desktop alike.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=dataspryva/decrypt-crypto-news-finder-by-category-and-keyword,dataspryva/google-scholar-paper-and-citation-search-scraper,dataspryva/skool-community-directory-pricing-and-member,dataspryva/company-intelligence-finder" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/decrypt-crypto-news-finder-by-category-and-keyword,dataspryva/google-scholar-paper-and-citation-search-scraper,dataspryva/skool-community-directory-pricing-and-member,dataspryva/company-intelligence-finder"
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
      "url": "https://mcp.apify.com?tools=dataspryva/decrypt-crypto-news-finder-by-category-and-keyword,dataspryva/google-scholar-paper-and-citation-search-scraper,dataspryva/skool-community-directory-pricing-and-member,dataspryva/company-intelligence-finder",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Runs an assistant starts are charged to your Apify account at the price published for each Actor.
