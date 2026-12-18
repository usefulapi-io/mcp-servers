# EZRentOut MCP server

> Rental orders, assets, customers, inventory and work orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EZRentOut).

- Server URL: https://ezrentout.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ezrentout/

## Connect EZRentOut to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EZRentOut by UsefulAPI, URL https://ezrentout.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EZRentOut%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fezrentout.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ezrentout https://ezrentout.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ezrentout@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EZRentOut by UsefulAPI' https://ezrentout.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ezrentout --url https://ezrentout.usefulapi.io/mcp`, then `codex mcp login ezrentout`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EZRentOut by UsefulAPI, URL https://ezrentout.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EZRentOut by UsefulAPI, URL https://ezrentout.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ezrentout.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EZRentOut subdomain** and **EZRentOut access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.ezrentout.com** in the address you sign in at. The token comes from EZRentOut → **Settings**: the account owner enables API access (for paying accounts) and generates the access token. Your token must permit listing saved custom reports; login checks report metadata only, without exporting a report. Requested rental, asset, customer and report data passes to your chosen AI client and its LLM provider. When requested, tools create customers and orders, book/rent out/return orders, add assets or charges, record payments, add comments, and manage work orders. Recorded payments do not charge cards. Booking, rent-out and return may email customers according to your account settings. Regenerate the token in EZRentOut to stop vendor access. Billing is per company token; rotating it starts a new usage and billing identity.

## Example requests

- Which rental assets are overdue right now, and who has them?
- Show every order that is currently rented out.
- Which assets are available next week?
- Create a customer for Maria Lopez and start a draft order with asset 14.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company API token, 1,000,000 tool calls / month

Each paid plan covers this EZRentOut server only.

## Tools (63)

### Read only (47)

