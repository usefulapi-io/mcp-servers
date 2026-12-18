# vintrace MCP server

> Read vintrace vessels, batches, work orders, lab results, stock; assign work orders, add notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by vintrace).

- Server URL: https://vintrace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vintrace/

## Connect vintrace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name vintrace by UsefulAPI, URL https://vintrace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=vintrace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvintrace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vintrace https://vintrace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vintrace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'vintrace by UsefulAPI' https://vintrace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vintrace --url https://vintrace.usefulapi.io/mcp`, then `codex mcp login vintrace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name vintrace by UsefulAPI, URL https://vintrace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name vintrace by UsefulAPI, URL https://vintrace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vintrace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **vintrace login URL** and **vintrace API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The URL is the address you log in to vintrace with, for example **https://us36.vintrace.net/yourcode/1.app** (it holds your server and customer code). A vintrace admin creates the token in vintrace under **API tokens** (permission: Local vintrace Admin); the token acts with the permissions of the user it is created for, so a dedicated user with only the access you want shared works best. The token is used only to call the vintrace API on your behalf and is never shown to anyone.

## Example requests

- Which tanks and barrels hold our 2026 Chardonnay and how much is in each?
- What work orders are scheduled for this week and who are they assigned to?
- Show the lab requests that are still waiting for results.
- List this vintage's fruit bookings and the intake weights received so far.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this vintrace server only.

## Tools (38)

### Read only (31)

- `vintrace_list_work_orders`: List work orders. List winery work orders (cellar jobs such as transfers, additions, bottling) with their jobs, assignee, status and scheduled time. Filter by scheduled time range, status and operation type. Reply: results plus next\_offset.
- `vintrace_list_wine_batches`: List wine batches. List wine batches (the named lots of wine) with volume, variety, vintage and owner. Use include=vessels,allocations to add where each batch sits. Reply: results plus next\_offset.
- `vintrace_get_vessel_details_report`: Vessel contents report. The bulk wine report: every vessel (tank, barrel, bin, press, tanker) with its contents, volume, batch, owner and winery as at a date. Use extra\_fields=composition,allocations,liveMetrics to add them. Covers every winery the token's user may access unless wineryId/wineryName narrows it.
- `vintrace_get_vessel`: Get vessel. One vessel by id: a tank, barrel, barrel group, tanker or bin, with its details, dimensions and contents.
- `vintrace_list_lab_requests`: List lab requests. The lab console: analysis tasks (samples to measure) with lab, template, vessel, batch, status and arrival. Completed tasks are left out unless status includes Completed. Reply: results plus next\_offset.
- `vintrace_list_trial_blends`: List trial blends. List trial blends (planned blend trials) with status and composition. Use composition\_summary\_by=variety,vintage to summarise. Reply: results plus next\_offset.
- `vintrace_search_transactions`: Search winemaking transactions. Winemaking operations completed in a date range (transfers, additions, blends, racking...) with the from/to vessels and before/after volumes. Defaults to today when no dates are given.
- `vintrace_list_barrel_treatments`: List barrel treatments. Barrel move shipments / barrel treatments recorded in vintrace, with barrel states and treatment types. Reply: results plus next\_offset.
- `vintrace_list_blocks`: List vineyard blocks. List vineyard blocks (grower, vineyard, region, variety). To see fruit placements for a vintage pass include=fruitPlacements together with vintage. Reply: results plus next\_offset.
- `vintrace_list_block_assessments`: List block assessments. List vineyard block assessments (vine and fruit assessments by the viticulture team). Reply: results plus next\_offset.
- `vintrace_list_bookings`: List fruit bookings. List active fruit bookings (grape deliveries planned for a vintage) for one or more wineries: grower, block, variety, expected pick time and quantity. vintage and winery\_ids are required. Reply: results plus next\_offset.
- `vintrace_list_bulk_intakes`: List bulk intakes. List bulk wine/juice intakes (wine bought or received in bulk) with batch, volume, owner and cost. Reply: results plus next\_offset.
- `vintrace_search_fruit_intakes`: Search fruit intakes. Fruit intake operations (grape deliveries weighed in at the winery): weights, grower, block, vineyard, vintage, docket numbers and metrics. Filter by vintage, grower, vineyard, block or recorded time. Page with first\_result and max\_results.
- `vintrace_list_stock_dispatches`: List stock dispatches. List stock dispatch actions (bottled goods and dry goods sent out) with routes, items and shipping information. Reply: results plus next\_offset.
- `vintrace_list_shipments`: List bulk shipments. List shipments created by Bulk Dispatch and inter-winery dispatch operations, with destination and wine details. Reply: results plus next\_offset.
- `vintrace_list_cost_transactions`: List bulk wine cost movements. Bulk wine cost movements between two times (cost of wine moved between batches and wineries), optionally for one winery or business unit. Needs the vintrace permission to view costs. Reply: results plus next\_offset.
- `vintrace_list_brand_allocations`: List brand allocations. List brand allocations of bulk wine (how much of a wine is promised to which brand), by status and vintage. Reply: results plus next\_offset.
- `vintrace_get_purchase_order`: Get purchase order. One purchase order with its lines, state and fulfilment.
- `vintrace_list_inventory`: List stock inventory. Stock on hand (bottled wine, dry goods, additives) up to a date: quantity, committed, on order and available per item, location, owner, tax class. breakout\_costing needs the view-costs permission.
- `vintrace_lookup_stock_item`: Look up stock item. Find one stock item by code (matched against the start of the code) or by id: type, unit, owner, accounts, tax class and sub-components. Give code or id.
- `vintrace_get_stock_item`: Get stock item details. One stock item by id with optional detail parts: expand=fields,distributions,notes,historyItems,rawComponents,bulkInfo.
- `vintrace_list_stock_item_notes`: List stock item notes. The notes recorded on a stock item.
- `vintrace_list_products`: List products (wines in vessels). List wine products as they sit in vessels: batch code, vessel, volume, colour, state and the latest lab metrics (TSO2, pH, Brix...). skip\_metrics=true makes it faster. barcode matches a vessel code or asset id.
- `vintrace_get_product`: Get product. One wine product by id (or by vessel barcode) with its vessel, volume and metrics.
- `vintrace_list_sales_orders`: List sales orders. List sales orders with customer, status, price list, line items, totals and invoice date. Filter by status, customer, order date range or invoice date range.
- `vintrace_get_sales_order`: Get sales order. One sales order by id, or by order code (for example VSO20): customer, items, prices, taxes and status. Give exactly one.
- `vintrace_list_parties`: List parties (customers, growers, owners). List parties: customers, growers, suppliers and owners, individuals or organisations, with address, phone and email. Filter by the start of the name and category.
- `vintrace_get_party`: Get party. One party (customer, grower, supplier, owner) by id, or by exact name. Give exactly one.
- `vintrace_get_work_order`: Get work order. One work order by id: every job with its steps, summary text, status and assignee. Find the id with vintrace\_list\_work\_orders or vintrace\_list\_work\_orders\_v6.
- `vintrace_list_work_orders_v6`: List work orders (operator view). Work orders from the operator's point of view (what is waiting for me / unassigned), with job counts, status and scheduled dates. Defaults to the last 7 days to 3 days ahead.
- `vintrace_search_items`: Search vintrace items by type. Look up names and ids of one kind of item: growers, owners, blocks, varietals, vintages, regions, programs, batches, products, tanks, barrels, bins and more. Use it to find the id or exact name another tool needs.

