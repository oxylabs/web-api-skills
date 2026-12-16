# Oxylabs Web API — Claude Code Plugin and Agent Skills

[![Web API](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/154-web-api-skills.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>


Welcome to the official repository overview for Oxylabs' Web API Skills. This guide is a developer-focused, technical reference covering what Web API Skills do. Skills that teach a coding agent to use the Oxylabs Web API for live web search and web fetch.

This repo works two ways: as a **plugin** for Claude Code, Cursor, Codex or Antigravity (the skills plus the Oxylabs-hosted MCP server, set up in one install) or as plain **agent skills** for any skills-aware agent. See [Install](#install).


| Skill | Use it for |
|---|---|
| `oxylabs-web-api` | Mechanics — the MCP tools, endpoint parameters (search, company search, scrape), latency, errors, retries, and a CLI helper |
| `oxylabs-web-research` | The research method — search, pick sources, read, cite |
| `migrate-to-oxylabs` | Porting off Tavily, Exa, Firecrawl, Brave or Linkup |

- [What are the Web API skills?](#what-are-the-web-api-skills)
- [Install](#install)
- [API key](#api-key)
- [Where your data goes](#where-your-data-goes)
- [MCP server](#mcp-server-optional-recommended)
- [The helper script standalone](#the-helper-script-standalone)
- [Troubleshooting](#troubleshooting)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn More](#learn-more)
- [Contact Us](#contact-us)

## What are the Web API skills?

An agent skill is a directory of instructions a coding agent loads before it writes code. These three
teach an agent to use the [Oxylabs Web API](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877) for live web search and page reading: which
endpoint answers which question, what the parameters mean, how to handle latency, errors and retries,
and how to cite what it read.

The repository works two ways. As a **plugin** — for Claude Code, Cursor, Codex or Antigravity — it
installs the skills together with the Oxylabs-hosted MCP server in one step, so the agent gets both
the method and the tools. As plain **agent skills**, it drops three directories into any skills-aware
agent, with no server involved.

Skills carry no credentials. Your Web API key is supplied separately, as described under
[API key](#api-key), and goes only to Oxylabs — see [Where your data goes](#where-your-data-goes).

## Install

Works with any skills-aware agent (Claude Code, Cursor, Codex, …):

```bash
npx skills add oxylabs/web-api-skills
```

Claude Code can instead take the repo as a plugin — the skills plus the Oxylabs-hosted
MCP server, with nothing else to install:

```
/plugin marketplace add oxylabs/web-api-skills
/plugin install oxylabs-web-api@oxylabs-web-api
```

Claude Code asks for your Web API key when the plugin is enabled and keeps it in the
system keychain. To change it later, run `/plugin configure oxylabs-web-api@oxylabs-web-api`.

Cursor takes the same repo as a plugin too (`.cursor-plugin/`): the skills plus the same hosted
MCP server. Install **Oxylabs Web API** from the Cursor Marketplace, then set your key as
`OXYLABS_WEB_API_KEY` under **Plugins → Configure**.

Antigravity takes the same repo as a plugin too (`.antigravity-plugin/`, `mcp_config.json`):
the skills plus the same hosted MCP server. Install it with the Antigravity CLI:

```bash
agy plugin install https://github.com/oxylabs/web-api-skills
```

The plugin stays off until it has your key. In the CLI, run `agy`, open `/plugin`, select
**oxylabs-web-api** under **Installed** and press Space to turn it on; in the Antigravity
app, turn it on under **Customizations → Installed**. Either way, Antigravity then asks for
your **Oxylabs Web API key**.

Codex takes the same repo as a plugin as well (`.codex-plugin/`): the skills plus the same
hosted MCP server, shared by the Codex CLI, IDE extension and desktop app:

```bash
codex plugin marketplace add oxylabs/web-api-skills
codex plugin add oxylabs-web-api@oxylabs-web-api
```

Codex reads the key from `OXYLABS_WEB_API_KEY` when it starts; without it, the Oxylabs
tools are missing and no error is shown. On macOS, the desktop app opened from the Dock
doesn't see your shell profile. See the
[web-api-mcp README](https://github.com/oxylabs/web-api-mcp#connect-to-the-remote-mcp-server)
for how to make the key visible to it.

Skills are plain directories, so `git clone` + `./install.sh` (or `--project` for a
repo-local install, or a bare `cp -R skills/* ~/.claude/skills/`) also works.

## API key

1. Log in to the [Oxylabs dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).
2. Create a **Web API** instance — keys from other Oxylabs products don't work here.
3. Generate an API key on that instance.
4. Set it in your tool's plugin settings, never in the chat:
   - **Claude Code:** the key prompt when the plugin is enabled, or
     `/plugin configure oxylabs-web-api@oxylabs-web-api`.
   - **Antigravity:** the **Oxylabs Web API key** prompt Antigravity shows when you turn
     the plugin on (see [Install](#install)).
   - **Cursor:** **Plugins → Configure**.
   - **Codex, and skills installed any other way:** `export OXYLABS_WEB_API_KEY=<key>` in
     your shell before starting the agent.

   The agent never asks for the key in the chat, so it doesn't end up in transcripts or logs.

Start a new session and run `/skills` — all three skills should be listed.

## Where your data goes

The plugin and skills send your Web API key, search queries and the URLs you ask to read
only to Oxylabs:

- `https://mcp.oxylabs.io` — the hosted MCP server the plugin connects to
- `https://webapi.oxylabs.io` — the Web API itself, called by the MCP server and, when the
  server isn't available, by the skills' helper script (`skills/oxylabs-web-api/scripts/web_api.py`)

Nothing is sent anywhere else. See the [Oxylabs privacy policy](https://oxylabs.io/legal/privacy?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).

## MCP server (optional, recommended)

The plugin's `.mcp.json` connects to the Oxylabs-hosted
[MCP server](https://github.com/oxylabs/web-api-mcp) at `https://mcp.oxylabs.io/web-api-mcp`,
sending the key from the plugin's settings as `Authorization: Bearer <key>`. Other agents
can connect to the same URL with that header — see the
[web-api-mcp README](https://github.com/oxylabs/web-api-mcp#connect-to-the-remote-mcp-server)
for Codex, Cursor and others, or to run the server yourself.

The server also bundles the `oxylabs-web-api` skill itself (as the
`oxylabs://skill/web-api` resource), so with the server alone you get tools and method;
install this repo's skills when you also want `migrate-to-oxylabs`, or no server at all.

## The helper script standalone

`skills/oxylabs-web-api/scripts/web_api.py` is stdlib-only Python, usable outside an
agent too:

```bash
export OXYLABS_WEB_API_KEY=your_api_key_here
python skills/oxylabs-web-api/scripts/web_api.py search "eu ai act deadlines" --max-results 5
python skills/oxylabs-web-api/scripts/web_api.py search "figma pricing" --scrape-top 2
python skills/oxylabs-web-api/scripts/web_api.py companies "electric vehicle battery makers in Germany"
python skills/oxylabs-web-api/scripts/web_api.py scrape "https://example.com/article"
```

## Changing the skills

`oxylabs-web-api` is edited in [web-api-mcp](https://github.com/oxylabs/web-api-mcp), in
`src/oxylabs_web_api_mcp/skills/oxylabs-web-api/`, next to the tools and API fields it
describes. When that changes on web-api-mcp `main`, a PR copies it here and merges itself
once the checks pass, so don't edit `skills/oxylabs-web-api/` here: a PR that does fails
the `Skill source` check. `migrate-to-oxylabs` and `oxylabs-web-research` are edited here.

## Troubleshooting

- **401 with a valid-looking key** — it is almost always a key from a different Oxylabs
  product. Web API needs its own instance and key.
- **429 with `title: "QUOTA_EXCEEDED"`** — the plan's quota is spent; retrying won't help.
- **Plugin MCP tools missing** — the key isn't set. Run
  `/plugin configure oxylabs-web-api@oxylabs-web-api`, then restart Claude Code.
- **`Authentication failed (401)` from the plugin's tools** — same as above: wrong product's
  key, or a typo. Re-enter it with `/plugin configure`.
- **Cursor: the plugin's tools aren't used** — if you added the server earlier with the "Add to
  Cursor" button, Cursor merges the two into one **Oxylabs Web API** server under **MCPs**.
  Open it and switch the source to **Plugin** (the old **User** one reads the key from an
  environment variable that Cursor doesn't see when started from the Dock).

## Practical use cases

| Use case | How the skills help |
| --- | --- |
| Giving a coding agent live web access | The agent searches, picks sources, reads them in full and cites them, instead of answering from memory |
| Grounding an answer in current pages | `oxylabs-web-research` supplies the method: search, select, read, cite |
| Writing correct Web API calls | `oxylabs-web-api` covers the endpoints, parameters, latency, errors and retries |
| Porting off another search API | `migrate-to-oxylabs` ports a codebase off Tavily, Exa, Firecrawl, Brave or Linkup |
| Working without a running server | The skills' helper script calls the Web API directly, so no MCP process is required |
| Scripting outside an agent | `web_api.py` is stdlib-only Python and runs on its own from the command line |

## Why choose Oxylabs?

- **Search and read in one place:** ranked results and full page content from the same API, so an agent can cite what it actually read.
- **Clean Markdown by default:** pages come back ready for a context window instead of raw HTML.
- **Improves web access reliability:** JavaScript rendering and browser parameter configuration included, with proxy rotation handled by the service, not your code.
- **Nothing to maintain:** the hosted MCP server is run and updated by Oxylabs; self-host only if you want to.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Do I need the MCP server as well?

No. The skills work on their own — their helper script calls the Web API directly. The server adds
typed tools the agent can call, which is why the plugin installs both. It also bundles the
`oxylabs-web-api` skill as a resource, so connecting the server alone still gives an agent the method.

### Why does my key return 401?

Almost always because it belongs to a different Oxylabs product. Web API needs its own instance and
its own key — see [API key](#api-key).

### What does a 429 with `QUOTA_EXCEEDED` mean?

The plan's quota is spent. Retrying will not help; top up or move to a larger plan.

### Which agents can run these skills?

Any skills-aware agent — Claude Code, Cursor, Codex and others. `npx skills add` works everywhere;
Claude Code, Cursor and Antigravity can take the repository as a plugin instead.

### Where does my data go?

Only to Oxylabs: `mcp.oxylabs.io` for the hosted server and `webapi.oxylabs.io` for the API itself.
Nothing is sent anywhere else. [Where your data goes](#where-your-data-goes) has the detail.

## Learn More

For detailed configuration, advanced usage, and code examples in multiple languages, check the official documentation:

- [Get started with Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877)
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877)

## License

MIT

## Contact Us

If you have questions or need support, reach out to us at [support@oxylabs.io](mailto:support@oxylabs.io), or through live chat in the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-api-skills&groupid=877). For enterprise inquiries, contact your dedicated account manager.
