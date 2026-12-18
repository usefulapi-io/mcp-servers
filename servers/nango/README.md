# Nango MCP server

> Read integrations, connections, syncs and records; start, pause or run syncs in Nango. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nango).

- Server URL: https://nango.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nango/

## Connect Nango to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nango by UsefulAPI, URL https://nango.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nango%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnango.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nango https://nango.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nango@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nango by UsefulAPI' https://nango.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nango --url https://nango.usefulapi.io/mcp`, then `codex mcp login nango`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nango by UsefulAPI, URL https://nango.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nango by UsefulAPI, URL https://nango.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nango.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nango Environment API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Nango → **Environment Settings → API Keys**. Use the Default - Full access key, or a key with the environment:integrations:list scope. Your key is used only to call the Nango API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which integrations are set up in our Nango environment, and which connections do they have?
- Show the status of the GitHub issues sync for our main connection.
- List the last synced Issue records for connection acme-prod since yesterday.
- Pause the Salesforce contacts sync for the connection that belongs to customer 42.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nango server only.

## Tools (14)

### Read only (6)

- `nango_list_integrations`: List integrations. List the integrations (provider setups with a unique key) in this Nango environment, without credentials. Start here to find a provider\_config\_key.
- `nango_get_integration`: Get an integration. Get one integration by its unique key: provider, display name and config, without client secrets.
- `nango_list_connections`: List connections. List connections (one per connected end user account) without tokens: id, provider, status, tags and errors. Filter by search text, end user id or limit.
- `nango_get_connection`: Get a connection. Get one connection's metadata, status and errors by connection id, without tokens. Uses the list route with a connectionId filter, because the single-connection route returns credentials.
- `nango_get_sync_status`: Get sync status. Get the status and last run of syncs for one integration, optionally for one connection. Use "\*" for every sync.
- `nango_list_records`: List synced records. Read records that a sync stored for one connection: model, limit, cursor and modified\_after for paging.

### Changes data (4)

- `nango_start_sync`: Start syncs. Start the schedule of named syncs for an integration (or one connection). Runs the sync now, then on its schedule. No effect if the schedule already runs.
- `nango_pause_sync`: Pause syncs. Pause the schedule of named syncs for an integration (or one connection). Stops future scheduled runs; records already stored stay.
- `nango_trigger_sync`: Run a sync once. Run named syncs once now, outside their schedule, for an integration (or one connection). Pulls data from the provider and updates stored records.
- `nango_call_tool`: Call a tool. Run one enabled Nango tool on a connection, synchronously. The tool acts in the connected provider, so it can create or change data there. Pass the tool input as a JSON object.

### Your UsefulAPI plan (4)

- `nango_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nango_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nango tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nango_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nango (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nango_cancel_subscription`: Cancel the paid plan. Cancel every paid Nango subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nango\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nango in Claude or ChatGPT?

Check integrations and connections. Check the status of syncs. Read synced records. Pause, start or run a sync. Call a tool in a connected app. See [what you can do](https://usefulapi.io/nango/#uses) for the details.

### Is this an official Nango product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nango. The server calls the Nango API with your own Nango access, so it sees only the data that your account can see.

### How do I connect Nango to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nango by UsefulAPI** and the URL `https://nango.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nango Environment API key**. Then turn on **Nango by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nango https://nango.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nango/#connect).

### How do I connect Nango to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nango by UsefulAPI** and the URL `https://nango.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nango Environment API key**. Then install **Nango by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nango MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nango Environment API key**. See [Before you connect](https://usefulapi.io/nango/#setup) for where to find it.

### Do I put my Nango key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nango Environment API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nango credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nango API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nango.

### Can the AI change my Nango data?

Yes, if you approve it. 4 of the 10 Nango tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nango_usage_status` is free). They do not change the limits of the Nango API, which still apply. Each subscription covers this Nango server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nango_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nango_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nango_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nango tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nango_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nango MCP server page](https://usefulapi.io/nango/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