### Changes data (3)

- `vintrace_add_stock_item_note`: Add a note to a stock item. WRITE: adds a new note to a vintrace stock item (visible to everyone in the winery, recorded under the token's user). Adding the same note twice creates two notes.
- `vintrace_assign_work_order`: Assign a work order. WRITE: assigns a work order to the token's own vintrace user (or to assign\_operator\_id), so it shows up in that operator's list. With reassign=true it takes over a work order already assigned to someone else. Check the work order first with vintrace\_get\_work\_order.
- `vintrace_deactivate_booking`: Deactivate a fruit booking. WRITE: deactivates a fruit booking so it no longer counts as an active booking (the record is kept; it is not deleted). Use vintrace\_list\_bookings to find the booking id first.

### Your UsefulAPI plan (4)

- `vintrace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vintrace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the vintrace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vintrace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for vintrace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vintrace_cancel_subscription`: Cancel the paid plan. Cancel every paid vintrace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vintrace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with vintrace in Claude or ChatGPT?

Find which tanks and barrels hold a wine. Check the work orders for this week. Follow lab requests waiting for results. Track fruit bookings and intakes for a vintage. Check stock on hand. Assign a work order or add a stock item note. See [what you can do](https://usefulapi.io/vintrace/#uses) for the details.

### Is this an official vintrace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by vintrace. The server calls the vintrace API with your own vintrace access, so it sees only the data that your account can see.

### How do I connect vintrace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **vintrace by UsefulAPI** and the URL `https://vintrace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **vintrace login URL** and **vintrace API token**. Then turn on **vintrace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vintrace https://vintrace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vintrace/#connect).

### How do I connect vintrace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **vintrace by UsefulAPI** and the URL `https://vintrace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **vintrace login URL** and **vintrace API token**. Then install **vintrace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted vintrace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **vintrace login URL** and **vintrace API token**. See [Before you connect](https://usefulapi.io/vintrace/#setup) for where to find them.

### Do I put my vintrace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **vintrace login URL** and **vintrace API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my vintrace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the vintrace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in vintrace.

### Can the AI change my vintrace data?

Yes, if you approve it. 3 of the 34 vintrace tools can create or change data. The other 31 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vintrace_usage_status` is free). They do not change the limits of the vintrace API, which still apply. Each subscription covers this vintrace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vintrace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vintrace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vintrace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a vintrace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vintrace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [vintrace MCP server page](https://usefulapi.io/vintrace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
