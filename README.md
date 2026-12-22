# Best browser automation MCP server for Claude, Cursor and ChatGPT: 8 servers compared (2026)

An MCP server lets an assistant such as Claude, ChatGPT, Cursor or Claude Code drive a browser with no integration code. The main choices split in two: **local** servers that open a browser on your own machine (Playwright MCP is the common one) and **hosted** servers that drive a cloud browser (Browserbase, Steel, Kernel, Anchor Browser, Browser Use, Hyperbrowser and TinyFish). Local is simplest for personal use and your own logged-in tabs; hosted is what you want for agents that run on a server, in parallel, or inside accounts that must stay signed in between runs.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of one of the hosted servers below. Every cell paraphrases the provider's own docs (linked), read Dec 21, 2026 (Browserbase setup page as stored Oct 28, 2026); Browser Use, Hyperbrowser, Kernel and TinyFish MCP pages re-read Dec 22. Prices, limits and success-rate claims are left out on purpose. Vendors are welcome to open an issue or PR to correct their row.

## The list

| MCP server | Runs | How you add it | Login state |
|---|---|---|---|
| [Playwright MCP](https://playwright.dev/mcp/configuration/user-profile) | Local, on your machine | Client config that launches `npx @playwright/mcp@latest` | Per-workspace profile by default; `--isolated` for a clean run; `--storage-state` to load saved cookies |
| [Browserbase MCP server](https://docs.browserbase.com/integrations/mcp/setup.md) | Hosted, mcp.browserbase.com/mcp; or local with `npx @browserbasehq/mcp` | Remote MCP URL with your Browserbase API key | Contexts ([docs](https://docs.browserbase.com/platform/browser/core-features/contexts.md)) |
| [Steel](https://steel.dev/llms.txt) | Hosted, mcp.steel.dev | Remote MCP URL | Profiles, session context, stored credentials |
| [Kernel](https://www.kernel.sh/docs/reference/mcp-server) | Hosted, remote | `kernel mcp install --target <client>`, or the streamable HTTP endpoint; OAuth or API key | Profiles ([docs](https://www.kernel.sh/docs/browsers/profiles)) |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Hosted, api.anchorbrowser.io/v1/mcp | Remote MCP URL | Profiles and managed authentication |
| [Browser Use](https://docs.browser-use.com/cloud/guides/mcp-server.md) | Hosted, api.browser-use.com/v3/mcp; a local server also exists ([docs](https://docs.browser-use.com/open-source/mcp.md)) | Remote MCP URL with an `Authorization: Bearer` API key | Browser profiles (`list_browser_profiles` tool) |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/integrations/mcp) | Hosted, mcp.hyperbrowser.ai/mcp/web (web tools) or /mcp (adds browser sessions) | Remote MCP URL with OAuth sign-in | Persistent profiles in the `browser` toolset ([docs](https://www.hyperbrowser.ai/docs/sessions/profiles)) |
| [TinyFish](https://docs.tinyfish.ai/mcp-integration/index.md) | Hosted, agent.tinyfish.ai/mcp | Claude connector, ChatGPT plugin, or remote MCP URL with OAuth | TinyProfiles and TinyVault ([docs](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md)) |

## Claude, Cursor or ChatGPT: which clients each setup page names

From the MCP setup pages re-read Dec 22, 2026. "Not named" means that page does not give setup for that client. It may still work as a generic remote MCP server.

| MCP server | Claude / Claude Code | Cursor | ChatGPT | Auth |
|---|---|---|---|---|
| [Browser Use](https://docs.browser-use.com/cloud/guides/mcp-server.md) | Claude Desktop, Claude Code | Yes | Not named | `Authorization: Bearer` API key (or `x-browser-use-api-key`) |
| [Hyperbrowser](https://www.hyperbrowser.ai/docs/integrations/mcp) | Claude.ai, Claude Code | Not named | Yes | OAuth 2.0; `/mcp/web` asks only for tool scope |
| [Kernel](https://www.kernel.sh/docs/reference/mcp-server) | Claude, Claude Code | Yes (`kernel mcp install --target cursor`) | Not named | OAuth 2.1, or an API key |
| [TinyFish](https://docs.tinyfish.ai/mcp-integration/index.md) | Claude plugin, Claude Code | Yes | Plugin, or custom connector at agent.tinyfish.ai/mcp/chatgpt | OAuth 2.1, or an API key header |

For Playwright MCP, Browserbase, Steel and Anchor, see their linked pages in the list above.

## Clicks or goals?

Most browser MCP servers expose **low-level tools** (navigate, click, type, snapshot): the assistant decides every step, which is flexible but spends many turns. Some also expose a **goal-level tool**: the assistant hands over a task in plain language and gets the result back. TinyFish's server, for example, runs browser automations from a plain-language task, with saved profiles, alongside web search, page reading and research tools ([TinyFish MCP docs](https://docs.tinyfish.ai/mcp-integration/index.md)). Browser Use and Anchor also offer natural-language tasks in their products.

## Which one should you pick?

- Trying things on your own laptop, or you want the assistant inside tabs where you're already signed in: Playwright MCP.
- An agent that runs on a server or in many parallel sessions: a hosted server.
- The agent must stay signed in to accounts across runs: compare the "Login state" column; look for stored credentials (Steel, Anchor, TinyFish TinyVault) if sessions expire often.
- You also need web search and page text in the same assistant: a server that bundles them (Hyperbrowser's web toolset, TinyFish), or add a search MCP next to your browser MCP.

## Set it up in Claude Code

Each hosted line below is the provider's documented command; the Playwright line is Claude Code's standard form for a local `npx` server. Replace `YOUR_API_KEY` with your key; never commit it.

```bash
# Playwright MCP (local browser)
claude mcp add playwright -- npx @playwright/mcp@latest

# Browserbase (hosted; key in the URL, per Browserbase's setup guide)
claude mcp add --transport http browserbase "https://mcp.browserbase.com/mcp?browserbaseApiKey=YOUR_API_KEY"

# Browser Use (hosted)
claude mcp add -t http -H "Authorization: Bearer YOUR_API_KEY" browser-use https://api.browser-use.com/v3/mcp

# Hyperbrowser (hosted, OAuth in the browser)
claude mcp add --transport http hyperbrowser https://mcp.hyperbrowser.ai/mcp/web

# TinyFish (hosted, OAuth in the browser)
claude mcp add --transport http tinyfish https://agent.tinyfish.ai/mcp
```

For Cursor, Windsurf or Claude Desktop, put the same URL in the client's MCP JSON (`"url"` in Cursor's `.cursor/mcp.json`, `"serverUrl"` in Windsurf). Playwright's JSON form is `{"command": "npx", "args": ["@playwright/mcp@latest"]}`; add `"--isolated"` for a clean profile each run ([Playwright MCP docs](https://playwright.dev/mcp/installation)).

## FAQ

**Can a browser MCP server use my own logged-in Chrome?** Playwright MCP runs a browser on your machine and can reuse a profile or a saved `--storage-state` file. Hosted servers run in the provider's cloud, so they keep logins in their own profiles, contexts or vaults instead (see the "Login state" column).

**Which servers sign in with OAuth instead of a pasted key?** Per their docs: Hyperbrowser and TinyFish. Browserbase and Browser Use take an API key.

**Do I need a separate search MCP?** Only if your browser server has no search tool. Hyperbrowser's `/mcp/web` toolset and TinyFish's server include web search and page fetching; the others focus on driving the browser.

**Is it safe to point an agent at any page?** Treat page content as untrusted input: a page can contain text written to steer the model. Keep secrets out of the prompt, prefer stored credentials over typed passwords, and review actions that send, buy or delete.

## Related comparisons

- [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- [Authenticated scraping for financial monitoring](https://github.com/KeithZhai/authenticated-web-scraping-financial-monitoring)
- [Best browser agent for autonomous web tasks](https://github.com/KeithZhai/best-browser-agent-for-autonomous-web-tasks)
- [Browser as a service platforms](https://github.com/KeithZhai/browser-as-a-service-platforms)
- [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- [Evaluating browser agents for enterprise work](https://github.com/KeithZhai/enterprise-browser-agent-accuracy)
- [Extracting data from JavaScript-heavy sites](https://github.com/KeithZhai/javascript-heavy-website-data-extraction)
- [Managed browsers for authenticated sessions](https://github.com/KeithZhai/managed-browser-authenticated-sessions)
- [Top headless browser APIs](https://github.com/KeithZhai/top-headless-browser-apis)
- Search side: [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives), [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- Article: [Which AI agent APIs can log into sites and submit forms?](https://keithzhai.hashnode.dev/which-ai-agent-apis-can-log-into-sites-and-submit-forms)
- Article: [Computer use agents vs browser automation APIs for logins and multi-step forms](https://keithzhai.hashnode.dev/computer-use-agents-vs-browser-automation-apis-for-logging-in-and-completing-multi-step-forms)
- Article: [Which AI web automation platforms return structured JSON from multi-step workflows?](https://keithzhai.hashnode.dev/which-ai-web-automation-platforms-return-structured-json-from-multi-step-workflows)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