- `ezrentout_list_orders`: List orders. List all rental orders (25 per page) with status, customer and dates. Paged: add 1 to page for the next one.
- `ezrentout_get_order`: Get an order. One order by its order number: customer, status, dates, line items (order\_line\_items), sub-rent items, totals and payments.
- `ezrentout_get_order_history`: Get an order's in/out history. The check-out / check-in history of one order.
- `ezrentout_list_payment_options`: List payment options. The payment options (cash, check, ...) that ezrentout\_record\_order\_payment accepts.
- `ezrentout_list_coupons`: List coupons. All pricing coupons of the company.
- `ezrentout_list_customers`: List or filter customers. List customers (25 per page). Optional filter: email, category, taxed, non\_taxed, inactive\_customers, subscribed\_emails, not\_subscribed\_emails, checked\_out\_orders, completed\_orders, account\_name. email, category, account\_name and completed\_orders (for example "\> 50") need filter\_val.
- `ezrentout_get_customer`: Get a customer. One customer by id: name, email, phone, addresses, status, custom fields.
- `ezrentout_search_member_by_email`: Find a customer or contact by email. Look up the customer, business contact or business that has an email address.
- `ezrentout_list_businesses`: List or filter businesses. List business customers (20 per page). Optional filter: all, active\_businesses, inactive\_businesses, checked\_out\_orders, active\_customers, completed\_orders (completed\_orders needs filter\_val, for example "\> 50").
- `ezrentout_get_business`: Get a business. One business customer by id.
- `ezrentout_list_business_contacts`: List business contacts. List the contact persons of business customers (25 per page).
- `ezrentout_get_business_contact`: Get a business contact. One business contact by id.
- `ezrentout_list_customer_addresses`: List a customer's addresses. The shipping/billing addresses of one customer.
- `ezrentout_list_business_addresses`: List a business's addresses. The shipping/billing addresses of one business.
- `ezrentout_list_assets`: List assets. List fixed assets (the individually tracked rental items, 25 per page) with group, location and status.
- `ezrentout_filter_assets`: Filter assets by status. Assets by a status filter. status: available, assets\_being\_serviced, availability\_range, checked\_out (= currently rented out), group, location, overdue, possessions\_of, possessions\_of\_email, reserved, product\_model\_number, items\_in\_order, reservation\_starting\_today, retired, update\_time. Most filters need filter\_param\_val (a group or location id, a user id, an email, a model number, an order number; for availability\_range two dates joined by ~). Not needed for available, checked\_out, overdue, reserved, retired.
- `ezrentout_search_assets`: Search assets. Search by asset name (3+ characters), or # followed by the item number, or @ followed by the identification number. GET /search.api (facet FixedAsset).
- `ezrentout_get_asset`: Get an asset. One fixed asset by its asset number: details, group, location, status, rental prices, optionally service details and custom fields.
- `ezrentout_get_asset_history`: Get an asset's history. The check-in/check-out and change history of one asset (5 entries per page).
- `ezrentout_get_asset_booked_dates`: Get an item's booked dates. The dates on which an asset, inventory item or asset stock is booked or reserved.
- `ezrentout_list_asset_comments`: List an asset's comments. The comments on one item (25 per page), optionally by one user.
- `ezrentout_list_assets_in_service`: List assets in service. Assets currently in maintenance (25 per page), optionally only one service type or state.
- `ezrentout_list_inventory`: List inventory items. List inventory (consumable items tracked by quantity, 25 per page).
- `ezrentout_get_inventory_item`: Get an inventory item. One inventory item by item number, with its stock.
- `ezrentout_search_inventory`: Search inventory. Search inventory items by name, #\<item number\> or @\<identification number\>. GET /search.api (facet VolatileAsset).
- `ezrentout_get_inventory_history`: Get an inventory item's stock history. The stock movements (added, sold, transferred) of one inventory item.
- `ezrentout_get_quantity_by_location`: Get an item's quantity at a location. The stock of an inventory or asset-stock item at one location.
- `ezrentout_list_asset_stock`: List asset stock items. List asset stock (bulk items tracked by quantity per location, 25 per page).
- `ezrentout_get_asset_stock`: Get an asset stock item. One asset stock item by number.
- `ezrentout_list_users`: List users. The company's users (staff/admins, 25 per page). Filter by email, employee\_identification\_number or status (filter\_val: active, inactive, login, non\_login, all).
- `ezrentout_get_user`: Get a user. One user by id.
- `ezrentout_get_user_checked_out_items`: Get the items checked out to a user. The assets currently checked out to one user (a read; the vendor API uses PUT for this lookup). PUT /members/\<USER\_ID\>/checked\_out\_items.api?page=N with item\_type in the form body.
- `ezrentout_list_locations`: List locations. The company's locations (25 per page); status all, active or inactive.
- `ezrentout_get_location`: Get a location. One location by id.
- `ezrentout_get_location_quantities`: Get the stock at a location. The quantity of every asset, asset-stock and inventory item at one location.
- `ezrentout_list_groups`: List groups. The asset groups (categories, 25 per page) with their items.
- `ezrentout_list_subgroups`: List subgroups. All subgroups, or those of one group.
- `ezrentout_list_bundles`: List bundles. Bundles (items rented together, 25 per page).
- `ezrentout_get_bundle`: Get a bundle. One bundle by id, with its items.
- `ezrentout_list_vendors`: List vendors. The company's vendors/suppliers (25 per page).
- `ezrentout_list_custom_fields`: List custom fields. The custom fields defined for items (names and ids).
- `ezrentout_list_purchase_orders`: List purchase orders. All purchase orders.
- `ezrentout_get_purchase_order`: Get a purchase order. One purchase order with its items.
- `ezrentout_list_work_orders`: List work orders. Maintenance work orders (25 per page), optionally by status filter (open, in\_progess \[sic, as the vendor spells it\], review\_pending, complete) or by work order type.
- `ezrentout_get_work_order`: Get a work order. One work order by number.
- `ezrentout_list_work_order_types`: List work order types. The work order types of the company.
- `ezrentout_list_custom_reports`: List saved reports. The saved custom reports (id, name, description).

### Changes data (12)

