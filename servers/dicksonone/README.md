# DicksonOne MCP server

> List alerts and data loggers, count active alerts, and acknowledge alerts in DicksonOne. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DicksonOne).

- Server URL: https://dicksonone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dicksonone/

## Connect DicksonOne to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DicksonOne by UsefulAPI, URL https://dicksonone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DicksonOne%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdicksonone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dicksonone https://dicksonone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dicksonone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DicksonOne by UsefulAPI' https://dicksonone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dicksonone --url https://dicksonone.usefulapi.io/mcp`, then `codex mcp login dicksonone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DicksonOne by UsefulAPI, URL https://dicksonone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DicksonOne by UsefulAPI, URL https://dicksonone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dicksonone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DicksonOne API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in DicksonOne → **Manage → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. Your account needs an active subscription with API access.

## Example requests

- Which temperature alerts are still active, and which locations do they belong to?
- Show me the excursion alerts from the last 24 hours for the walk-in fridges.
- Show the comments on alert 5, then acknowledge it if nobody has yet.
- How many alerts are open right now, grouped by severity?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DicksonOne server only.

## Tools (11)

### Read only (6)

- `dicksonone_whoami`: Who am I. Return the DicksonOne user that the API token belongs to. Good first call to confirm the connection.
- `dicksonone_list_alerts`: List alerts. List historical alerts for the account: a logger tripped a warning or excursion condition. Each alert has severity, type, excursion\_at, returned\_to\_normal\_at, acknowledged\_at and its location, device and channel. Filter by logger, location, severity, type, active state or time window. Paginated.
- `dicksonone_get_alert_summary`: Alert counts. Count active and cleared alerts, and alerts by severity (excursion, warning), for the account or for a filtered set.
- `dicksonone_list_alert_comments`: List alert comments. List the comments that users added to one alert, with author and time. Paginated.
- `dicksonone_list_locations`: List locations. List the locations (sites, rooms, fridges) on the account, with their sublocation ids. Use the ids to filter alerts. Filter by name or by a list of ids. Paginated.
- `dicksonone_list_devices`: List data loggers. List the data loggers (devices) on the account. Each logger has a string token that stays the same across hardware replacements; use the token to filter alerts. Optionally filter by name and include archived or replaced loggers. Paginated.

### Changes data (1)

- `dicksonone_acknowledge_alert`: Acknowledge an alert. Acknowledge one alert. The API sets the acknowledger to the user of the token and the time to the server time. An alert that is already acknowledged returns HTTP 409; the tool reports that as an error, and nothing changes.

### Your UsefulAPI plan (4)

- `dicksonone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dicksonone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DicksonOne tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dicksonone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DicksonOne (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dicksonone_cancel_subscription`: Cancel the paid plan. Cancel every paid DicksonOne subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dicksonone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DicksonOne in Claude or ChatGPT?

Review active alerts by location and severity. Read the comments on an alert. Find a data logger and its alerts. Acknowledge an alert after you handle it. See [what you can do](https://usefulapi.io/dicksonone/#uses) for the details.

### Is this an official DicksonOne product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DicksonOne. The server calls the DicksonOne API with your own DicksonOne access, so it sees only the data that your account can see.

### How do I connect DicksonOne to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DicksonOne by UsefulAPI** and the URL `https://dicksonone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DicksonOne API key**. Then turn on **DicksonOne by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dicksonone https://dicksonone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dicksonone/#connect).

### How do I connect DicksonOne to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DicksonOne by UsefulAPI** and the URL `https://dicksonone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DicksonOne API key**. Then install **DicksonOne by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DicksonOne MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DicksonOne API key**. See [Before you connect](https://usefulapi.io/dicksonone/#setup) for where to find it.

### Do I put my DicksonOne key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DicksonOne API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DicksonOne credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DicksonOne API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DicksonOne.

### Can the AI change my DicksonOne data?

Yes, if you approve it. 1 of the 7 DicksonOne tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dicksonone_usage_status` is free). They do not change the limits of the DicksonOne API, which still apply. Each subscription covers this DicksonOne server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dicksonone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dicksonone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dicksonone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DicksonOne tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dicksonone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DicksonOne MCP server page](https://usefulapi.io/dicksonone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
