# Smaregi MCP server

> Read Smaregi stores, products, customers, stock and transactions; manage customers, products, stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smaregi).

- Server URL: https://smaregi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smaregi/

## Connect Smaregi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smaregi by UsefulAPI, URL https://smaregi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smaregi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmaregi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smaregi https://smaregi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smaregi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smaregi by UsefulAPI' https://smaregi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smaregi --url https://smaregi.usefulapi.io/mcp`, then `codex mcp login smaregi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smaregi by UsefulAPI, URL https://smaregi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smaregi by UsefulAPI, URL https://smaregi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smaregi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Contract ID**, **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

As the contract administrator (Premium plan or above), open Smaregi **My Page → Settings → Platform API settings**, switch the Platform API on for your own contract and tick the scopes you want to allow (read access to stores, products, customers, transactions, stock and staff; write access to products, customers and stock if you want changes). Copy the **client ID** and **client secret** and your **contract ID**. The credentials are used only to get access tokens and call the Smaregi API on your behalf; they are never shown to anyone. Customers and transactions contain your shoppers' personal data.

## Example requests

- Show yesterday's sales transactions of my Tokyo store.
- Which products are low on stock in store 2?
- Change the price of product 1042 to 1,980 yen.
- Add a new member: Hanako Sato, hanako@example.com.
- List my stores and their staff.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Smaregi server only.

## Tools (24)

### Read only (14)

- `smaregi_list_stores`: List stores. List the stores (shops) of the Smaregi contract: id, code, name, address, phone. Use the ids to filter stock and transactions.
- `smaregi_get_store`: Get store. One store by id.
- `smaregi_list_staffs`: List staff. List staff members: id, code, name, role, e-mail. Passwords are never returned.
- `smaregi_get_staff`: Get staff member. One staff member by id.
- `smaregi_list_categories`: List categories. List product categories (departments): id, code, name, parent, level. Use the ids when creating or filtering products.
- `smaregi_get_category`: Get category. One product category by id.
- `smaregi_list_products`: List products. List products with id, category, code, name, price, cost and update time. Filter by category, code, group code, display flag or update time (a 31-day maximum range).
- `smaregi_get_product`: Get product. One product by id, optionally with store prices, bundled items, store assignments, reserved stock, attribute items and order settings.
- `smaregi_list_customers`: List customers. List customers (members): id, code, number, name, phone, e-mail, address. Smaregi cannot search by name, phone or e-mail: filter by customer code, member number, id range or update time, or page through. Contains shoppers' personal data.
- `smaregi_get_customer`: Get customer. One customer by id, optionally with the contract's custom fields. Contains personal data.
- `smaregi_list_stock`: List stock levels. List stock levels per store and product (stockAmount, reserved amount). Filter by store or product. Smaregi only lists a product once its quantity has changed at least once. An update-time filter needs both bounds (31 days at most).
- `smaregi_list_stock_changes`: List stock history. The stock change history of one product in one store: date, amount, division (sale, purchase, transfer, adjustment...).
- `smaregi_list_transactions`: List transactions. List sales transactions (receipts) in a time window of at most 31 days: id, date-time, division (1 = normal sale, 2 = deposit, 3 = withdrawal...), store, terminal, customer, totals. Optionally with the line items (limit 100 then). Contains shoppers' personal data.
- `smaregi_get_transaction`: Get transaction. One transaction (receipt) by its transaction id (transactionHeadId), optionally with line items, discounts and payments. Contains personal data.

### Changes data (6)

- `smaregi_create_customer`: Create customer. WRITE: create a customer (member). customerCode, firstName and lastName are required; the contract's own required-column settings may demand more. Not idempotent: calling twice with a different code creates two customers.
- `smaregi_update_customer`: Update customer. WRITE: change fields of one customer (only the fields you pass are changed). Overwrites the old values.
- `smaregi_create_product`: Create product. WRITE: create a product. categoryId, productName and price are required. Not idempotent.
- `smaregi_update_product`: Update product. WRITE: change fields of one product (only the fields you pass are changed), for example its price or name. Overwrites the old values.
- `smaregi_set_stock`: Set stock level. WRITE: set the absolute stock quantity of one product in one store, replacing the current quantity. Use smaregi\_adjust\_stock for a relative change.
- `smaregi_adjust_stock`: Adjust stock level. WRITE: add (positive) or subtract (negative) a quantity to the stock of one product in one store. Not idempotent: a repeat applies the change again.

### Your UsefulAPI plan (4)

- `smaregi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smaregi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smaregi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smaregi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smaregi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smaregi_cancel_subscription`: Cancel the paid plan. Cancel every paid Smaregi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smaregi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smaregi in Claude or ChatGPT?

Review a store's sales transactions for a day. Find products that are low on stock. Check the stock history of a product. Add a product or update its details. Set or adjust the stock of a product in a store. Add or update a customer (member). See [what you can do](https://usefulapi.io/smaregi/#uses) for the details.

### Is this an official Smaregi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smaregi. The server calls the Smaregi API with your own Smaregi access, so it sees only the data that your account can see.

### How do I connect Smaregi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smaregi by UsefulAPI** and the URL `https://smaregi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Contract ID**, **Client ID**, **Client secret** and **Environment**. Then turn on **Smaregi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smaregi https://smaregi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smaregi/#connect).

### How do I connect Smaregi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smaregi by UsefulAPI** and the URL `https://smaregi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Contract ID**, **Client ID**, **Client secret** and **Environment**. Then install **Smaregi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smaregi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Contract ID**, **Client ID**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/smaregi/#setup) for where to find them.

### Do I put my Smaregi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Contract ID**, **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smaregi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smaregi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smaregi.

### Can the AI change my Smaregi data?

Yes, if you approve it. 6 of the 20 Smaregi tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smaregi_usage_status` is free). They do not change the limits of the Smaregi API, which still apply. Each subscription covers this Smaregi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smaregi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smaregi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smaregi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smaregi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smaregi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smaregi MCP server page](https://usefulapi.io/smaregi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
