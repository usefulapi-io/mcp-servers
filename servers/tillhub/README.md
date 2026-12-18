# Tillhub MCP server

> Read Tillhub products, stock, transactions, customers and retail reports from your AI assistant. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tillhub).

- Server URL: https://tillhub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tillhub/

## Connect Tillhub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tillhub by UsefulAPI, URL https://tillhub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tillhub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftillhub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tillhub https://tillhub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tillhub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tillhub by UsefulAPI' https://tillhub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tillhub --url https://tillhub.usefulapi.io/mcp`, then `codex mcp login tillhub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tillhub by UsefulAPI, URL https://tillhub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tillhub by UsefulAPI, URL https://tillhub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tillhub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tillhub account ID** and **Tillhub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Tillhub Dashboard open **Account & Settings → General → Users → API**: create an API key (an account admin can issue one). The account ID is the ID of your Tillhub account, shown with the key. Use a dedicated API key and revoke it in Tillhub to stop vendor access. Retail and customer records you request pass to your chosen AI client and its LLM provider. Tools only read data. Billing follows the Tillhub user ID returned by authentication; another user’s key may have a different billing identity. Tillhub also applies a shared-IP request limit, which may temporarily affect this connection.

## Example requests

- What was my revenue yesterday, per branch?
- Show the ten best-selling products this month.
- Which products are low on stock at my main branch?
- Find the customer with the email anna@example.com and list her last purchases.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Tillhub account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Tillhub account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Tillhub account, 1,000,000 tool calls / month

Each paid plan covers this Tillhub server only.

## Tools (31)

### Read only (27)

- `tillhub_get_account`: Get API user and account. The Tillhub user behind the API key: role, scopes, account id and name (no credentials).
- `tillhub_list_products`: List products. List products (articles, variants, vouchers) with name, number, barcode, prices, taxes and product group. Filter by type, group, tag, barcode or custom id (barcode and custom\_id are fast exact lookups and ignore the other filters). Page with next\_query.
- `tillhub_search_products`: Search products. Fuzzy search products by name and description (max 20 hits per page, with relevance score).
- `tillhub_get_product`: Get product. One product by id, optionally with the stock and prices of one branch.
- `tillhub_list_product_groups`: List product groups. List product groups (categories) with id and name.
- `tillhub_list_tags`: List tags. List product tags.
- `tillhub_list_transactions`: List transactions. List sales and other register transactions (type, date, branch, register, staff, customer, amounts, payments, cart items). Always pass a date range for busy shops. Page with next\_query.
- `tillhub_get_transaction`: Get transaction. One transaction by id with its full cart, payments and taxes.
- `tillhub_transactions_report`: Transactions report. Detailed transactions report for a period, filterable by branch, register, staff, customer, type and currency.
- `tillhub_list_receipts`: List receipts. List receipts (printed or digital) of the account. Page with next\_query.
- `tillhub_revenue_sum`: Revenue total for a period. Total revenue between two points in time, optionally for one branch number.
- `tillhub_sales_aggregate`: Sales per hour or day. Sales and revenue aggregated per hour or per day between two points in time.
- `tillhub_top_products`: Top products. Best-selling products in a period, optionally for one branch number.
- `tillhub_list_balances`: List cash-register balances. List cash-register closings (balances / Z-reports) with totals per register and day. Filter by branch, register or staff. Page with next\_query.
- `tillhub_list_customers`: List customers. List customers with name, company, email, phone numbers and addresses. Filter by text, name, email, company or customer number. Page with next\_query.
- `tillhub_search_customers`: Search customers. Fuzzy search customers by name, email and description (max 100 hits, with relevance score).
- `tillhub_get_customer`: Get customer. One customer by id.
- `tillhub_list_branches`: List branches. List branches (shops) with number, name and address. Use the ids to filter transactions, stock and prices. Page with next\_query.
- `tillhub_list_registers`: List registers. List cash registers with number, name and branch.
- `tillhub_list_staff`: List staff. List staff members (cashiers) with name, number and branch. PINs and passwords are never returned.
- `tillhub_list_payment_options`: List payment options. List payment options (cash, card, voucher, ...) configured for the account.
- `tillhub_list_taxes`: List taxes. List tax (VAT) references with rates.
- `tillhub_list_discounts`: List discounts. List configured discounts.
- `tillhub_list_stock`: List stock levels. Current stock per product and location. Filter by location (branch/warehouse id) or product id.
- `tillhub_list_stock_locations`: List stock locations. List stock locations (branches and warehouses) with their ids.
- `tillhub_list_stock_book`: List stock movements. Stock book: every stock movement (sale, delivery, correction, transfer) with product, location, quantity and date. Filter by product, location, period or text. Page with next\_query.
- `tillhub_list_orders`: List orders. List incoming or outgoing orders (goods orders between locations/suppliers). Page with next\_query.

### Your UsefulAPI plan (4)

- `tillhub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tillhub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tillhub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tillhub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tillhub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tillhub_cancel_subscription`: Cancel the paid plan. Cancel every paid Tillhub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tillhub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tillhub in Claude or ChatGPT?

Review sales across branches. Find best-selling products. Check stock and recent movements. Find a customer record. Inspect cash-register closings. See [what you can do](https://usefulapi.io/tillhub/#uses) for the details.

### Is this an official Tillhub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tillhub. The server calls the Tillhub API with your own Tillhub access, so it sees only the data that your account can see.

### How do I connect Tillhub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tillhub by UsefulAPI** and the URL `https://tillhub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tillhub account ID** and **Tillhub API key**. Then turn on **Tillhub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tillhub https://tillhub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tillhub/#connect).

### How do I connect Tillhub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tillhub by UsefulAPI** and the URL `https://tillhub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tillhub account ID** and **Tillhub API key**. Then install **Tillhub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tillhub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tillhub account ID** and **Tillhub API key**. See [Before you connect](https://usefulapi.io/tillhub/#setup) for where to find them.

### Do I put my Tillhub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tillhub account ID** and **Tillhub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tillhub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tillhub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tillhub.

### Can the AI change my Tillhub data?

All 27 Tillhub tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tillhub_usage_status` is free). They do not change the limits of the Tillhub API, which still apply. Each subscription covers this Tillhub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tillhub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tillhub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tillhub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tillhub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tillhub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tillhub MCP server page](https://usefulapi.io/tillhub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
