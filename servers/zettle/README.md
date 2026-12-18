# Zettle MCP server

> Read sales, products, stock, balance and payouts; create products in Zettle. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zettle).

- Server URL: https://zettle.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zettle/

## Connect Zettle to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zettle by UsefulAPI, URL https://zettle.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zettle%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzettle.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zettle https://zettle.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zettle@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zettle by UsefulAPI' https://zettle.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zettle --url https://zettle.usefulapi.io/mcp`, then `codex mcp login zettle`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zettle by UsefulAPI, URL https://zettle.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zettle by UsefulAPI, URL https://zettle.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zettle.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Zettle account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your sales, products, stock and balance, and can create products when you ask it to. Only the Zettle account owner can approve access. You can disconnect it any time in Zettle.

## Example requests

- What did my shop sell yesterday, and how much was refunded?
- Which products are running low on stock in my store?
- How much is in my Zettle account and when is the next payout?
- Add a product called Oat Latte, 45 SEK, 12% VAT, to my product library.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zettle server only.

## Tools (18)

### Read only (13)

- `zettle_get_account`: Get account. The Zettle user and organization this API key belongs to (uuid, organizationUuid). GET oauth.zettle.com/users/self.
- `zettle_list_purchases`: List purchases. List POS purchases (sales and refunds) with amount, currency, timestamp, products, discounts, payments, refund info and the cashier. Needs READ:PURCHASE. Amounts are in the smallest currency unit. Default window is the last 3 years. Page with next\_page\_hash (pass it back as last\_purchase\_hash with the same other arguments).
- `zettle_get_purchase`: Get purchase. One purchase (sale or refund) in full by its purchase UUID (the purchaseUUID1 field of zettle\_list\_purchases; the older short purchaseUUID is deprecated and not accepted): line items, VAT, payments, refund links. Needs READ:PURCHASE.
- `zettle_list_products`: List products. List the products in the POS product library with variants (SKU, barcode, price, cost price, VAT), category, online status and ETag. Zettle returns the whole library at once; this tool slices it with limit/offset and filters by name. Needs READ:PRODUCT. Prices are in the smallest currency unit.
- `zettle_get_product`: Get product. One product by UUID with all variants, prices, VAT, category, images and online-store data. Needs READ:PRODUCT.
- `zettle_list_categories`: List categories. List the product categories (uuid, name). Needs READ:PRODUCT.
- `zettle_get_library`: Get product library with discounts. The product library together with its discounts (name, amount or percentage), paginated. Returns products, discounts and next\_offset (pass it back as offset). Needs READ:PRODUCT.
- `zettle_list_inventories`: List inventories (stock locations). List the stock locations (inventories): inventoryUuid, name, type (STORE, SOLD, SUPPLIER, BIN) and which is the default. Use the STORE inventoryUuid with zettle\_get\_stock. Needs READ:PRODUCT.
- `zettle_get_stock`: Get stock balances. Stock balances per product variant (balance, low-stock level and alert, last update). With inventory\_uuid: that STORE inventory only; without: all stores. Only products with inventory tracking enabled appear. Needs READ:PRODUCT. Page with next\_cursor.
- `zettle_get_stock_for_products`: Get stock for products. Stock balances of a few specific products in one inventory (read-only lookup, nothing is changed). Needs READ:PRODUCT. Page with next\_cursor (send the same product\_uuids again). POST /v3/stock/{inventoryUuid}/products with the product UUIDs.
- `zettle_get_account_balance`: Get account balance. The merchant's Zettle account balance (totalBalance in the smallest currency unit, currencyId). LIQUID = money available for payout; PRELIMINARY = payments not yet settled. Optional point in time. Needs READ:FINANCE.
- `zettle_list_account_transactions`: List account transactions. Transactions (payments, fees, payouts, adjustments) in the LIQUID or PRELIMINARY account between start and end (end exclusive), with timestamp, amount (smallest currency unit, can be negative), type and originating transaction UUID. Needs READ:FINANCE. Page with next\_offset.
- `zettle_get_payout_info`: Get payout info. Payout information of the LIQUID account: totalBalance, currencyId, nextPayoutAmount, discountRemaining and payout periodicity. Needs READ:FINANCE.

### Changes data (1)

- `zettle_create_product`: Create product. WRITE: add a new product to the Zettle product library (it appears in the POS and, if enabled, the online store). Not idempotent: calling twice creates two products. Needs READ:PRODUCT and WRITE:PRODUCT. vat\_percentage must be one of the VAT rates enabled in the merchant's Zettle settings. Prices are in the smallest currency unit.

### Your UsefulAPI plan (4)

- `zettle_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zettle_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zettle tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zettle_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zettle (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zettle_cancel_subscription`: Cancel the paid plan. Cancel every paid Zettle subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zettle\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zettle in Claude or ChatGPT?

Review yesterday's sales and refunds. Find products that run low on stock. Check the balance and the next payout. Review the product library, categories and discounts. Add a new product to the library. See [what you can do](https://usefulapi.io/zettle/#uses) for the details.

### Is this an official Zettle product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zettle. The server calls the Zettle API with your own Zettle access, so it sees only the data that your account can see.

### How do I connect Zettle to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zettle by UsefulAPI** and the URL `https://zettle.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Zettle** login page: sign in and approve the access. Then turn on **Zettle by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zettle https://zettle.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zettle/#connect).

### How do I connect Zettle to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zettle by UsefulAPI** and the URL `https://zettle.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Zettle** login page: sign in and approve the access. Then install **Zettle by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zettle MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Zettle account. You sign in to Zettle and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Zettle account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zettle credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zettle API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Zettle at any time.

### Can the AI change my Zettle data?

Yes, if you approve it. 1 of the 14 Zettle tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zettle_usage_status` is free). They do not change the limits of the Zettle API, which still apply. Each subscription covers this Zettle server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zettle_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zettle_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zettle_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zettle tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zettle_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zettle MCP server page](https://usefulapi.io/zettle/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
