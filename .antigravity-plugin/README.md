# Oxylabs Web API for Antigravity

Live web search, page reading and company lookup for the Antigravity agent, through the
[Oxylabs Web API](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).
The plugin adds:

- **MCP tools** from the Oxylabs-hosted server at `https://mcp.oxylabs.io/web-api-mcp`:
  `search` (country-accurate search results), `scrape` (a page as Markdown or HTML),
  `search_companies` (company facts: industry, size, headquarters, funding), and tools for
  dedicated scrapers and long pages.
- **Skills** that teach the agent when to use each tool, how to read pages narrowly and
  how to cite sources: `oxylabs-web-api`, `oxylabs-web-research` and `migrate-to-oxylabs`.

## Get an API key

1. Log in to the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).
2. Create a **Web API** instance. Keys from other Oxylabs products don't work here.
3. Generate an API key on that instance.

## Turn the plugin on and set the key

The plugin stays off until it has your key.

- **Antigravity app:** open **Customizations → Installed**, turn on **Oxylabs Web API**.
- **Antigravity CLI:** run `agy`, open `/plugin`, select **oxylabs-web-api** under
  **Installed** and press Space.

Antigravity then asks for your **Oxylabs Web API key** (`OXYLABS_WEB_API_KEY`). Enter it
there. Never paste the key into the chat: the agent doesn't need it, and the chat is kept
in transcripts and logs.

To install from GitHub instead of the Marketplace:

```bash
agy plugin install https://github.com/oxylabs/web-api-skills
```

## Try it

- "Search the web for the latest news on the EU AI Act and cite your sources"
- "Read https://oxylabs.io/products/web-api and summarize it"
- "Find companies that compete with Figma and compare their size and funding"

## Troubleshooting

- **The Oxylabs tools don't show up:** the plugin is off or has no key. Turn it on as
  above and enter the key when asked.
- **`401 Unauthorized`:** the key was rejected. It is almost always a key from a different
  Oxylabs product, or a typo. To enter a new key, reinstall the plugin and turn it on
  again: `agy plugin uninstall oxylabs-web-api`, then install it again.
- **`429` with `QUOTA_EXCEEDED`:** the plan's quota is spent; retrying won't help. Check
  usage in the dashboard.
- **`agy -p` (non-interactive) doesn't call the tools:** MCP calls need permission there.
  Allow them for the run, for example
  `agy -p "…" --settings '{"permissions":{"allow":["mcp(*)"]}}'`.
- **A `.mcp.json` or `mcp.json` warning from `agy plugin validate --strict`:** those files
  configure the same server for Claude Code and Cursor; Antigravity reads `mcp_config.json`.

## Where your data goes

Your key, search queries and the URLs you ask to read go only to Oxylabs:
`https://mcp.oxylabs.io` (the hosted MCP server) and `https://webapi.oxylabs.io` (the Web
API). See the [Oxylabs privacy policy](https://oxylabs.io/legal/privacy?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).

## Support

[support@oxylabs.io](mailto:support@oxylabs.io), or live chat in the
[Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).
Source: [github.com/oxylabs/web-api-skills](https://github.com/oxylabs/web-api-skills).
