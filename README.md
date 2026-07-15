# DataForSEO for Claude Code

A Claude Code plugin that connects [DataForSEO](https://dataforseo.com) to Claude — live Google SERPs, keyword search volume and CPC, and DataForSEO Labs data (ranked keywords, competitor domains, keyword ideas).

Claude prompts you for your API credentials when you install it. Your API password is stored in your system keychain, never in a config file.

## Install

```
/plugin marketplace add SalumuRamazani/dataforseo-claude-plugin
/plugin install dataforseo@seo-tools
```

Claude will ask for:

| Field | Where to find it |
| :---- | :--------------- |
| **DataForSEO login** | The email you sign in with |
| **DataForSEO API password** | [app.dataforseo.com/api-access](https://app.dataforseo.com/api-access) |
| **Enabled modules** | Optional. Defaults to `SERP,KEYWORDS_DATA,DATAFORSEO_LABS` |

Restart Claude Code after installing, then try:

> What's the search volume and CPC for "emergency plumber" in the US?

## Requirements

- **Node.js 18+** — the DataForSEO server uses `fetch()`. The plugin finds a suitable Node automatically, even if an older one comes first on your `PATH`.
- **A verified DataForSEO account** with credit. Data endpoints stay blocked until you verify in the user panel.

## Two things that will trip you up

**Your API password is not your account password.** They're separate credentials. Using your website login password returns `40100 — not authorized`, which reads like a typo but isn't. Get the API password from [app.dataforseo.com/api-access](https://app.dataforseo.com/api-access).

**An unverified account returns `40104`.** Confusingly, authentication *succeeds* while every data request fails, because account endpoints work but data endpoints don't. Verify at [app.dataforseo.com](https://app.dataforseo.com/).

## Choosing modules

Each module adds tools. Fewer modules means fewer tools competing for Claude's attention, so enable only what you use.

| Module | What it covers |
| :----- | :------------- |
| `SERP` | Live Google/Bing/Yahoo and YouTube search results |
| `KEYWORDS_DATA` | Search volume, CPC, Google Trends |
| `DATAFORSEO_LABS` | Ranked keywords, competitors, keyword ideas, difficulty |
| `ONPAGE` | Crawl pages for on-page SEO metrics |
| `BACKLINKS` | Backlink profiles and referring domains |
| `BUSINESS_DATA` | Google Business, reviews |
| `DOMAIN_ANALYTICS` | Domain-level technology and traffic data |
| `CONTENT_ANALYSIS` | Brand mentions and sentiment |
| `MERCHANT` | Amazon and Google Shopping data |
| `AI_OPTIMIZATION` | LLM visibility and conversational search |

Change them any time via `/plugin` → configure `dataforseo`.

## Cost

DataForSEO bills per request — roughly $0.002 for a live SERP call and ~$0.012 for a Labs keyword lookup. Claude can burn through a small balance quickly during a research pass, so keep an eye on it.

## Troubleshooting

| Symptom | Cause |
| :------ | :---- |
| `fetch is not defined` | No Node 18+ found. Install a current Node and restart. |
| `40100 — not authorized` | Wrong password — use the **API** password, not your login password. |
| `40104 — verify your account` | Account not verified in the DataForSEO panel. |
| `HTTP 403` on tool calls | Stale credentials in a running server. Restart Claude Code. |
| Tools don't appear | Restart Claude Code, or run `/reload-plugins`. |

## Credits

Wraps the official [`dataforseo-mcp-server`](https://github.com/dataforseo/mcp-server-typescript). This plugin packages it with credential prompting, keychain storage, and a Node version guard.

MIT licensed.
