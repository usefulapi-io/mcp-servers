# BoxHero MCP server

> Read stock and orders, create or update items, and record stock moves in BoxHero. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BoxHero).

- Server URL: https://boxhero.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/boxhero/

## Connect BoxHero to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BoxHero by UsefulAPI, URL https://boxhero.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BoxHero%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fboxhero.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http boxhero https://boxhero.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install boxhero@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BoxHero by UsefulAPI' https://boxhero.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add boxhero --url https://boxhero.usefulapi.io/mcp`, then `codex mcp login boxhero`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BoxHero by UsefulAPI, URL https://boxhero.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BoxHero by UsefulAPI, URL https://boxhero.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://boxhero.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BoxHero API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in BoxHero under **Settings → Integrations** (an admin task). A token is tied to one team and gives full access to that team's data; delete it there to disconnect. Your token is used only to call the BoxHero API on your behalf; it is never shown to anyone.

## Example requests

- Which items have less than 10 units left in my main warehouse?
- Show the last 20 stock-out transactions and who the customers were.
- Record a stock-in of 40 units of SKU-1042 at the Berlin location from supplier Acme.
- List the open purchase orders and what is still to be received.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BoxHero server only.

## Tools (28)

### Read only (16)

- `boxhero_get_team`: Get team. The BoxHero team this API token belongs to: id, name, currency (code, symbol, price decimals), memo and mode. The API needs the team in LOCATION mode (mode 2) for items, locations, transactions and orders.
- `boxhero_list_members`: List team members. List the active team members (id, name, role admin/member/viewer). Use the ids to filter orders by creator.
- `boxhero_list_items`: List items. List inventory items with SKU, barcode, cost, price, custom attributes, total quantity and the per-location stock breakdown. Pass location\_ids to limit the quantities (and the list) to items with stock at those locations; item\_ids to fetch specific items. Cursor-paged by id; pass next\_cursor to continue. Low-stock checks: compare quantity with the item's 'Minimum Stock' style attribute.
- `boxhero_get_item`: Get item. One item by id, with its attributes, total quantity and stock per location.
- `boxhero_get_item_by_sku`: Get item by SKU. Look up one item by its SKU (case-insensitive) and return the same payload as boxhero\_get\_item. No item with that SKU returns { found: false } (not an error).
- `boxhero_list_item_attributes`: List item attributes. List the custom attribute specs defined for items (id, attr\_name, attr\_type text/date/number/barcode, rank). The ids are used when creating or updating items. File-type attributes are not included.
- `boxhero_list_locations`: List locations. List the active storage locations (warehouses, stores...) with id, name, memo and total quantity stored. Location ids are needed for stock transactions.
- `boxhero_get_location`: Get location. One location by id.
- `boxhero_list_partners`: List partners. List business partners: suppliers (type 0, used on Stock In) and customers (type 1, used on Stock Out) with contact details. Cursor-paged by id.
- `boxhero_get_partner`: Get partner. One partner (supplier or customer) by id.
- `boxhero_list_transactions`: List stock transactions. List stock transactions (Stock In, Stock Out, Move, Adjust), newest first, as summaries: type, locations, partner, memo, time, creator, item count, total quantity and revision. Use boxhero\_get\_transaction for the line items and new stock levels. Filter by type. Cursor-paged; pass next\_cursor to continue.
- `boxhero_get_transaction`: Get stock transaction. One stock transaction by id with all its lines; pass revision for an earlier version of it.
- `boxhero_list_purchase_orders`: List purchase orders. List purchase orders (stock you ordered from suppliers), newest first: order number, status, supplier, totals, estimated date. Line items and fulfillment progress come from boxhero\_get\_purchase\_order. Cursor-paged.
- `boxhero_get_purchase_order`: Get purchase order. One purchase order by id with every line (item, price, quantity, tax, discount), additional costs, tags, custom fields and fulfillment progress.
- `boxhero_list_sales_orders`: List sales orders. List sales orders (stock you sold to customers), newest first: order number, status, customer, totals, estimated date. Line items, returns and fulfillment progress come from boxhero\_get\_sales\_order. Cursor-paged.
- `boxhero_get_sales_order`: Get sales order. One sales order by id with every line (item, price, quantity, returned quantity), additional costs, tags, custom fields and fulfillment progress.

