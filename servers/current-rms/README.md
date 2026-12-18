# Current RMS MCP server

> Browse opportunities, products, stock, availability and invoices, and create quotes in Current RMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Current RMS).

- Server URL: https://current-rms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/current-rms/

## Connect Current RMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Current RMS by UsefulAPI, URL https://current-rms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Current%20RMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcurrent-rms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http current-rms https://current-rms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install current-rms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Current RMS by UsefulAPI' https://current-rms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add current-rms --url https://current-rms.usefulapi.io/mcp`, then `codex mcp login current-rms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Current RMS by UsefulAPI, URL https://current-rms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Current RMS by UsefulAPI, URL https://current-rms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://current-rms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Current RMS subdomain** and **Current RMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your Current RMS web address (`acme` for `https://acme.current-rms.com`). Create an API key in Current RMS → **System Setup → Integrations → API**. The API is **not available on trial accounts** — a paid Current RMS plan is required. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which rental jobs are confirmed as orders for next month?
- Do we have 12 speakers free for a rental from the 20th to the 23rd?
- Which invoices are still unpaid and how much are they?
- Log a call activity on the Acme Ltd opportunity about the revised quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Current RMS server only.

## Tools (24)

### Read only (15)

- `current_rms_list_members`: List members. List members — Current RMS's single record type for Organisations, Contacts, Venues and Users. Free-text search covers name, street, work phone, work email and tags. Defaults to active records; filtermode can be active, inactive, all, organisation, contact, venue, user, with\_pending\_activities, with\_live\_opportunities, bookable.
- `current_rms_get_member`: Get one member. Fetch one member (organisation, contact, venue or user) with its addresses, emails, phones, links, linked parent/child members and custom fields.
- `current_rms_list_opportunities`: List opportunities. List opportunities — the enquiries, drafts, quotations and orders for a rental job — with their dates, state and charge totals. Free-text search covers subject, description, number, customer name and tags. filtermode e.g. live, all, inactive, enquiries, drafts, quotations, orders, invoiced, not\_invoiced, needing\_prep. Line items are NOT included here: use current\_rms\_get\_opportunity or current\_rms\_list\_opportunity\_items. Max 25 per page, default 10 (page through the rest with page).
- `current_rms_get_opportunity`: Get one opportunity. Fetch one opportunity with its dates, state (0 Enquiry, 1 Draft, 2 Quotation, 3 Order), status and charge/cost totals. Associations (customer, venue, line items, assets, participants) are only returned when named in include.
- `current_rms_list_opportunity_items`: List an opportunity's line items. List the line items on one opportunity — products, services and groups, with quantity, rate, discount, dates and charge totals. Returns 10 lines per page by default (per\_page up to 100); page through with page.
- `current_rms_list_products`: List products. List products (rental and sale items) with their group, stock method, rates, weight and barcode. Free-text search covers name, product group name and tags. filtermode: active (default), inactive, all. Returns 10 products per page by default (per\_page up to 100); page through with page.
- `current_rms_get_product`: Get one product. Fetch one product with its rates, stock settings and custom fields.
- `current_rms_list_product_inventories`: List product inventory. Stock snapshot per product: rental quantity held, booked, unavailable, on sub-rent and AVAILABLE, plus sale stock and prices. Pass starts\_at/ends\_at to compute rental availability for a job's dates instead of today, and store\_id to restrict to one store. filtermode: active, inactive, all, rental, sale.
- `current_rms_check_product_availability`: Check a product's availability. Rental availability for ONE product over a date range: arrays of quantity held, booked, unavailable, available, on sub-rent and quoted — one entry per availability period (hour, quarter day, half day or day depending on the range and system setting) — plus the opportunities that book it. Read-only, even though the API uses POST.
- `current_rms_list_stock_levels`: List stock levels. List stock levels — the individual serialised assets (asset number, serial number, location, store) or bulk stock quantities held. Pass product\_id for one product's stock, or use filters such as {"asset\_number\_eq": "ABC-1234"} to find an asset.
- `current_rms_list_stores`: List stores. List the account's stores (warehouses/depots) with their ids and addresses — needed for store\_id when creating an opportunity.
- `current_rms_list_invoices`: List invoices and credit notes. List invoices and credit notes with number, dates, status and totals. Free-text search covers subject, number, description, customer name and tags. filtermode: live, inactive, all, invoices, credits. To find one opportunity's invoices pass filters {"invoice\_items\_source\_type\_eq": "Opportunity", "invoice\_items\_source\_id\_eq": \<opportunity id\>} with filtermode all.
- `current_rms_get_invoice`: Get one invoice. Fetch one invoice or credit note with its status, due date and totals; include invoice\_items for the lines.
- `current_rms_list_projects`: List projects. List projects — groups of related opportunities for one customer or event. Free-text search covers name, customer name and tags. filtermode: active (default), inactive, all.
- `current_rms_list_activities`: List activities. List activities — calls, meetings, tasks and notes logged against members, opportunities and projects. filtermode: pending, completed, all. Example filters for one person's busy time in a window: {"time\_status\_eq": 1, "starts\_at\_lt": "2026-10-02T00:00:00.000Z", "ends\_at\_gteq": "2026-10-01T00:00:00.000Z", "participants\_member\_id\_eq": \[123\]}.

