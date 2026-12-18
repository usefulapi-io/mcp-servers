# Fature.al MCP server

> Read invoices, clients, products, and sales summaries in Fature.al. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fature.al).

- Server URL: https://fature-al.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fature-al/

## Connect Fature.al to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fature.al by UsefulAPI, URL https://fature-al.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fature.al%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffature-al.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fature-al https://fature-al.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fature-al@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fature.al by UsefulAPI' https://fature-al.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fature-al --url https://fature-al.usefulapi.io/mcp`, then `codex mcp login fature-al`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fature.al by UsefulAPI, URL https://fature-al.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fature.al by UsefulAPI, URL https://fature-al.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fature-al.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fature.al API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Fature.al under **Settings → API tokens**. The token belongs to a user and grants access to that account. Commercial API integrations require a paid PRO account with the relevant modules, unless the customer has a separate agreement with Fature.al.

## Example requests

- Which invoices were issued this month?
- Find the invoice for this customer and show its line items.
- Summarize sales from the first quarter by day and VAT rate.
- Find the product with this name in my catalog.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fature.al server only.

## Tools (10)

### Read only (6)

- `fatureal_get_account`: Get account context. Read the business, business unit, fiscal device, permissions, and subscription modules associated with this API token.
- `fatureal_list_invoices`: List invoices. List recent invoices with buyer, totals, payment, type, and fiscal identifiers. Results are newest first; pagination has no total, so request later pages with offset.
- `fatureal_get_invoice`: Get invoice details. Read one invoice by its Fature.al id, including line items and fiscal codes. A missing or foreign invoice is returned as data.invoice=null.
- `fatureal_list_clients`: List clients. Search and page through the account's clients. The query searches names, tax and identity numbers, addresses, email, phone, and client number.
- `fatureal_list_products`: List products and services. Search the account's active products and services. The API returns data as a plain list with pagination beside it. A page size of 100 is used by default so offset always applies.
- `fatureal_sales_summary`: Get sales summary. Retrieve Fature.al's own sales summary for a date range, including totals and breakdowns by payment method, invoice type, VAT rate, and day. Results follow the token user's report permissions; an operator sees only their own invoices. This is the vendor report endpoint GET /reports/sales-summary.

### Your UsefulAPI plan (4)

- `fatureal_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fatureal_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fature.al tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fatureal_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fature.al (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fatureal_cancel_subscription`: Cancel the paid plan. Cancel every paid Fature.al subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fatureal\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fature.al in Claude or ChatGPT?

Review invoices and line items. Search clients and products. Summarize sales over a date range. Check account and fiscal context. See [what you can do](https://usefulapi.io/fature-al/#uses) for the details.

### Is this an official Fature.al product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fature.al. The server calls the Fature.al API with your own Fature.al access, so it sees only the data that your account can see.

### How do I connect Fature.al to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fature.al by UsefulAPI** and the URL `https://fature-al.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fature.al API token**. Then turn on **Fature.al by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fature-al https://fature-al.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fature-al/#connect).

### How do I connect Fature.al to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fature.al by UsefulAPI** and the URL `https://fature-al.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fature.al API token**. Then install **Fature.al by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fature.al MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fature.al API token**. See [Before you connect](https://usefulapi.io/fature-al/#setup) for where to find it.

### Do I put my Fature.al key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fature.al API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fature.al credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fature.al API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fature.al.

### Can the AI change my Fature.al data?

All 6 Fature.al tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fatureal_usage_status` is free). They do not change the limits of the Fature.al API, which still apply. Each subscription covers this Fature.al server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fatureal_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fatureal_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fatureal_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fature.al tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fatureal_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fature.al MCP server page](https://usefulapi.io/fature-al/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
