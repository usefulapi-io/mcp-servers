# Merchant360 MCP server

> Read shifts and requests; create, change, publish and delete shifts; decide requests in Merchant360. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Merchant360).

- Server URL: https://merchant360.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/merchant360/

## Connect Merchant360 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Merchant360 by UsefulAPI, URL https://merchant360.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Merchant360%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmerchant360.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http merchant360 https://merchant360.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install merchant360@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Merchant360 by UsefulAPI' https://merchant360.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add merchant360 --url https://merchant360.usefulapi.io/mcp`, then `codex mcp login merchant360`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Merchant360 by UsefulAPI, URL https://merchant360.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Merchant360 by UsefulAPI, URL https://merchant360.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://merchant360.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Merchant360 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Merchant360 → **Developers & API** (owner only) with the scopes you need: for example **scheduling** (shifts, appointments, classes), **invoices**, **estimates**, **customers**, **inventory** (catalog), **payments**, **recurring** and **reservations** (read, and write where you want changes). No tool charges, refunds or voids a payment. Use a live key (`m360_live_`) or a test key (`m360_test_`). Test keys write to the same schedule as live keys. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Show this week's shifts and who is not scheduled yet.
- Which invoices are still open, and how much does each customer owe?
- Create a draft invoice for Acme Corp for 3 hours of consulting at $120 and email it.
- Add a draft shift for Sam on Saturday from 17:00 to 23:00 with a 30-minute break.
- List the pending time-off requests and approve the one from Alex.
- List today's appointments and mark the 10:00 one as arrived.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Merchant360 server only.

## Tools (46)

### Read only (28)

- `merchant360_check_key`: Check the API key. Show the merchant the API key acts on, the key's name, its scopes and whether it is live or test. Use it first to confirm the connection.
- `merchant360_list_staff`: List staff. List the staff roster (name, title, sort order, whether the person has a login). This list is read-only and not paginated. Shift workers use the roster key from merchant360\_list\_shifts.
- `merchant360_list_shifts`: List shifts. List team shifts that start in a window, draft and published, earliest first, with the roster of people who can be scheduled (roster\[\].key is the worker\_key to use when writing a shift). Not paginated. The default window starts at Sunday midnight of the current week (server time zone) and lasts 14 days; the window may be at most 92 days.
- `merchant360_get_shift`: Get a shift. Get one shift by id: worker, start and end, unpaid break, role, note, and whether it is a draft or published.
- `merchant360_list_schedule_requests`: List schedule requests. List staff time-off requests and shift trade requests (drop, pickup, handoff), newest first. Filter by status when set. Not paginated. Old requests are left out by the vendor.
- `merchant360_list_payments`: List payments. List the merchant's card payments, newest first (keyed/online by default; channel card\_present lists card-reader sales). Read-only: no tool here charges or refunds. Scope payments:read.
- `merchant360_get_payment`: Get a payment. Get one payment by id (a keyed payment uuid or a card-present tp\_ id), with its status and processor result. Scope payments:read.
- `merchant360_list_invoices`: List invoices. List invoices (not estimates), newest first, optionally by status. Scope invoices:read.
- `merchant360_get_invoice`: Get an invoice. Get one invoice or estimate by id, with its lines, totals, balance and status. Scope invoices:read.
- `merchant360_list_estimates`: List estimates. List estimates, newest first, optionally by status. Get one with merchant360\_get\_invoice. Scope estimates:read.
- `merchant360_list_customers`: List customers. List customers, newest first. search matches name, legal name or email (any part), or 3+ digits of the phone. Scope customers:read.
- `merchant360_get_customer`: Get a customer. Get one customer. Scope customers:read.
- `merchant360_list_catalog`: List catalog items. List active products and services, sorted by name (price and cost in cents, stock when tracked). Scope inventory:read.
- `merchant360_get_catalog_item`: Get a catalog item. Get one catalog item. Scope inventory:read.
- `merchant360_list_subscriptions`: List subscriptions. List every subscription (recurring billing), including the open bill of invoice subscriptions. Not paginated. Scope recurring:read.
- `merchant360_get_subscription`: Get a subscription. Get one subscription with its schedule and open bill. Scope recurring:read.
- `merchant360_list_plans`: List subscription plans. List up to 200 subscription plans, newest first. Scope recurring:read.
- `merchant360_list_appointments`: List appointments. List appointments, oldest start first, optionally between two start times. Scope scheduling:read.
- `merchant360_get_appointment`: Get an appointment. Get one appointment. Scope scheduling:read.
- `merchant360_list_reservations`: List reservations. List reservations, newest first, optionally by status. Pass next\_cursor from the previous page as cursor. Scope reservations:read.
- `merchant360_get_reservation`: Get a reservation. Get one reservation with its holds, claims and recent events. Scope reservations:read.
- `merchant360_list_classes`: List classes. List classes, newest first; active true or false filters. Scope scheduling:read.
- `merchant360_list_class_sessions`: List class sessions. List class sessions with seats left, earliest first (includes canceled sessions), optionally for one class and a time window. Scope scheduling:read.
- `merchant360_list_session_bookings`: List a class session's roster. List every booking on one class session (confirmed, waitlist, canceled). Scope scheduling:read.
- `merchant360_list_credit_memos`: List credit memos. List credit memos, newest first. Scope credit\_memos:read.
- `merchant360_list_statements`: List statement months. List the months that have a processing statement, newest first. Scope statements:read.
- `merchant360_list_tax_rates`: List tax rates. List the merchant's tax rates (default first). Use an id as tax.rate\_id on an invoice or estimate. Scope tax\_rates:read.
- `merchant360_list_payment_links`: List payment links. List payment links, newest first, including links made for invoices. Scope payment\_links:read.

