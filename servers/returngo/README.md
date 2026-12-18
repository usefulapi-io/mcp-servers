# ReturnGO MCP server

> Read return requests, refunds and shipments; set RMA status and add comments in ReturnGO. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ReturnGO).

- Server URL: https://returngo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/returngo/

## Connect ReturnGO to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ReturnGO by UsefulAPI, URL https://returngo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ReturnGO%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freturngo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http returngo https://returngo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install returngo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ReturnGO by UsefulAPI' https://returngo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add returngo --url https://returngo.usefulapi.io/mcp`, then `codex mcp login returngo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ReturnGO by UsefulAPI, URL https://returngo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ReturnGO by UsefulAPI, URL https://returngo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://returngo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReturnGO API key** and **Store URL**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in ReturnGO → **Settings → API** (one key per store owner). The store URL is your shop host, for example **demo-store.myshopify.com**. Both are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which return requests are waiting for approval?
- Show me the RMAs created this week and their status.
- Approve RMA 1234 and add a note that the item was checked.
- Which refunds are still in Requested status?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ReturnGO server only.

## Tools (13)

### Read only (4)

- `returngo_list_rmas`: List RMAs. List and search return requests (RMAs) for the store. Filter by status, creation or update time, order names, tracking numbers or customer ids. Use the returned cursor to page.
- `returngo_get_rma`: Get an RMA. Get one RMA with its items, status, timeline, shipments and transactions. Set includeMedia to include customer-uploaded photos.
- `returngo_list_transactions`: List transactions. List and search refunds, payment authorizations, captures and invoice payments linked to returns. Filter by status, type, processor, RMA or order ids.
- `returngo_list_webhooks`: List webhooks. List the webhooks registered for the store, with their event subscriptions and target URLs.

### Changes data (5)

- `returngo_track_shipment`: Track a shipment. Get the current tracking status of a return shipment after it was created. Give the shipment id, creation date, order id, destination zip and tracking number.
- `returngo_set_shipment`: Set shipment details. Update the carrier, tracking number, tracking URL, label URL and status of one shipment. All five fields are sent, so pass the current values for the ones you do not change.
- `returngo_add_rma_comment`: Add an RMA comment. Add a merchant comment to an RMA's timeline. The note is HTML text. Adds a new comment each call.
- `returngo_set_rma_status`: Set an RMA status. Move an RMA to a new status. ReturnGO runs every side effect of that transition, as set by the return policy (for example customer emails or refunds). Give reject\_reason for Rejected and cancel\_reason for Canceled.
- `returngo_update_transaction`: Update a transaction. Set the status of a transaction, or link it to an external reference (for example a refund processed on your platform). Allowed transitions: Requested to Success or Failed, Failed to Success.

### Your UsefulAPI plan (4)

- `returngo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `returngo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ReturnGO tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `returngo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ReturnGO (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `returngo_cancel_subscription`: Cancel the paid plan. Cancel every paid ReturnGO subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run returngo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ReturnGO in Claude or ChatGPT?

Find return requests waiting for action. Check refunds that are still open. Set an RMA status and add a note. Update a refund or a return shipment. Review the webhooks of the store. See [what you can do](https://usefulapi.io/returngo/#uses) for the details.

### Is this an official ReturnGO product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ReturnGO. The server calls the ReturnGO API with your own ReturnGO access, so it sees only the data that your account can see.

### How do I connect ReturnGO to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ReturnGO by UsefulAPI** and the URL `https://returngo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ReturnGO API key** and **Store URL**. Then turn on **ReturnGO by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http returngo https://returngo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/returngo/#connect).

### How do I connect ReturnGO to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ReturnGO by UsefulAPI** and the URL `https://returngo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ReturnGO API key** and **Store URL**. Then install **ReturnGO by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ReturnGO MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ReturnGO API key** and **Store URL**. See [Before you connect](https://usefulapi.io/returngo/#setup) for where to find them.

### Do I put my ReturnGO key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReturnGO API key** and **Store URL**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ReturnGO credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ReturnGO API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ReturnGO.

### Can the AI change my ReturnGO data?

Yes, if you approve it. 5 of the 9 ReturnGO tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`returngo_usage_status` is free). They do not change the limits of the ReturnGO API, which still apply. Each subscription covers this ReturnGO server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `returngo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `returngo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `returngo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ReturnGO tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `returngo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ReturnGO MCP server page](https://usefulapi.io/returngo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
