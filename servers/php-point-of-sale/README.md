# PHP Point of Sale MCP server

> Read PHP Point of Sale items, sales, customers and 138 reports; manage customers, items, expenses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PHP Point of Sale).

- Server URL: https://php-point-of-sale.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/php-point-of-sale/

## Connect PHP Point of Sale to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PHP Point of Sale by UsefulAPI, URL https://php-point-of-sale.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PHP%20Point%20of%20Sale%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fphp-point-of-sale.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http php-point-of-sale https://php-point-of-sale.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install php-point-of-sale@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PHP Point of Sale by UsefulAPI' https://php-point-of-sale.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add php-point-of-sale --url https://php-point-of-sale.usefulapi.io/mcp`, then `codex mcp login php-point-of-sale`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PHP Point of Sale by UsefulAPI, URL https://php-point-of-sale.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PHP Point of Sale by UsefulAPI, URL https://php-point-of-sale.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://php-point-of-sale.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store name** and **PHP Point of Sale API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The store name is the part before **.phppointofsale.com** in your store address. Create the key in the POS under **Store Config → API Settings → Add API Key**: choose **Read** for questions only, **Read/Write** to let the AI create or change customers, items and expenses, and create appointments. An employee scope limits the key to what that employee may do. Copy the key when it is shown (it appears only once). Your key is used only to call your store's API on your behalf; it is never shown to anyone.

## Example requests

- How much did we sell yesterday, and which items sold best this week?
- Which items are below their reorder level?
- Find the customer with the email jane@example.com and show her last five sales.
- Change the price of item 142 to 19.90.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PHP Point of Sale server only.

## Tools (32)

### Read only (21)

- `phppos_list_locations`: List locations. List the store's locations (shops/warehouses) with name, address, phone, email, time zone and default tax rates, plus each location's registers (id and name). Use the location ids to filter sales, expenses, customers and reports. Payment-processor credentials and device settings are never returned.
- `phppos_list_items`: List items. List or search inventory items with name, item number, category, supplier, prices and reorder level. Search by text, or by one field (name, item\_number, product\_id, supplier, tag\_name...).
- `phppos_get_item`: Get item. One inventory item by id: prices, tax settings, category, supplier, tags, attributes, variations, tier pricing and per-location settings.
- `phppos_list_categories`: List categories. List item categories with their ids. Use the ids to filter items or to file a new item.
- `phppos_list_item_kits`: List item kits. List item kits (bundles of items sold together) with their prices.
- `phppos_list_sales`: List sales. List or search completed sales, by date range, customer (id or email) or location. verbosity: minimal (headline fields), medium (adds customer, totals, profit, location - the default here) or full (every line item, payment and tax). Suspended sales (layaways, estimates) are fetched with suspended\_type.
- `phppos_get_sale`: Get sale. One sale by id with line items, payments, taxes, customer and employee (verbosity full by default).
- `phppos_list_receivings`: List receivings. List receivings (stock received from suppliers, purchase orders, transfers) with supplier, totals and items, by date range.
- `phppos_get_receiving`: Get receiving. One receiving by id: supplier, items, quantities, costs and payments.
- `phppos_list_customers`: List customers. List or search customers with contact details, tier, store-account balance, credit limit and loyalty points. Search by text or by one field (email, phone\_number, first\_name, last\_name, account\_number).
- `phppos_get_customer`: Get customer. One customer by person id: contact details, tier, tax settings, balance, credit limit, points, notes and custom fields.
- `phppos_list_suppliers`: List suppliers. List or search suppliers with contact details, company, account number and balance.
- `phppos_get_supplier`: Get supplier. One supplier by person id.
- `phppos_list_employees`: List employees. List employees with name, contact details, username, hire date, manager, commission and pay rate settings and assigned locations. Passwords and the permission maps are never returned.
- `phppos_list_invoices`: List invoices. List customer invoices (money customers owe) or supplier invoices (money the store owes) with date, due date, status and amount.
- `phppos_list_expenses`: List expenses. List recorded expenses with type, description, date, amount, tax, payment type, category and location.
- `phppos_list_gift_cards`: List gift cards. List gift cards with number, description, remaining value, customer and whether inactive.
- `phppos_get_gift_card`: Get gift card. One gift card by its card number (or id): remaining value, customer and status.
- `phppos_list_appointments`: List appointments. List appointments (bookings) with customer, employee, service, start and end time, optionally within a time window.
- `phppos_list_reports`: List reports. The catalog of the store's reports (138 of them: sales summaries, top sellers, inventory low/aging/summary, profit and loss, taxes, payments, employee, customer, supplier and store-account reports) with the inputs each accepts. Without `search` only the report keys are returned; with `search` (for example 'inventory' or 'profit') the matching reports are returned with their inputs.
- `phppos_run_report`: Run report. Run one of the store's reports and return it (title, summary, detail rows); `paging.next_offset` is set when more detail rows remain. Report keys and their inputs come from phppos\_list\_reports (for example summary\_sales, top\_sellers, inventory\_low, summary\_profit\_and\_loss, summary\_taxes, closeout). Typical inputs go in `params`: start\_date, end\_date, sale\_type, location\_ids (array), category\_id, supplier\_id, customer\_id, employee\_id. A scoped key needs the Reports module plus that report's view permission.

