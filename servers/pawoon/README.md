# Pawoon MCP server

> Read outlets, products, transactions, stock cards and sales reports in Pawoon. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pawoon).

- Server URL: https://pawoon.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pawoon/

## Connect Pawoon to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pawoon by UsefulAPI, URL https://pawoon.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pawoon%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpawoon.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pawoon https://pawoon.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pawoon@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pawoon by UsefulAPI' https://pawoon.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pawoon --url https://pawoon.usefulapi.io/mcp`, then `codex mcp login pawoon`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pawoon by UsefulAPI, URL https://pawoon.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pawoon by UsefulAPI, URL https://pawoon.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pawoon.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in the Pawoon dashboard under **Integration settings** (Open API). Your client secret is used only to sign in to the Pawoon API on your behalf; it is never shown to anyone. Open API access may need a Pawoon plan that includes it.

## Example requests

- Which products sold best at our outlets this month?
- Show the payment methods report for last week and the total per method.
- Show the stock card for each product: stock in, stock out and sales.
- Which customers are in our member list, and what are their contact details?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pawoon server only.

## Tools (32)

### Read only (28)

- `pawoon_get_company`: Get company. Return the company profile, business information and notification settings.
- `pawoon_list_payment_methods`: List payment methods. List the company payment methods, including manual and integrated ones (GoPay, OVO, DANA).
- `pawoon_list_outlets`: List outlets. List the outlets with their address, tax and service settings.
- `pawoon_list_devices`: List devices. List the registered POS devices.
- `pawoon_list_users`: List users. List the staff accounts of the company.
- `pawoon_list_taxes`: List taxes. List the tax rules of the company.
- `pawoon_list_services`: List service charges. List the service charge rules of the company.
- `pawoon_list_customers`: List customers. List the customers (name, contact, member id).
- `pawoon_get_customer`: Get customer. Return one customer by id.
- `pawoon_list_products`: List products. List the products of an outlet with price, category and stock unit.
- `pawoon_get_product`: Get product. Return one product with its details.
- `pawoon_list_product_categories`: List product categories. List the product categories.
- `pawoon_list_product_variants`: List product variants. List the variants of one product (size, colour, and so on).
- `pawoon_list_modifier_groups`: List modifier groups. List the modifier groups attached to one product.
- `pawoon_list_modifiers`: List modifiers. List the modifiers of one modifier group.
- `pawoon_list_stock_cards`: List stock cards. Return the stock report per product: beginning stock, stock in, stock out and sales.
- `pawoon_list_purchase_orders`: List purchase orders. List the purchase orders.
- `pawoon_list_suppliers`: List suppliers. List the suppliers, with paging.
- `pawoon_list_promos`: List promos. List the promos of an outlet (promo type, dates), with paging.
- `pawoon_get_promo`: Get promo detail. Return the detail of one promo.
- `pawoon_list_vouchers`: List vouchers. List the vouchers of an outlet (code, type, amount, validity, quota, used).
- `pawoon_list_transactions`: List transactions. List sales transactions (receipt code, outlet, cashier, totals). The vendor documents no filters for this list.
- `pawoon_get_transaction_payments`: Get transaction payments. List the payments of one transaction.
- `pawoon_get_transaction_items`: Get transaction items. List the items of one transaction, with their modifiers.
- `pawoon_get_sales_summary`: Get sales summary. Return gross sales, discounts, refunds, net sales, taxes, services and transaction count.
- `pawoon_get_product_sales_report`: Get product sales report. Return sales per product, category and SKU.
- `pawoon_get_payment_method_report`: Get payment method report. Return the number and amount of payments per payment method.
- `pawoon_get_promo_report`: Get promo report. Return the use and amount of each promo.

### Your UsefulAPI plan (4)

- `pawoon_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pawoon_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pawoon tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pawoon_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pawoon (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pawoon_cancel_subscription`: Cancel the paid plan. Cancel every paid Pawoon subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pawoon\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pawoon in Claude or ChatGPT?

Find the best-selling products for a period. Review sales totals and payment methods. Check stock in, stock out and sales per product. Look up a customer in the member list. Review the promos and vouchers of an outlet. Trace the payments and items of one receipt. See [what you can do](https://usefulapi.io/pawoon/#uses) for the details.

### Is this an official Pawoon product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pawoon. The server calls the Pawoon API with your own Pawoon access, so it sees only the data that your account can see.

### How do I connect Pawoon to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pawoon by UsefulAPI** and the URL `https://pawoon.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **Pawoon by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pawoon https://pawoon.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pawoon/#connect).

### How do I connect Pawoon to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pawoon by UsefulAPI** and the URL `https://pawoon.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **Pawoon by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pawoon MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/pawoon/#setup) for where to find them.

### Do I put my Pawoon key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pawoon credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pawoon API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pawoon.

### Can the AI change my Pawoon data?

All 28 Pawoon tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pawoon_usage_status` is free). They do not change the limits of the Pawoon API, which still apply. Each subscription covers this Pawoon server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pawoon_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pawoon_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pawoon_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pawoon tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pawoon_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pawoon MCP server page](https://usefulapi.io/pawoon/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
