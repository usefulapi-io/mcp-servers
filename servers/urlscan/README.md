# urlscan.io MCP server

> Submit URL scans, search past scans, and read scan verdicts and infrastructure in urlscan.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by urlscan.io).

- Server URL: https://urlscan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/urlscan/

## Connect urlscan.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name urlscan.io by UsefulAPI, URL https://urlscan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=urlscan.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Furlscan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http urlscan https://urlscan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install urlscan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'urlscan.io by UsefulAPI' https://urlscan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add urlscan --url https://urlscan.usefulapi.io/mcp`, then `codex mcp login urlscan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name urlscan.io by UsefulAPI, URL https://urlscan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name urlscan.io by UsefulAPI, URL https://urlscan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://urlscan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **urlscan.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in urlscan.io under **Profile → Settings & API → API Keys → New API key** (a free account is enough). Scans you submit count against your own quota. Your key is used only to call the urlscan.io API on your behalf; it is never shown to anyone.

## Example requests

- Scan this suspicious link privately and tell me what the page does: https://example.com/login
- Have there been any scans of example.com in the last 7 days? Show the titles and IPs.
- Find recent scans of pages titled "Sign in" hosted on AS13335.
- How much of my urlscan.io quota is left today?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this urlscan.io server only.

## Tools (9)

### Read only (4)

- `urlscan_get_quotas`: Get API quotas. Your urlscan.io API quotas and current usage, per action (public / unlisted / private scans, search, result retrieval, ...) and per minute, hour and day: limit, used, remaining, percent. Check it before submitting scans.
- `urlscan_list_scan_countries`: List scan countries. Two-letter country codes a scan can be run from (the `country` option of urlscan\_submit\_scan). Free plans may only be able to pick a country for public scans.
- `urlscan_search`: Search scans. Search urlscan.io's index of past scans (public scans by anyone, plus your own unlisted/private scans). `q` is an Elasticsearch query string, e.g. `domain:example.com`, `page.domain:example.com AND date:>now-7d`, `ip:1.2.3.4`, `page.asn:AS13335`, `hash:<sha256>`, `filename:login.js`, `task.tags:phishing`, `page.title:"Sign in"`. Returns per hit: scan\_id, URL, domain, IP, country, ASN, title, status, stats, and links to the result page and screenshot. Pass next\_search\_after as search\_after for the next (older) page. Free keys can only search a limited number of recent days (search\_date\_limit\_days in the reply).
- `urlscan_get_scan_result`: Get scan result. The result of a scan, summarised: verdicts (overall, urlscan, engines, community: score, malicious, categories, brands), page facts (IP, country, ASN, server, title, HTTP status, domain age, TLS), request stats, contacted domains / IPs / URLs / file hashes (capped lists), detected technologies, downloads, the redirect chain, and LINKS to the result page, screenshot and DOM snapshot (the screenshot and DOM are not returned as data). Cookies, storage and response bodies are left out. If the scan has not finished the answer is status `pending`: retry in 5-10 seconds. Needs an API key to read.

### Changes data (1)

- `urlscan_submit_scan`: Submit a URL scan. WRITE: submit ONE URL to urlscan.io to be loaded in a sandbox browser and analysed. It uses your scan quota for the chosen visibility (the free plan has 50 private scans per day; check urlscan\_get\_quotas), and urlscan.io's browser will visit the URL. Visibility defaults to PRIVATE (visible only to you). `unlisted` shows the URL to vetted security researchers; `public` shows the URL and the whole result to everyone on urlscan.io: use it only for URLs that carry no personal or non-public information. Returns the scan\_id and links; the result is ready after about 10-30 seconds: call urlscan\_get\_scan\_result (it reports `pending` until then). If the account has "Enforce visibility" enabled in its urlscan.io settings, that setting overrides the requested visibility (the reply then carries a warning). Never put passwords, tokens or personal data in the URL.

### Your UsefulAPI plan (4)

- `urlscan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `urlscan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the urlscan.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `urlscan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for urlscan.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `urlscan_cancel_subscription`: Cancel the paid plan. Cancel every paid urlscan.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run urlscan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with urlscan.io in Claude or ChatGPT?

Scan a suspicious link in a private sandbox. See whether a domain was scanned recently. Find pages on the same hosting network. Scan a page from a chosen country. Check your scan quota before a batch. See [what you can do](https://usefulapi.io/urlscan/#uses) for the details.

### Is this an official urlscan.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by urlscan.io. The server calls the urlscan.io API with your own urlscan.io access, so it sees only the data that your account can see.

### How do I connect urlscan.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **urlscan.io by UsefulAPI** and the URL `https://urlscan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **urlscan.io API key**. Then turn on **urlscan.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http urlscan https://urlscan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/urlscan/#connect).

### How do I connect urlscan.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **urlscan.io by UsefulAPI** and the URL `https://urlscan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **urlscan.io API key**. Then install **urlscan.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted urlscan.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **urlscan.io API key**. See [Before you connect](https://usefulapi.io/urlscan/#setup) for where to find it.

### Do I put my urlscan.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **urlscan.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my urlscan.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the urlscan.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in urlscan.io.

### Can the AI change my urlscan.io data?

Yes, if you approve it. 1 of the 5 urlscan.io tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`urlscan_usage_status` is free). They do not change the limits of the urlscan.io API, which still apply. Each subscription covers this urlscan.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `urlscan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `urlscan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `urlscan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a urlscan.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `urlscan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [urlscan.io MCP server page](https://usefulapi.io/urlscan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
