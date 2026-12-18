# Loyverse MCP server

> Query Loyverse POS receipts, shifts, items, inventory and customers, and update stock and customers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Loyverse).

- Server URL: https://loyverse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loyverse/

## Connect Loyverse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Loyverse by UsefulAPI, URL https://loyverse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Loyverse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floyverse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loyverse https://loyverse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loyverse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Loyverse by UsefulAPI' https://loyverse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loyverse --url https://loyverse.usefulapi.io/mcp`, then `codex mcp login loyverse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Loyverse by UsefulAPI, URL https://loyverse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Loyverse by UsefulAPI, URL https://loyverse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loyverse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loyverse personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the Loyverse Back Office → **Integrations → Access tokens** → Add access token. Works on every Loyverse plan, including free. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What were my total sales yesterday across all stores?
- Show the first 25 stock records at my main store with current quantities.
- Show my 25 newest loyalty customers with visits, spending and points.
- Which cash register shifts opened last week, and what sales did each record?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Loyverse server only.

## Tools (34)

### Read only (22)

- `loyverse_get_merchant`: Get the merchant. Fetch the merchant account this token belongs to — business name, email, country and currency. A cheap way to confirm the token works.
- `loyverse_list_stores`: List stores. List the merchant's stores (locations) with their addresses. Store ids are what the receipt, shift and inventory filters take.
- `loyverse_list_employees`: List employees. List employees, with the stores each can access and whether they are the owner.
- `loyverse_list_receipts`: List receipts. List sales and refund receipts, newest first, with line items, payments, discounts and taxes. Filter by store, time range or receipt numbers — the core of any sales question.
- `loyverse_get_receipt`: Get one receipt. Fetch a single receipt by its receipt number (e.g. 2-1008), with line items, modifiers, discounts, taxes and payments.
- `loyverse_list_shifts`: List shifts. List cash-register shifts with their cash, gross/net sales, refunds, discounts, taxes, per-payment-type totals and pay-in/pay-out movements — the end-of-day view.
- `loyverse_list_items`: List items. List catalog items with their variants (SKU, barcode, price, cost, per-store pricing), category, taxes and modifiers.
- `loyverse_get_item`: Get one item. Fetch a single catalog item by id, with its variants.
- `loyverse_list_variants`: List item variants. List item variants — the sellable SKUs — optionally for given items or one SKU. Variant ids are what inventory levels are keyed on.
- `loyverse_list_categories`: List categories. List item categories.
- `loyverse_list_inventory`: List inventory levels. List current stock (`in_stock`) per variant per store. Filter by stores and/or variants — the answer to 'what is running low?'.
- `loyverse_list_customers`: List customers. List loyalty customers, newest first, with visits, total spent and points balance. Filter by email or ids.
- `loyverse_get_customer`: Get one customer. Fetch a single customer by id, with visits, total spent and points balance.
- `loyverse_list_payment_types`: List payment types. List the payment types (cash, card, integrated terminals…) and the stores where each is available. Receipt payments reference these ids.
- `loyverse_list_discounts`: List discounts. List configured discounts (fixed/variable percent or amount, discount-by-points) and where they apply.
- `loyverse_list_taxes`: List taxes. List taxes with their rate, whether they are INCLUDED in or ADDED to the price, and the stores they apply in.
- `loyverse_list_suppliers`: List suppliers. List suppliers with their contact details.
- `loyverse_get_shift`: Get one shift. Fetch a single cash-register shift by id, with its sales, refunds and payment totals.
- `loyverse_get_variant`: Get one item variant. Fetch a single item variant (SKU) by id, with its price, cost and per-store pricing.
- `loyverse_get_tax`: Get one tax. Fetch a single tax by id, with its rate, INCLUDED or ADDED type and stores.
- `loyverse_list_modifiers`: List modifiers. List modifiers (add-ons and options such as sizes or toppings), with their modifier options and prices.
- `loyverse_get_modifier`: Get one modifier. Fetch a single modifier by id, with its modifier options and prices.

### Changes data (8)

- `loyverse_upsert_customer`: Create or update a customer. Create a loyalty customer, or update one by passing its `id`. Loyverse does not document whether omitted fields survive an update, so on update fetch the customer first and send the full record.
- `loyverse_upsert_item`: Create or update a catalog item. Register one new item or edit the name, description, category or reference of an existing item. Use an existing item ID to update. SKU and price are available on creation. Loyverse: POST /items (requires ITEMS\_WRITE).
- `loyverse_upsert_category`: Create or update a category. Create an item category, or rename/recolor one by passing its `id`.
- `loyverse_upsert_supplier`: Create or update a supplier. Create a supplier, or update one by passing its `id`. Loyverse does not document whether omitted fields survive an update, so on update send the full record.
- `loyverse_set_inventory_levels`: Set inventory levels. Set the ABSOLUTE stock (`stock_after`) of one or more variants at given stores — e.g. after a stock count. This overwrites the current level rather than adding to it; read the current levels with loyverse\_list\_inventory first so they can be restored.
- `loyverse_upsert_discount`: Create or update a discount. WRITE: Create a discount, or update one by passing its `id`. Updates return the previous values. Ask the user before changing a discount the till applies.
- `loyverse_upsert_tax`: Create or update a tax. WRITE: Create a tax, or change one by passing its `id`. A tax changes what the till charges: without `confirm` the call only previews, and updates show current and proposed values. Ask the user before setting confirm to true.
- `loyverse_upsert_modifier`: Create or update a modifier. WRITE: Create a modifier (an add-on or option group), or update one by passing its `id`. An update never drops an existing option; updates return the previous values. Ask the user before changing a live modifier.

### Your UsefulAPI plan (4)

- `loyverse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loyverse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Loyverse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loyverse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Loyverse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loyverse_cancel_subscription`: Cancel the paid plan. Cancel every paid Loyverse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loyverse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Loyverse in Claude or ChatGPT?

Sum up sales receipts by store and period. Review the cash register shifts. Find items that are running low. Set the stock of items after a count. Look up loyalty customers or add and update one. Add or update item categories and suppliers. See [what you can do](https://usefulapi.io/loyverse/#uses) for the details.

### Is this an official Loyverse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Loyverse. The server calls the Loyverse API with your own Loyverse access, so it sees only the data that your account can see.

### How do I connect Loyverse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Loyverse by UsefulAPI** and the URL `https://loyverse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Loyverse personal access token**. Then turn on **Loyverse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loyverse https://loyverse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loyverse/#connect).

### How do I connect Loyverse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Loyverse by UsefulAPI** and the URL `https://loyverse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Loyverse personal access token**. Then install **Loyverse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Loyverse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Loyverse personal access token**. See [Before you connect](https://usefulapi.io/loyverse/#setup) for where to find it.

### Do I put my Loyverse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Loyverse personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Loyverse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Loyverse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Loyverse.

### Can the AI change my Loyverse data?

Yes, if you approve it. 8 of the 30 Loyverse tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loyverse_usage_status` is free). They do not change the limits of the Loyverse API, which still apply. Each subscription covers this Loyverse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loyverse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loyverse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loyverse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Loyverse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loyverse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Loyverse MCP server page](https://usefulapi.io/loyverse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
