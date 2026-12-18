# Inventory Planner MCP server

> Read Inventory Planner forecasts, replenishment and purchase orders; create draft purchase orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Inventory Planner).

- Server URL: https://inventory-planner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/inventory-planner/

## Connect Inventory Planner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Inventory Planner by UsefulAPI, URL https://inventory-planner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Inventory%20Planner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finventory-planner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http inventory-planner https://inventory-planner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install inventory-planner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Inventory Planner by UsefulAPI' https://inventory-planner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add inventory-planner --url https://inventory-planner.usefulapi.io/mcp`, then `codex mcp login inventory-planner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Inventory Planner by UsefulAPI, URL https://inventory-planner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Inventory Planner by UsefulAPI, URL https://inventory-planner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://inventory-planner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id** and **Inventory Planner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Inventory Planner open **Account → Settings → API** and click **Generate key** (the key works only for a user with full access to the account); the account id is shown on the same page. Your key is used only to call the Inventory Planner API on your behalf; it is never shown to anyone. This server can create draft purchase orders but never sends an order to a vendor.

## Example requests

- Which products are about to run out of stock soon?
- Show my open purchase orders and their expected dates.
- Which suppliers can I order the variant SKU TSHIRT-M from?
- Show the suppliers and ordering terms for the variant with SKU TSHIRT-M.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Inventory Planner server only.

## Tools (15)

### Read only (9)

- `inventoryplanner_list_variants`: List variants (forecast and replenishment). List product variants with Inventory Planner's computed metrics: recommended order quantity (replenishment), forecasted days to sell out (oos), forecasted lost revenue (under\_value), lead\_time and review\_period. Pass `fields` to pick the metrics you need. Documented names, also for `filters` and `sort`: id,sku,lead\_time,review\_period,replenishment,oos,under\_value (the default). Inventory Planner has ~200 more metrics but does not document their API names: a guessed name may fail the whole call (HTTP 500), so try one only when you need it. Use `filters` and `sort` for questions like "which SKUs need reordering". Removed variants are excluded unless include\_removed. Returns 10 variants per page by default: follow next\_page for more.
- `inventoryplanner_get_variant`: Get variant. One variant by its Inventory Planner id, with the metrics named in `fields` (default: id,sku,lead\_time,review\_period,replenishment,oos,under\_value).
- `inventoryplanner_list_variant_vendors`: List a variant's vendors. The vendors a variant can be ordered from, with cost\_price, landing\_cost\_price, vendor\_reference (vendor SKU), vendor\_name, vendor\_packaging (MOQ) and uom\_ordering.
- `inventoryplanner_get_variant_vendor`: Get a variant's vendor terms. One vendor's terms for a variant: cost\_price, landing\_cost\_price, vendor\_reference, vendor\_name, vendor\_packaging (MOQ), uom\_ordering. vendor\_id is the vendor name in lowercase.
- `inventoryplanner_list_purchase_orders`: List purchase orders (and transfers, assembly orders). List stock orders: purchase orders, transfers and assembly orders (the `type` field is "po"/empty, "transfer" or "assembly"). Filter with `filters`, e.g. {"status": "OPEN", "vendor": "Acme", "expected\_date\_lt": "2026-11-01"}. Default fields: id,reference,status,type,vendor,warehouse,source,created\_date,expected\_date,received\_date,currency,total,total\_ordered,total\_received. Returns 10 orders per page by default: follow next\_page for more.
- `inventoryplanner_get_purchase_order`: Get purchase order. One purchase order, transfer or assembly order by id, with its header fields (reference, status, vendor, warehouse, dates, addresses, totals, notes) and line items.
- `inventoryplanner_list_purchase_order_items`: List purchase order line items. The line items of a purchase order: variant id, sku, title, ordered quantity (replenishment), received quantity and received\_history, cost price, tax, discount and stock snapshots.
- `inventoryplanner_get_purchase_order_connections`: Get purchase order connection status. Whether and how a purchase order was saved to connected systems (ERP, accounting): per connection the status (success, error, run, queued), save\_po flag and the PO's id and reference there. Read-only.
- `inventoryplanner_get_purchase_order_stock_update`: Get purchase order stock update (preview). The stock updates a purchase order has computed: per warehouse (wh) the items with stock\_before, delta and error. for\_destination false reads the source warehouse of a transfer. Read-only: nothing is pushed.

### Changes data (2)

- `inventoryplanner_create_draft_purchase_order`: Create a draft purchase order. WRITE: create a purchase order with status "draft" in Inventory Planner (POST /api/v1/purchase-orders). A draft is only a plan inside Inventory Planner: it is NOT sent to the vendor, NOT saved to any connected system and moves no stock or money. Purchase orders only (no transfers or assembly orders). Each line item is a variant id plus the quantity to order (replenishment).
- `inventoryplanner_update_draft_purchase_order`: Edit a draft purchase order. WRITE: change the reference, expected date or notes of a purchase order that is still a draft (PATCH /api/v1/purchase-orders/{id}). The order is read first and refused unless its status is "draft". It never changes the status, sends the order, or touches line items or received quantities.

### Your UsefulAPI plan (4)

- `inventoryplanner_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `inventoryplanner_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Inventory Planner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `inventoryplanner_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Inventory Planner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `inventoryplanner_cancel_subscription`: Cancel the paid plan. Cancel every paid Inventory Planner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run inventoryplanner\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Inventory Planner in Claude or ChatGPT?

Find products that are about to run out of stock. Check which vendors a SKU can be ordered from. Review open purchase orders and expected dates. Read the line items of a purchase order. Create a draft purchase order and edit it. See [what you can do](https://usefulapi.io/inventory-planner/#uses) for the details.

### Is this an official Inventory Planner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Inventory Planner. The server calls the Inventory Planner API with your own Inventory Planner access, so it sees only the data that your account can see.

### How do I connect Inventory Planner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Inventory Planner by UsefulAPI** and the URL `https://inventory-planner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account id** and **Inventory Planner API key**. Then turn on **Inventory Planner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http inventory-planner https://inventory-planner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/inventory-planner/#connect).

### How do I connect Inventory Planner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Inventory Planner by UsefulAPI** and the URL `https://inventory-planner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account id** and **Inventory Planner API key**. Then install **Inventory Planner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Inventory Planner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account id** and **Inventory Planner API key**. See [Before you connect](https://usefulapi.io/inventory-planner/#setup) for where to find them.

### Do I put my Inventory Planner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id** and **Inventory Planner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Inventory Planner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Inventory Planner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Inventory Planner.

### Can the AI change my Inventory Planner data?

Yes, if you approve it. 2 of the 11 Inventory Planner tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`inventoryplanner_usage_status` is free). They do not change the limits of the Inventory Planner API, which still apply. Each subscription covers this Inventory Planner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `inventoryplanner_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `inventoryplanner_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `inventoryplanner_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Inventory Planner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `inventoryplanner_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Inventory Planner MCP server page](https://usefulapi.io/inventory-planner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
