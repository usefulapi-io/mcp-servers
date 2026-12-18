# Loop Returns MCP server

> Read returns, orders, eligibility and shipments; add notes and flag returns in Loop Returns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Loop Returns).

- Server URL: https://loop-returns.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loop-returns/

## Connect Loop Returns to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Loop Returns by UsefulAPI, URL https://loop-returns.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Loop%20Returns%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floop-returns.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loop-returns https://loop-returns.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loop-returns@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Loop Returns by UsefulAPI' https://loop-returns.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loop-returns --url https://loop-returns.usefulapi.io/mcp`, then `codex mcp login loop-returns`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Loop Returns by UsefulAPI, URL https://loop-returns.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Loop Returns by UsefulAPI, URL https://loop-returns.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loop-returns.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loop Returns API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Loop Admin → **Returns Management → Tools & integrations → Developer Tools**, with the scopes you need (for example Returns and Orders). The key is used only to call the Loop API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which returns were opened in the last 24 hours, and which are still open?
- Show the details and notes for return 4821.
- Is order #1001 still eligible for a return?
- Flag return 4821 for review and add a note that the customer sent photos.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Loop Returns server only.

## Tools (16)

### Read only (10)

- `loopreturns_list_returns`: List returns. List returns created or updated in a time range, with state, items and totals. Defaults to the last 24 hours and to open, closed and expired returns.
- `loopreturns_get_return`: Get return details. Get one return with its items, reasons, outcomes and money fields. Pass return\_id, order\_id or order\_name (at least one).
- `loopreturns_list_return_notes`: List return notes. List the internal notes on one return.
- `loopreturns_list_shipping_notices`: List advanced shipping notices. List return packages with their tracking status in a date range (advanced shipping notice data).
- `loopreturns_list_orders`: List orders. List orders known to Loop, paginated.
- `loopreturns_get_order`: Get order. Get the details of one order by its Loop id.
- `loopreturns_check_order_return_eligibility`: Check order return eligibility. Report per-line-item return eligibility for an order by its order name, without starting a return.
- `loopreturns_list_blocklist`: List blocklist entries. List the blocklist entries that stop returns for a customer or value.
- `loopreturns_list_happy_returns_shipments`: List Happy Returns shipments. List Happy Returns drop-off shipments created in a time range, paginated (200 per page).
- `loopreturns_list_destinations`: List return destinations. List the return destinations (warehouses or addresses) set up in Loop.

### Changes data (2)

- `loopreturns_add_return_note`: Add a note to a return. WRITE: post a new internal note (max 255 characters) on a return. Staff in Loop see it.
- `loopreturns_flag_return`: Flag a return for review. WRITE: flag a return for human review. Loop then stops automated processing until a merchant reviews it in Loop Admin.

### Your UsefulAPI plan (4)

- `loopreturns_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loopreturns_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Loop Returns tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loopreturns_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Loop Returns (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loopreturns_cancel_subscription`: Cancel the paid plan. Cancel every paid Loop Returns subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loopreturns\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Loop Returns in Claude or ChatGPT?

Review returns opened in the last day. Check whether an order can still be returned. Track return packages. Read the notes on a return. Add a note or flag a return for review. See [what you can do](https://usefulapi.io/loop-returns/#uses) for the details.

### Is this an official Loop Returns product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Loop Returns. The server calls the Loop Returns API with your own Loop Returns access, so it sees only the data that your account can see.

### How do I connect Loop Returns to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Loop Returns by UsefulAPI** and the URL `https://loop-returns.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Loop Returns API key**. Then turn on **Loop Returns by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loop-returns https://loop-returns.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loop-returns/#connect).

### How do I connect Loop Returns to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Loop Returns by UsefulAPI** and the URL `https://loop-returns.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Loop Returns API key**. Then install **Loop Returns by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Loop Returns MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Loop Returns API key**. See [Before you connect](https://usefulapi.io/loop-returns/#setup) for where to find it.

### Do I put my Loop Returns key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loop Returns API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Loop Returns credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Loop Returns API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Loop Returns.

### Can the AI change my Loop Returns data?

Yes, if you approve it. 2 of the 12 Loop Returns tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loopreturns_usage_status` is free). They do not change the limits of the Loop Returns API, which still apply. Each subscription covers this Loop Returns server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loopreturns_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loopreturns_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loopreturns_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Loop Returns tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loopreturns_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Loop Returns MCP server page](https://usefulapi.io/loop-returns/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
