# Oxylabs Web API

Live web search, page reading and company lookup for Claude, through the
[Oxylabs Web API](https://developers.oxylabs.io/products/web-api).

The plugin connects Claude to the Oxylabs-hosted MCP server and adds two skills:

| Skill | What it does |
|---|---|
| `oxylabs-web-api` | Which tool to use when, how to read the results, and what each error means |
| `oxylabs-web-research` | A research method: search, pick sources, read them, cite them |

The MCP server gives Claude these tools:

- `search`: web search results for any country
- `scrape`: a full page as clean Markdown, JavaScript-rendered pages included
- `search_companies`: company profiles (industry, size, headquarters, funding)
- `list_scrapers`, `run_scraper`, `check_requests` and `read_result` for site-specific
  results, queued requests and long pages

## API key

The Web API is a paid service. The plugin asks for your Oxylabs Web API key when you
enable it and keeps it in its settings; Claude never asks for it in the chat. Get a key
from a Web API instance in the [Oxylabs dashboard](https://dashboard.oxylabs.io); keys
from other Oxylabs products don't work.

## Where your data goes

Your key, search queries and the addresses of pages you ask to read go only to Oxylabs:
the hosted MCP server at https://mcp.oxylabs.io, which calls the Web API at
https://webapi.oxylabs.io. Nothing is sent anywhere else. See the
[Oxylabs privacy policy](https://oxylabs.io/legal/privacy).

## Links

- [Web API documentation](https://developers.oxylabs.io/products/web-api)
- [MCP server source](https://github.com/oxylabs/web-api-mcp)
- [Support](https://support.oxylabs.io)

## License

MIT
