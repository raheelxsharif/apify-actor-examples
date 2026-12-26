# Education sources over MCP

1 Dataspryva Actors have education as their main topic and read 1 website. The URLs below load them into Apify's hosted MCP server, ready for an assistant to call.

[Back to the README](../README.md)

| Source | Actor | What a record holds | MCP tool |
| --- | --- | --- | --- |
| **Preply** | [Preply, italki & Wyzant Tutor Directory and Rates](https://apify.com/dataspryva/preply-tutor-directory-and-rate-comparison) | Returns source, name, country and 10 more fields. $0.99 per 1,000 results on the Free plan. [docs](https://raheelxsharif.github.io/apify-actor-examples/actors/preply-tutor-directory-and-rate-comparison/) | `dataspryva/preply-tutor-directory-and-rate-comparison` |

## Ready-made server URLs

Every Actor on this page:

```text
https://mcp.apify.com?tools=dataspryva/preply-tutor-directory-and-rate-comparison
```

For a single Actor, put its tool name from the table after `https://mcp.apify.com?tools=`; for several, separate the names with commas.

## Add the URL to your client

### Claude (claude.ai and Claude Desktop)

In **Settings > Connectors**, select **Add custom connector**, enter the address and sign in to Apify when Claude asks. The connector serves claude.ai and Claude Desktop alike.

### Claude Code

```bash
claude mcp add apify "https://mcp.apify.com?tools=dataspryva/preply-tutor-directory-and-rate-comparison" -t http
```

Claude Code opens the Apify sign-in page the first time it uses the server.

### Cursor

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project) and sign in with Apify when Cursor asks:

```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com?tools=dataspryva/preply-tutor-directory-and-rate-comparison"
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
      "url": "https://mcp.apify.com?tools=dataspryva/preply-tutor-directory-and-rate-comparison",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Runs an assistant starts are charged to your Apify account at the price published for each Actor.
