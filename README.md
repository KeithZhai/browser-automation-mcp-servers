# MCP servers for browser automation, compared (2026)

An MCP server lets an assistant such as Claude, ChatGPT, Cursor or Claude Code drive a browser with no integration code. The main choices split in two: **local** servers that open a browser on your own machine (Playwright MCP is the common one) and **hosted** servers that drive a cloud browser (Browserbase, Steel, Kernel, Anchor Browser, Browser Use, Hyperbrowser and TinyFish). Local is simplest for personal use and your own logged-in tabs; hosted is what you want for agents that run on a server, in parallel, or inside accounts that must stay signed in between runs.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of one of the hosted servers below. Every cell paraphrases the provider's own docs (linked), read Dec 21, 2026. Prices, limits and success-rate claims are left out on purpose. Vendors are welcome to open an issue or PR to correct their row.

## The list

| MCP server | Runs | How you add it | Login state |
|---|---|---|---|
| [Playwright MCP](https://playwright.dev/mcp/configuration/user-profile) | Local, on your machine | Client config that launches `npx @playwright/mcp@latest` | Per-workspace profile by default; `--isolated` for a clean run; `--storage-state` to load saved cookies |
| [Browserbase MCP server](https://browserbase.com/use-case/browser-mcp) | Hosted, or local | See Browserbase's MCP docs | Contexts ([docs](https://docs.browserbase.com/platform/browser/core-features/contexts.md)) |
| [Steel](https://steel.dev/llms.txt) | Hosted, mcp.steel.dev | Remote MCP URL | Profiles, session context, stored credentials |
| [Kernel](https://www.kernel.sh/docs/reference/mcp-server) | Hosted, remote | `kernel mcp install --target <client>`, or the streamable HTTP endpoint; OAuth or API key | Profiles ([docs](https://www.kernel.sh/docs/browsers/profiles)) |
| [Anchor Browser](https://docs.anchorbrowser.io/essentials/managed-authentication) | Hosted, api.anchorbrowser.io/v1/mcp | Remote MCP URL | Profiles and managed authentication |
| [Browser Use](https://docs.browser-use.com/llms.txt) | Hosted MCP server | See Browser Use's docs | Profiles |
| [Hyperbrowser](https://hub.docker.com/mcp/server/hyperbrowser) | Listed in Docker's MCP catalog | Docker MCP toolkit | Profiles ([docs](https://www.hyperbrowser.ai/docs/sessions/profiles)) |
| [TinyFish](https://docs.tinyfish.ai/mcp-integration/index.md) | Hosted, agent.tinyfish.ai/mcp | Claude connector, ChatGPT plugin, or remote MCP URL with OAuth | TinyProfiles and TinyVault ([docs](https://docs.tinyfish.ai/tinyagent/api/profiles/tinyprofile.md)) |

## Clicks or goals?

Most browser MCP servers expose **low-level tools** (navigate, click, type, snapshot): the assistant decides every step, which is flexible but spends many turns. Some also expose a **goal-level tool**: the assistant hands over a task in plain language and gets the result back. TinyFish's server, for example, runs browser automations from a plain-language task, with saved profiles, alongside web search, page reading and research tools ([TinyFish MCP docs](https://docs.tinyfish.ai/mcp-integration/index.md)). Browser Use and Anchor also offer natural-language tasks in their products.

## Which one should you pick?

- Trying things on your own laptop, or you want the assistant inside tabs where you're already signed in: Playwright MCP.
- An agent that runs on a server or in many parallel sessions: a hosted server.
- The agent must stay signed in to accounts across runs: compare the "Login state" column; look for stored credentials (Steel, Anchor, TinyFish TinyVault) if sessions expire often.
- You also need web search and page text in the same assistant: a server that bundles them (TinyFish), or add a search MCP next to your browser MCP.

## Add TinyFish to Claude Code

```bash
claude mcp add --transport http tinyfish https://agent.tinyfish.ai/mcp
```

## Related

- Cloud browsers for agents compared: [KeithZhai/browserbase-alternatives](https://github.com/KeithZhai/browserbase-alternatives)
- Letting an agent use sites that need a login: [KeithZhai/ai-agent-website-login](https://github.com/KeithZhai/ai-agent-website-login)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