### Changes data (7)

- `phppos_create_customer`: Create customer. WRITE: create a customer in the store. Store-account balance, credit limit and loyalty points cannot be set here. Needs a Read/Write API key. Retrying creates a duplicate (check phppos\_list\_customers first). The store's 'new customer' webhook, if configured, fires.
- `phppos_update_customer`: Update customer. WRITE: change fields of an existing customer; only the fields you pass are sent. Overwrites the current values. Needs a Read/Write API key. The store's 'edit customer' webhook, if configured, fires.
- `phppos_create_item`: Create item. WRITE: create an inventory item (name required). Stock quantities are not set here. Needs a Read/Write API key. Retrying creates a duplicate (search with phppos\_list\_items first). The store's item webhooks, if configured, fire.
- `phppos_update_item`: Update item. WRITE: change fields of an existing item (for example its price, category or active state); only the fields you pass are sent. Overwrites the current values, and a price change applies to the next sale. Needs a Read/Write API key. The store's 'edit item' webhook, if configured, fires.
- `phppos_create_expense`: Create expense. WRITE: record an expense in the store's books (description, amount and date). It affects expense and profit-and-loss reports. Needs a Read/Write API key. Retrying records it twice (check phppos\_list\_expenses first).
- `phppos_create_appointment`: Create appointment. WRITE: book an appointment for a customer with an employee at a location, from start\_time to end\_time (store time zone). The vendor's appointment schema requires first\_name. Store webhooks, if configured, may fire. Needs a Read/Write API key. Retrying books it twice (check phppos\_list\_appointments first).
- `phppos_add_item_images`: Add images to an item. WRITE: add one or more JPG or PNG pictures to an existing item by item id: from image URLs, or from files the user attached in ChatGPT. Each file is checked first (JPG or PNG, at most 10 MB, up to 10 per call). main\_image makes one new picture the item's main picture (this is how to replace the main picture; removing old pictures is not possible through the API, do it in PHP Point of Sale). The item is read before and after, and the result reports how many pictures it has. Needs a Read/Write API key. Retrying adds the pictures again. POST /items/{item\_id} (images\[\] with image\_url).

### Your UsefulAPI plan (4)

- `phppos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `phppos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PHP Point of Sale tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `phppos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PHP Point of Sale (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `phppos_cancel_subscription`: Cancel the paid plan. Cancel every paid PHP Point of Sale subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run phppos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PHP Point of Sale in Claude or ChatGPT?

Find your best sellers and sales totals. Find items that are below their reorder level. Look up a customer and their latest sales. Check invoices and stock received. Create an item or update its fields. Add or change a customer, or record an expense. See [what you can do](https://usefulapi.io/php-point-of-sale/#uses) for the details.

### Is this an official PHP Point of Sale product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PHP Point of Sale. The server calls the PHP Point of Sale API with your own PHP Point of Sale access, so it sees only the data that your account can see.

### How do I connect PHP Point of Sale to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PHP Point of Sale by UsefulAPI** and the URL `https://php-point-of-sale.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store name** and **PHP Point of Sale API key**. Then turn on **PHP Point of Sale by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http php-point-of-sale https://php-point-of-sale.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/php-point-of-sale/#connect).

### How do I connect PHP Point of Sale to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PHP Point of Sale by UsefulAPI** and the URL `https://php-point-of-sale.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store name** and **PHP Point of Sale API key**. Then install **PHP Point of Sale by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PHP Point of Sale MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store name** and **PHP Point of Sale API key**. See [Before you connect](https://usefulapi.io/php-point-of-sale/#setup) for where to find them.

### Do I put my PHP Point of Sale key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store name** and **PHP Point of Sale API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PHP Point of Sale credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PHP Point of Sale API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PHP Point of Sale.

### Can the AI change my PHP Point of Sale data?

Yes, if you approve it. 7 of the 28 PHP Point of Sale tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`phppos_usage_status` is free). They do not change the limits of the PHP Point of Sale API, which still apply. Each subscription covers this PHP Point of Sale server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `phppos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `phppos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `phppos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PHP Point of Sale tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `phppos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PHP Point of Sale MCP server page](https://usefulapi.io/php-point-of-sale/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