### Changes data (5)

- `current_rms_create_member`: Create a member. Create an Organisation, Contact or Venue. An Organisation needs owned\_by (its owner: a User member id; list users with current\_rms\_list\_members filtermode user). To link a new Contact to its Organisation, pass parent\_member\_id.
- `current_rms_update_member`: Update a member. Update fields on an existing member. Only the fields you pass are sent. Emails and phones passed here are ADDED (existing ones are kept). When updating custom\_fields, also pass the member's membership\_type.
- `current_rms_create_opportunity`: Create an opportunity. Create an opportunity (a rental job) as an Enquiry, Draft or Quotation. store\_id is required (see current\_rms\_list\_stores); set member\_id for the customer and starts\_at/ends\_at for the job dates. Line items are added in Current RMS.
- `current_rms_update_opportunity`: Update an opportunity. Update header fields on an existing opportunity — subject, customer, venue, dates, reference, instructions, tags, custom fields. Only the fields you pass are sent. State changes (convert to quote/order, cancel, mark lost) are deliberately not available.
- `current_rms_create_activity`: Log an activity. Log an activity (call, meeting, task, note) against a member, opportunity or project, optionally with participants.

### Your UsefulAPI plan (4)

- `current_rms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `current_rms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Current RMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `current_rms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Current RMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `current_rms_cancel_subscription`: Cancel the paid plan. Cancel every paid Current RMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run current\_rms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Current RMS in Claude or ChatGPT?

Check if a product is available for a job. Review opportunities by stage. Find invoices and credit notes. Find a customer, venue or contact. Create an opportunity for a customer. Add or update a customer, or log a call or note. See [what you can do](https://usefulapi.io/current-rms/#uses) for the details.

### Is this an official Current RMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Current RMS. The server calls the Current RMS API with your own Current RMS access, so it sees only the data that your account can see.

### How do I connect Current RMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Current RMS by UsefulAPI** and the URL `https://current-rms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Current RMS subdomain** and **Current RMS API key**. Then turn on **Current RMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http current-rms https://current-rms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/current-rms/#connect).

### How do I connect Current RMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Current RMS by UsefulAPI** and the URL `https://current-rms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Current RMS subdomain** and **Current RMS API key**. Then install **Current RMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Current RMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Current RMS subdomain** and **Current RMS API key**. See [Before you connect](https://usefulapi.io/current-rms/#setup) for where to find them.

### Do I put my Current RMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Current RMS subdomain** and **Current RMS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Current RMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Current RMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Current RMS.

### Can the AI change my Current RMS data?

Yes, if you approve it. 5 of the 20 Current RMS tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`current_rms_usage_status` is free). They do not change the limits of the Current RMS API, which still apply. Each subscription covers this Current RMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `current_rms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `current_rms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `current_rms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Current RMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `current_rms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Current RMS MCP server page](https://usefulapi.io/current-rms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
