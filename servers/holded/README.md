# Holded MCP server

> Read invoices, purchases, contacts, products and ledger entries in Holded. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Holded).

- Server URL: https://holded.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/holded/

## Connect Holded to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Holded by UsefulAPI, URL https://holded.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Holded%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fholded.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http holded https://holded.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install holded@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Holded by UsefulAPI' https://holded.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add holded --url https://holded.usefulapi.io/mcp`, then `codex mcp login holded`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Holded by UsefulAPI, URL https://holded.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Holded by UsefulAPI, URL https://holded.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://holded.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Holded API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Holded → **Settings → API** → Generate new key. The key must include the **account:info.read** scope, which the connection check uses. Your key is used only to call the Holded API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are still unpaid, and which are overdue?
- Show me the purchases from supplier X this quarter.
- Which products match the name 'Widget'?
- List the ledger entries for account 70500001 in March.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Holded server only.

## Tools (24)

### Read only (19)

- `holded_get_account`: Get account information. Get basic information about the Holded account the key belongs to. Scope: account:info.read.
- `holded_list_invoices`: List invoices. List sales invoices with payment summary fields (payments\_total, payments\_pending). Cursor-paginated. Scope: sales:invoices.read.
- `holded_get_invoice`: Get an invoice. Get one sales invoice by id. Scope: sales:invoices.read.
- `holded_list_estimates`: List estimates. List estimates (quotes), with optional filters. Cursor-paginated. Scope: sales:estimates.read.
- `holded_list_sales_orders`: List sales orders. List sales orders. Cursor-paginated. Scope: inventory:sales-orders.read.
- `holded_list_purchases`: List purchases. List purchase invoices (bills from suppliers). Cursor-paginated. Scope: accounting:purchases.read.
- `holded_list_purchase_orders`: List purchase orders. List purchase orders, with optional filters. Cursor-paginated. Scope: inventory:purchase-orders.read.
- `holded_list_contacts`: List contacts. List customers and suppliers, with optional filters. Cursor-paginated. Scope: contacts:contacts.read.
- `holded_get_contact`: Get a contact. Get one contact with its details. Scope: contacts:contacts.read.
- `holded_list_products`: List products. List products in the catalog, optionally by name. Cursor-paginated. Scope: inventory:products.read.
- `holded_get_product`: Get a product. Get one product by id. Scope: inventory:products.read.
- `holded_list_warehouses`: List warehouses. List all warehouses (stock locations). Scope: inventory:warehouses.read.
- `holded_list_bank_accounts`: List bank accounts. List bank accounts (treasury). Cursor-paginated. Scope: accounting:banks.read.
- `holded_list_ledger_entries`: List ledger entries. List daily-ledger entries in a date range (start\_date and end\_date are required). Cursor-paginated. Scope: accounting:daily-ledger.read.
- `holded_list_chart_of_accounts`: List chart of accounts. List accounting accounts (the chart of accounts), optionally with activity in a date range. Scope: accounting:chart-of-accounts.read.
- `holded_list_taxes`: List taxes. List the tax rates configured in the account. Scope: accounting:taxes.read.
- `holded_list_projects`: List projects. List projects, optionally filtered by status or text. Cursor-paginated. Scope: projects:projects.read.
- `holded_list_tasks`: List tasks. List project tasks, optionally filtered by project, status or text. Cursor-paginated. Scope: projects:projects.read.
- `holded_list_employees`: List employees. List employees, optionally filtered by search text. Cursor-paginated. Scope: team:employees.read.

### Changes data (1)

- `holded_create_contact`: Create a contact. WRITE: create a customer, supplier, lead or other contact. Ask the user before calling it. Check holded\_list\_contacts for the same VAT number or email first, because a retry creates a second contact. This tool sets only the fields listed here: no shipping addresses, defaults, notes, custom fields or bank details. Scope: contacts:contacts.write.

### Your UsefulAPI plan (4)

- `holded_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `holded_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Holded tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `holded_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Holded (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `holded_cancel_subscription`: Cancel the paid plan. Cancel every paid Holded subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run holded\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Holded in Claude or ChatGPT?

Review unpaid and overdue invoices. Review purchases and supplier contacts. Check products and stock locations. Pull ledger entries for a period. Follow quotes, sales orders and project tasks. See [what you can do](https://usefulapi.io/holded/#uses) for the details.

### Is this an official Holded product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Holded. The server calls the Holded API with your own Holded access, so it sees only the data that your account can see.

### How do I connect Holded to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Holded by UsefulAPI** and the URL `https://holded.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Holded API key**. Then turn on **Holded by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http holded https://holded.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/holded/#connect).

### How do I connect Holded to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Holded by UsefulAPI** and the URL `https://holded.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Holded API key**. Then install **Holded by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Holded MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Holded API key**. See [Before you connect](https://usefulapi.io/holded/#setup) for where to find it.

### Do I put my Holded key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Holded API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Holded credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Holded API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Holded.

### Can the AI change my Holded data?

Yes, if you approve it. 1 of the 20 Holded tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`holded_usage_status` is free). They do not change the limits of the Holded API, which still apply. Each subscription covers this Holded server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `holded_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `holded_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `holded_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Holded tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `holded_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Holded MCP server page](https://usefulapi.io/holded/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
