# Segment MCP server

> Read sources, destinations, tracking plans and warehouses, and their connections in Segment. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Segment).

- Server URL: https://segment.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/segment/

## Connect Segment to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Segment by UsefulAPI, URL https://segment.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Segment%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsegment.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http segment https://segment.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install segment@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Segment by UsefulAPI' https://segment.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add segment --url https://segment.usefulapi.io/mcp`, then `codex mcp login segment`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Segment by UsefulAPI, URL https://segment.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Segment by UsefulAPI, URL https://segment.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://segment.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace region** and **Public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Segment under Settings → Workspace settings → Access Management → Tokens → Create Token → Public API (Workspace Owners only; Team or Business plan). Your token is used only to call the Public API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which sources in our workspace are disabled, and which destinations do they feed?
- List our tracking plans and show when each one was last updated.
- Which warehouses are connected, and which sources sync into each one?
- Show the configuration of the Mixpanel destination on our website source.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Segment server only.

## Tools (15)

### Read only (11)

- `segment_get_workspace`: Get the workspace. Get the Segment workspace this token belongs to (id, name, slug). Good first call to confirm the connection and the region.
- `segment_list_sources`: List sources. List the sources in the workspace: each source's id, name, slug, enabled flag, write keys and metadata (the catalog type).
- `segment_get_source`: Get a source. Get one source by id: its settings, labels, enabled flag and write keys.
- `segment_list_source_destinations`: List destinations connected to a source. List the destinations connected to one source: each connection's id, name, enabled flag and metadata.
- `segment_list_destinations`: List destinations. List the destinations in the workspace: each destination's id, enabled flag, sourceId and metadata (the catalog type).
- `segment_get_destination`: Get a destination. Get one destination by id: its settings, enabled flag, the source it is connected to and its metadata.
- `segment_list_tracking_plans`: List tracking plans. List the tracking plans in the workspace: each plan's id, name, type and last update time.
- `segment_get_tracking_plan`: Get a tracking plan. Get one tracking plan by id: its name, description, type and timestamps.
- `segment_list_warehouses`: List warehouses. List the warehouses connected to the workspace: each warehouse's id, name, type and status.
- `segment_get_warehouse`: Get a warehouse. Get one warehouse by id: its settings, type and status.
- `segment_list_warehouse_sources`: List sources synced to a warehouse. List the sources connected to one warehouse: each source's id, name and sync settings.

### Your UsefulAPI plan (4)

- `segment_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `segment_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Segment tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `segment_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Segment (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `segment_cancel_subscription`: Cancel the paid plan. Cancel every paid Segment subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run segment\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Segment in Claude or ChatGPT?

Find disabled sources and the destinations they feed. Review the tracking plans of the workspace. Map the warehouses to the sources that sync into them. Trace a destination back to its source. See [what you can do](https://usefulapi.io/segment/#uses) for the details.

### Is this an official Segment product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Segment. The server calls the Segment API with your own Segment access, so it sees only the data that your account can see.

### How do I connect Segment to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Segment by UsefulAPI** and the URL `https://segment.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workspace region** and **Public API token**. Then turn on **Segment by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http segment https://segment.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/segment/#connect).

### How do I connect Segment to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Segment by UsefulAPI** and the URL `https://segment.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workspace region** and **Public API token**. Then install **Segment by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Segment MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workspace region** and **Public API token**. See [Before you connect](https://usefulapi.io/segment/#setup) for where to find them.

### Do I put my Segment key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace region** and **Public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Segment credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Segment API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Segment.

### Can the AI change my Segment data?

All 11 Segment tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`segment_usage_status` is free). They do not change the limits of the Segment API, which still apply. Each subscription covers this Segment server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `segment_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `segment_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `segment_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Segment tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `segment_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Segment MCP server page](https://usefulapi.io/segment/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