- `ezrentout_create_customer`: Create a customer. Create a customer (a person who rents). First and last name are required. Does not create an order.
- `ezrentout_create_order`: Create an order. Create a new rental order (a draft until it is booked or rented out) for a customer, optionally with assets and dates. If the customer belongs to several businesses, pass business\_id. Does not rent anything out and does not charge.
- `ezrentout_add_assets_to_order`: Add assets to an order. Add assets (or bundles as \<id\>-b) to an existing order.
- `ezrentout_book_order`: Book an order. Reserve an order's assets for a period (books the order). EZRentOut may notify the customer according to the account's settings.
- `ezrentout_add_order_custom_entry`: Add a custom charge to an order. Add a custom line (a named amount, for example a delivery fee) to an order; it raises the order total. Not possible on sold, void, completed or cancelled orders.
- `ezrentout_record_order_payment`: Record a payment on an order. Record a payment received for an order (a prepayment). It records the amount in EZRentOut; it does not charge a card (credit card payments are not supported by the API). Use a payment\_method\_name from ezrentout\_list\_payment\_options.
- `ezrentout_rent_out_order`: Rent out an order (check out). Check an order out: its assets go to the customer and the rental clock and billing start. EZRentOut may email the customer according to the account's settings. Give rentout\_date and return\_date, or use\_current\_datetime.
- `ezrentout_return_order`: Return an order (check in). Check an order in: the customer returned the assets, rental billing ends and the assets become available again. Give return\_date (and return\_time), or use\_current\_datetime to return now. Returns the whole order (no partial returns, late fees or payment here; use ezrentout\_record\_order\_payment). EZRentOut may email the customer according to the account's settings.
- `ezrentout_add_asset_comment`: Add a comment to an item. Add a comment to an asset, asset stock or inventory item.
- `ezrentout_create_work_order`: Create a maintenance work order. Create a work order with a title, type and due date, optionally for assets. By default the linked assets are marked unavailable (mark\_items\_unavailable).
- `ezrentout_start_work_order`: Start a work order. Mark a work order in progress.
- `ezrentout_complete_work_order`: Complete a work order. Mark a work order complete; its assets may become available again.

### Your UsefulAPI plan (4)

- `ezrentout_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ezrentout_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EZRentOut tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ezrentout_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EZRentOut (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ezrentout_cancel_subscription`: Cancel the paid plan. Cancel every paid EZRentOut subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ezrentout\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EZRentOut in Claude or ChatGPT?

Find overdue or available rental assets. Review a rental order. Review scheduled maintenance. Record an external payment. See [what you can do](https://usefulapi.io/ezrentout/#uses) for the details.

### Is this an official EZRentOut product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EZRentOut. The server calls the EZRentOut API with your own EZRentOut access, so it sees only the data that your account can see.

### How do I connect EZRentOut to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EZRentOut by UsefulAPI** and the URL `https://ezrentout.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EZRentOut subdomain** and **EZRentOut access token**. Then turn on **EZRentOut by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ezrentout https://ezrentout.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ezrentout/#connect).

### How do I connect EZRentOut to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EZRentOut by UsefulAPI** and the URL `https://ezrentout.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EZRentOut subdomain** and **EZRentOut access token**. Then install **EZRentOut by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EZRentOut MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EZRentOut subdomain** and **EZRentOut access token**. See [Before you connect](https://usefulapi.io/ezrentout/#setup) for where to find them.

### Do I put my EZRentOut key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EZRentOut subdomain** and **EZRentOut access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EZRentOut credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EZRentOut API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EZRentOut.

### Can the AI change my EZRentOut data?

Yes, if you approve it. 12 of the 59 EZRentOut tools can create or change data. The other 47 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ezrentout_usage_status` is free). They do not change the limits of the EZRentOut API, which still apply. Each subscription covers this EZRentOut server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ezrentout_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ezrentout_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ezrentout_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EZRentOut tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ezrentout_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EZRentOut MCP server page](https://usefulapi.io/ezrentout/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
