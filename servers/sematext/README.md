# Sematext MCP server

> Read Synthetics monitors and Logs; start monitor runs and search logs in Sematext. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sematext).

- Server URL: https://sematext.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sematext/

## Connect Sematext to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sematext by UsefulAPI, URL https://sematext.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sematext%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsematext.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sematext https://sematext.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sematext@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sematext by UsefulAPI' https://sematext.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sematext --url https://sematext.usefulapi.io/mcp`, then `codex mcp login sematext`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sematext by UsefulAPI, URL https://sematext.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sematext by UsefulAPI, URL https://sematext.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sematext.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sematext region** and **Sematext API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the API key from Sematext under Settings → API (apps.sematext.com for US, apps.eu.sematext.com for EU). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. Logs App tokens are not needed here: you pass one per search.

## Example requests

- Which of our Synthetics monitors are failing right now, and from which locations?
- Show the Logs events with status 500 from the last hour, grouped by host.
- Run the checkout monitor now from Frankfurt and Sydney and tell me the result.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sematext server only.

## Tools (10)

### Read only (5)

- `sematext_list_apps`: List apps. List the apps (Logs, Synthetics, Monitoring, Events and others) in the Sematext account behind the API key, with their ids, names and types. Start here to find appId values.
- `sematext_list_synthetics_monitors`: List Synthetics monitors. List the uptime and browser (Synthetics) monitors of one Synthetics app: name, type (HTTP or BROWSER), interval, enabled flag, status (PASSING or FAILING), locations and alert conditions.
- `sematext_get_synthetics_monitor`: Get a Synthetics monitor. Get one Synthetics monitor of an app: its status, interval, locations, alert conditions, last failed result and average availability.
- `sematext_search_logs`: Search logs (query string). Search log events of one Logs app with a query string (Elasticsearch URI search syntax, for example 'status:500 AND host:web-01'). Returns the hits with their fields and timestamps. Pass the Logs App token in logsToken. Sematext API: GET logsene-search.sematext.com/\<token\>/\_search?q=.
- `sematext_search_logs_dsl`: Search logs (query DSL). Search log events of one Logs app with an Elasticsearch/OpenSearch query DSL body. Use it for filters, ranges, sorting and aggregations (for example a count per status code). Pass the Logs App token in logsToken. Sematext API: POST logsene-search.sematext.com/\<token\>/\_search.

### Changes data (1)

- `sematext_run_synthetics_monitors`: Run Synthetics monitors now. Start an immediate check run of one or more Synthetics monitors from the chosen locations. Each run uses the vendor's check quota. Location ids: 1 N. Virginia, 2 Ireland, 3 Mumbai, 4 Singapore, 5 Sydney, 6 Frankfurt, 7 Sao Paulo, 8 N. California, 9 Montreal.

### Your UsefulAPI plan (4)

- `sematext_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sematext_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sematext tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sematext_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sematext (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sematext_cancel_subscription`: Cancel the paid plan. Cancel every paid Sematext subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sematext\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sematext in Claude or ChatGPT?

See which Synthetics monitors are failing. Search log events for errors. Count log events by status code. Run a monitor now from chosen locations. See [what you can do](https://usefulapi.io/sematext/#uses) for the details.

### Is this an official Sematext product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sematext. The server calls the Sematext API with your own Sematext access, so it sees only the data that your account can see.

### How do I connect Sematext to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sematext by UsefulAPI** and the URL `https://sematext.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sematext region** and **Sematext API key**. Then turn on **Sematext by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sematext https://sematext.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sematext/#connect).

### How do I connect Sematext to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sematext by UsefulAPI** and the URL `https://sematext.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sematext region** and **Sematext API key**. Then install **Sematext by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sematext MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sematext region** and **Sematext API key**. See [Before you connect](https://usefulapi.io/sematext/#setup) for where to find them.

### Do I put my Sematext key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sematext region** and **Sematext API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sematext credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sematext API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sematext.

### Can the AI change my Sematext data?

Yes, if you approve it. 1 of the 6 Sematext tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sematext_usage_status` is free). They do not change the limits of the Sematext API, which still apply. Each subscription covers this Sematext server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sematext_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sematext_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sematext_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sematext tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sematext_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sematext MCP server page](https://usefulapi.io/sematext/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