### Changes data (14)

- `merchant360_create_shift`: Create a draft shift. WRITE: create a DRAFT shift. Staff do not see it and no text is sent until merchant360\_publish\_shifts publishes its window. Omit worker\_key for an open shift. A shift lasts at most 24 hours.
- `merchant360_update_shift`: Update a shift. WRITE: change one shift. Fields you omit keep their value. Send worker\_key null to make the shift open, and role or note null (or empty) to clear them. A published shift shows the change to staff only after merchant360\_publish\_shifts runs again.
- `merchant360_delete_shift`: Delete a shift. WRITE: permanently delete one shift, draft or published. No text is sent. A deleted published shift leaves the staff schedule at the next publish.
- `merchant360_publish_shifts`: Publish shifts. WRITE: publish every DRAFT shift that starts in the window, so staff can see it. Each worker with a published shift and a mobile number gets a text with a link to their schedule. Publishing an already-published window publishes nothing new.
- `merchant360_decide_schedule_request`: Approve or deny a schedule request. WRITE: approve or deny one staff time-off or shift trade request. The worker is texted the outcome, with the note when given. Approved time off also blocks those days on the public booking calendar. A decided request returns 409.
- `merchant360_create_customer`: Create a customer. Create a customer (name required). Scope customers:write.
- `merchant360_update_customer`: Update a customer. Change the fields you send; fields left out keep their value. null clears legal\_name, email or phone. Scope customers:write.
- `merchant360_create_invoice`: Create an invoice. Create an invoice in DRAFT status from lines (unit\_price in cents), with automatic or chosen tax and an optional discount. It charges nothing. send: true emails it to customer.email and moves it to OPEN with a pay link (the customer pays on the hosted page). Scope invoices:write.
- `merchant360_create_estimate`: Create an estimate. Create an estimate in DRAFT status from lines (unit\_price in cents), with automatic or chosen tax and an optional discount. It charges nothing. send: true emails it to customer.email and moves it to OPEN, where the customer can accept it. Scope estimates:write.
- `merchant360_send_invoice`: Send an invoice. Email an invoice or estimate with its PDF and a pay link for the remaining balance to the customer's email (and text the link when Text2Pay is on). It charges nothing; the customer pays on the hosted page. Scope invoices:write.
- `merchant360_create_catalog_item`: Create a catalog item. Create a product or service (price in cents). A SKU is generated from the name when left out. Scope inventory:write.
- `merchant360_update_catalog_item`: Update a catalog item. Change name, sku, category, description, price, cost, taxable or track\_stock; fields left out keep their value. Stock on hand does not change here. Scope inventory:write.
- `merchant360_create_appointment`: Create an appointment. Create an appointment (status scheduled). Merchant360 refuses a time that clashes with the assignee's open appointments. It sends no email or text. Scope scheduling:write.
- `merchant360_update_appointment_status`: Update an appointment's status. Set an appointment's status (scheduled, confirmed, arrived, in\_progress, completed, canceled, no\_show). Status is the only field this changes; no email or text is sent. Scope scheduling:write.

### Your UsefulAPI plan (4)

- `merchant360_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `merchant360_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Merchant360 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `merchant360_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Merchant360 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `merchant360_cancel_subscription`: Cancel the paid plan. Cancel every paid Merchant360 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run merchant360\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Merchant360 in Claude or ChatGPT?

Check the week's rota and open shifts. Review pending time-off and shift trade requests. Approve or deny a staff request with a note. Draft new shifts and publish the week. Change or delete a shift after publishing. See [what you can do](https://usefulapi.io/merchant360/#uses) for the details.

### Is this an official Merchant360 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Merchant360. The server calls the Merchant360 API with your own Merchant360 access, so it sees only the data that your account can see.

### How do I connect Merchant360 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Merchant360 by UsefulAPI** and the URL `https://merchant360.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Merchant360 API key**. Then turn on **Merchant360 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http merchant360 https://merchant360.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/merchant360/#connect).

### How do I connect Merchant360 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Merchant360 by UsefulAPI** and the URL `https://merchant360.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Merchant360 API key**. Then install **Merchant360 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Merchant360 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Merchant360 API key**. See [Before you connect](https://usefulapi.io/merchant360/#setup) for where to find it.

### Do I put my Merchant360 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Merchant360 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Merchant360 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Merchant360 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Merchant360.

### Can the AI change my Merchant360 data?

Yes, if you approve it. 14 of the 42 Merchant360 tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`merchant360_usage_status` is free). They do not change the limits of the Merchant360 API, which still apply. Each subscription covers this Merchant360 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `merchant360_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `merchant360_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `merchant360_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Merchant360 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `merchant360_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Merchant360 MCP server page](https://usefulapi.io/merchant360/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