### Changes data (8)

- `boxhero_create_item`: Create item. WRITE: create a new inventory item. Optionally seed initial stock with quantity (and location\_id when the team has more than one active location; with one location it is used automatically). Without quantity the item starts at zero everywhere. The SKU must be unique in the team (a random one is generated when omitted). Initial stock is applied in a second step, so on a partial failure the item may exist without stock.
- `boxhero_update_item`: Update item. WRITE: change an item's name, SKU, barcode, photo, cost, price or custom attributes. Only the fields you pass change (an attribute with value null is removed; photo\_url '' clears the photo). Stock levels are NOT changed here: use boxhero\_record\_stock\_transaction.
- `boxhero_create_location`: Create location. WRITE: create a storage location. The name must be unique in the team; the plan's location limit applies (HTTP 402 when over it).
- `boxhero_update_location`: Update location. WRITE: rename a location or change its memo (memo '' clears it). Only the fields you pass change.
- `boxhero_create_partner`: Create partner. WRITE: add a supplier (type 0) or customer (type 1) to BoxHero. It only stores contact details; BoxHero does not contact the partner. The plan's partner limit applies (HTTP 402).
- `boxhero_update_partner`: Update partner. WRITE: change a partner's name or contact details. The name is required by BoxHero (pass the current one to keep it); the other fields change only when passed. A partner's type cannot be changed.
- `boxhero_record_stock_transaction`: Record stock transaction. WRITE: record a stock movement that CHANGES stock levels. type 'in' adds stock at to\_location\_id (optional supplier partner\_id), 'out' removes stock at to\_location\_id (optional customer partner\_id; stock may go negative), 'move' transfers from from\_location\_id to to\_location\_id, 'adjust' applies a signed RELATIVE correction at to\_location\_id (quantity 50 adds 50, -3 removes 3; it is not a target level). For in/out/move give each line a positive quantity (the tool applies the sign); for adjust it is signed and non-zero. Each line names an item by item\_id or item\_sku. to\_location\_id may be omitted only when the team has exactly one active location. Repeating the call records the movement again. Use boxhero\_update\_stock\_transaction to correct an existing transaction.
- `boxhero_update_stock_transaction`: Update stock transaction. WRITE: correct an existing stock transaction. Read the latest revision with boxhero\_get\_transaction. Omitted fields stay as they are; passing items replaces all lines and may recalculate stock. Preview with confirm=false and ask the user before sending the same changes and revision with confirm=true. If the revision is stale, fetch the transaction again and get fresh confirmation.

### Your UsefulAPI plan (4)

- `boxhero_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `boxhero_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BoxHero tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `boxhero_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BoxHero (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `boxhero_cancel_subscription`: Cancel the paid plan. Cancel every paid BoxHero subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run boxhero\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BoxHero in Claude or ChatGPT?

Find items that are running low. Review the latest stock-outs and their customers. Record a stock-in from a supplier. Check what is still to be received on purchase orders. Add a new item with its opening stock. See [what you can do](https://usefulapi.io/boxhero/#uses) for the details.

### Is this an official BoxHero product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BoxHero. The server calls the BoxHero API with your own BoxHero access, so it sees only the data that your account can see.

### How do I connect BoxHero to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BoxHero by UsefulAPI** and the URL `https://boxhero.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BoxHero API token**. Then turn on **BoxHero by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http boxhero https://boxhero.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/boxhero/#connect).

### How do I connect BoxHero to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BoxHero by UsefulAPI** and the URL `https://boxhero.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BoxHero API token**. Then install **BoxHero by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BoxHero MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BoxHero API token**. See [Before you connect](https://usefulapi.io/boxhero/#setup) for where to find it.

### Do I put my BoxHero key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BoxHero API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BoxHero credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BoxHero API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BoxHero.

### Can the AI change my BoxHero data?

Yes, if you approve it. 8 of the 24 BoxHero tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`boxhero_usage_status` is free). They do not change the limits of the BoxHero API, which still apply. Each subscription covers this BoxHero server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `boxhero_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `boxhero_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `boxhero_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BoxHero tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `boxhero_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BoxHero MCP server page](https://usefulapi.io/boxhero/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
