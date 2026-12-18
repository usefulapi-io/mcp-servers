# Release Radar MCP server

> Correlate GitHub releases with Sentry issues and PagerDuty incidents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Release Radar).

- Server URL: https://release-radar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/release-radar/

## Connect Release Radar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Release Radar by UsefulAPI, URL https://release-radar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Release%20Radar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frelease-radar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http release-radar https://release-radar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install release-radar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Release Radar by UsefulAPI' https://release-radar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add release-radar --url https://release-radar.usefulapi.io/mcp`, then `codex mcp login release-radar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Release Radar by UsefulAPI, URL https://release-radar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Release Radar by UsefulAPI, URL https://release-radar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://release-radar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GitHub Personal Access Token (required)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

GitHub is required. Sentry and PagerDuty are optional — leave them blank to skip those tools. Your tokens are used only to call the APIs on your behalf and to derive a private account id.

## Example requests

- What broke since our last deploy of the acme-corp/web-app repo?
- Give me an incident snapshot of what is on fire right now.
- Prepare a start-of-shift handoff for on-call, using the acme-corp/web-app repo.
- What was the latest deployment for the acme-corp/web-app repo, and when did it go out?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Release Radar server only.

## Tools (9)

### Read only (5)

- `release_radar_whats_broken_since_last_deploy`: What's broken since the last deploy?. COMPOSITE. Finds the latest GitHub deployment/release for a repo, then queries Sentry for unresolved issues SINCE that deploy's timestamp (the deploy time drives the Sentry window), then looks up who's currently on-call in PagerDuty — and synthesizes one situational-awareness object. Degrades gracefully: if Sentry or PagerDuty creds are absent it returns what it can plus a note. GitHub is required (it's the anchor).
- `release_radar_incident_snapshot`: Current incident snapshot. COMPOSITE. A right-now on-call picture: top unresolved Sentry issues + active (triggered/acknowledged) PagerDuty incidents + who's currently on-call, fused into one snapshot with a human summary. Each service degrades independently if its creds are missing.
- `release_radar_oncall_handoff`: On-call handoff briefing. COMPOSITE. A start-of-shift briefing for whoever is currently on call, fusing all three services: (a) PagerDuty current on-call + any active (triggered/acknowledged) incidents they're inheriting, (b) the GitHub deployment/release that most recently shipped (what's live), and (c) Sentry's top unresolved errors. Correlates them into one object — including a heads-up when a fresh deploy coincides with active incidents (a likely culprit). Degrades gracefully: every service is optional; whatever's unconfigured or failing is named in `notes` and the briefing still returns. Never crashes.
- `release_radar_github_latest_deploy`: Latest GitHub deploy/release. Low-level building block: the latest GitHub deployment for a repo (falls back to the latest release), returning sha + timestamp. Used internally by release\_radar\_whats\_broken\_since\_last\_deploy.
- `release_radar_sentry_recent_issues`: Recent unresolved Sentry issues. Low-level building block: unresolved Sentry issues over a relative window.

### Your UsefulAPI plan (4)

- `release_radar_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `release_radar_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Release Radar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `release_radar_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Release Radar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `release_radar_cancel_subscription`: Cancel the paid plan. Cancel every paid Release Radar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run release\_radar\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Release Radar in Claude or ChatGPT?

Find what broke since the last deploy. Get a snapshot of what is on fire now. Prepare an on-call handoff briefing. Check when the latest deploy went out. List recent unresolved Sentry issues. See [what you can do](https://usefulapi.io/release-radar/#uses) for the details.

### Is this an official Release Radar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Release Radar. The server calls the Release Radar API with your own Release Radar access, so it sees only the data that your account can see.

### How do I connect Release Radar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Release Radar by UsefulAPI** and the URL `https://release-radar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GitHub Personal Access Token (required)**. Then turn on **Release Radar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http release-radar https://release-radar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/release-radar/#connect).

### How do I connect Release Radar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Release Radar by UsefulAPI** and the URL `https://release-radar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GitHub Personal Access Token (required)**. Then install **Release Radar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Release Radar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GitHub Personal Access Token (required)**. See [Before you connect](https://usefulapi.io/release-radar/#setup) for where to find it.

### Do I put my Release Radar key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GitHub Personal Access Token (required)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Release Radar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Release Radar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Release Radar.

### Can the AI change my Release Radar data?

All 5 Release Radar tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`release_radar_usage_status` is free). They do not change the limits of the Release Radar API, which still apply. Each subscription covers this Release Radar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `release_radar_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `release_radar_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `release_radar_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Release Radar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `release_radar_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Release Radar MCP server page](https://usefulapi.io/release-radar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
