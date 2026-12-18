# Shopmonkey MCP server

> Look up shop customers, vehicles, work orders and parts, and create orders or book appointments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shopmonkey).

- Server URL: https://shopmonkey.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shopmonkey/

## Connect Shopmonkey to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shopmonkey by UsefulAPI, URL https://shopmonkey.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shopmonkey%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshopmonkey.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shopmonkey https://shopmonkey.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shopmonkey@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shopmonkey by UsefulAPI' https://shopmonkey.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shopmonkey --url https://shopmonkey.usefulapi.io/mcp`, then `codex mcp login shopmonkey`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shopmonkey by UsefulAPI, URL https://shopmonkey.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shopmonkey by UsefulAPI, URL https://shopmonkey.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shopmonkey.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shopmonkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A shop admin creates it in Shopmonkey → **Settings → Integration → API Keys**. The key has the same permissions as the user who created it and is shown only once. It is used only to call the Shopmonkey API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Clock a technician into a work order, then show their running time entry.
- List the shop's work orders with their status and assigned technicians.
- Which vehicles has Jane Smith brought in, and what was done?
- What appointments are on the calendar for tomorrow?
- Which brake pads do we have in stock and how many?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shopmonkey server only.

## Tools (51)

### Read only (26)

- `shopmonkey_get_current_user`: Get the current user. Fetch the user this API key acts as — id, name, company, default location and permissions. A cheap way to confirm the key works and to find your locationId.
- `shopmonkey_search_customers`: Search customers. Search customers with a server-side filter, sort and paging. Returns customers with their emails and phone numbers.
- `shopmonkey_find_customers_by_phone`: Find customers by phone number. Find the customers that own any of the given phone numbers — the usual way to identify a caller. Shopmonkey: POST /v3/customer/phone\_number/search (each number is sent as {number}).
- `shopmonkey_find_customers_by_email`: Find customers by email. Find the customers that own any of the given email addresses.
- `shopmonkey_get_customer`: Get one customer. Fetch a single customer by id — contact details, emails, phone numbers, counts of vehicles/orders/appointments.
- `shopmonkey_list_customer_vehicles`: List a customer's vehicles. List the vehicles owned by a customer (year/make/model, VIN, plate, mileage).
- `shopmonkey_list_customer_orders`: List a customer's orders. List a customer's work orders (estimates, repair orders, invoices) — their service history.
- `shopmonkey_get_vehicle`: Get one vehicle. Fetch a single vehicle by id, including its mileage and tire-pressure logs.
- `shopmonkey_list_orders`: List orders. List work orders for the shop, paged. Use orderBy: {createdDate: 'desc'} for newest first. Each order carries its number, status flags, totals in cents, workflow status and assigned technicians. For name/date filters use shopmonkey\_search\_orders; for one customer's orders use shopmonkey\_list\_customer\_orders.
- `shopmonkey_search_orders`: Search orders by name and creation date. Find work orders by case-insensitive name substring, creation date, customer or status. Reads pages and checks filters locally because some shops ignore GET filters. Scans 300 orders by default and at most 500 per call; continue with nextScanSkip. On vendor throttling, wait retryAfterSeconds before continuing; do not restart from 0. Matches are sorted by createdDate, newest first, then paged with limit/matchSkip (default 10 results). complete: false means only a segment was scanned: newer matches may exist outside it; continue with nextScanSkip or increase maxOrders. scanSkip is a scan offset, not a matched-result offset. A changing order list can shift offsets; restart from 0 for a fresh search.
- `shopmonkey_order_profit_report`: Order profit for a date range. Sum the profit of work orders invoiced (or fully paid) in a date range, e.g. net profit for October by invoiced date. Profit is each order's profitability.totalProfitCents as Shopmonkey computes it (labor, parts, tires, subcontracts after discounts); it is not an accounting net profit. Deleted orders are left out. Shopmonkey's API has no documented filter or sort on invoicedDate/fullyPaidDate, so this tool reads orders newest created first and checks the date itself: at most 500 orders per call. complete: true means every order in scanScope was read and the sums are final. While nextScanSkip is present, call again with it and the same arguments, and ADD the matched and totalProfitCents of all calls (from scanSkip 0). The sums assume the order list does not change during the scan (new or deleted orders shift the offsets). createdFrom (optional) stops the scan at the first order created before it: faster, but an order created earlier and invoiced in the range is then not counted (e.g. use 90 days before from). On vendor throttling, wait retryAfterSeconds and continue with nextScanSkip. Shopmonkey: GET /v3/order. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `shopmonkey_list_purchase_orders`: List purchase orders. Read purchase orders with parts, tires, received quantities, inventory links and Draft/Ordered/Received/Fulfilled/Cancelled status. Paged; use orderBy for sorting. The public API documents reads and deletions, but no create/update/receive endpoints: change status, Receive All and inventory linking in the Shopmonkey UI.
- `shopmonkey_get_purchase_order`: Get a purchase order. Read one purchase order, including its status, vendor, parts/tires, ordered and received quantities, inventory links and associated work order. Purchase-order creation, status changes and receiving are not documented public API operations; use the Shopmonkey UI for those writes.
- `shopmonkey_get_order`: Get one order. Fetch a single work order by id — customer, vehicle, complaint, totals (parts/labor/tax in cents), payment state and profitability.
- `shopmonkey_list_order_files`: List an order's files. List the files attached to a work order (photos, screenshots, PDFs such as part slips): id, name, type, size, whether original/thumbnail links exist and availableVariants that have safe download links. Use shopmonkey\_get\_order\_file with a file id to see the content, for example to read the text of a part slip. Files attached to notes on the order's Notes tab are not listed here: use shopmonkey\_list\_order\_notes for those. Shopmonkey: GET /v3/order/:id (files).
- `shopmonkey_list_order_notes`: List an order's notes. Read the notes on a work order's Notes tab, newest first: internal notes (text, author, date) and the files attached to each note (id, name, type, size, availableVariants). Set includeCustomerMessages to also get the order's customer messages. To see an attached image or PDF, call shopmonkey\_get\_order\_file with orderId, the note's messageId and the fileId. If Shopmonkey ignores the order filter, the tool reads the shop's messages newest first and returns nextScanSkip; call again with scanSkip to continue. Read-only.
- `shopmonkey_get_order_file`: Get an order file. Return one file attached to a work order or to a note on it, so you can see it: a JPEG, PNG, GIF or WebP image as image content (read the text of a part slip or screenshot from it), a PDF as its text. Get fileId and availableVariants from shopmonkey\_list\_order\_files, or for a note attachment from shopmonkey\_list\_order\_notes and also pass that note's messageId. With variant omitted, use the original link when available, otherwise its safe thumbnail link; the result states the actual variant. An explicit variant is never substituted. variant "thumbnail" returns Shopmonkey's smaller preview: use it when the original image is larger than 3 MB or a HEIC/TIFF photo. Read-only. Shopmonkey: GET /v3/order/:id (or GET /v3/message/:id with messageId), then the file's link.
- `shopmonkey_find_order_by_number`: Find an order by its number. Find a work order by the number the shop sees (e.g. 1042 or #1042), also matching an overridden external number. Tries server-side filters on the first call, then scans newest first, comparing numbers exactly. Scans 300 orders by default, at most 500 and five scan requests per call. If not found and hasMore is true, continue with nextScanSkip as scanSkip and the same number; do not restart from 0. On rateLimited wait retryAfterSeconds (about 60 seconds if absent). A changing order list can shift offsets. Returns the order or found: false for the scanned segment; complete is true only when a scan from 0 reaches the end.
- `shopmonkey_list_order_services`: List an order's services. List the services (jobs) on a work order with their line items — labor, parts, tires, fees, subcontracts — authorization status and totals. Paged here (the vendor returns the whole list): limit (default 25, max 100) and offset (default 0) select a page of data; the reply also has total, returned and next\_offset (null when no services are left).
- `shopmonkey_search_appointments`: Search appointments. Search the appointment calendar by date range, customer, order or technician. Returns appointments with their customer.
- `shopmonkey_search_inventory_parts`: Search inventory parts. Search the parts inventory — name, part number, SKU, quantity on hand/available/reserved, retail and wholesale cost in cents, bin location, brand and vendor. Filter e.g. {"sku": "ABC-123"}.
- `shopmonkey_list_canned_services`: List canned services. List the shop's canned services (reusable job templates like 'Oil change') with their labor, parts and fees and total in cents.
- `shopmonkey_list_workflow_statuses`: List workflow statuses. List the workflow statuses (the columns of the shop's work-order board) with their position. Use the id to move an order with shopmonkey\_update\_order.
- `shopmonkey_list_users`: List users. List the shop's users (service writers, technicians, admins) — the ids to use for technicians and service writers.
- `shopmonkey_list_time_entries`: List time entries. Find time entries and their ids, technician, order, activity, running state, clock-in/out times and duration. Use inProgress: true to reconcile a clock-in/out whose response was uncertain. Paginate with limit/skip. Shopmonkey: POST /v3/timesheet/search (read-only).
- `shopmonkey_get_time_entry`: Get a time entry. Read one time entry to inspect its technician, order, activity, running state and clock-in/out times. Use the timesheetId returned by shopmonkey\_clock\_in or shopmonkey\_list\_time\_entries.

### Changes data (21)

- `shopmonkey_clock_in`: Clock a technician into a work order. Start an order-level timer now for orderId and technicianId (a user id from shopmonkey\_list\_users). Omit confirm to preview; confirm: true starts it. Reuses an already-running timer on this order and refuses to silently stop/switch any other activity. Returns timesheetId for clock-out and verifies the running entry. Never automatically retries a write; after an uncertain response inspect shopmonkey\_list\_time\_entries. Does not backdate or edit recorded hours. Shopmonkey: POST /v3/timesheet/clock\_in with activity Order.
- `shopmonkey_clock_out`: Clock a technician out of a work order. Stop an order-level timer now, scoped to orderId and technicianId. Pass timesheetId from clock-in/list, or omit it to resolve exactly one active matching entry. Omit confirm to preview, then call with the preview's timesheetId and confirm: true. Checks entry ownership/activity and verifies it stopped. Already-stopped entries are returned without a write. Never automatically retries; inspect shopmonkey\_get\_time\_entry after an uncertain response. Does not edit past hours.
- `shopmonkey_create_customer`: Create a customer. Create a customer (a person) or a fleet account. Add an email afterwards with shopmonkey\_add\_customer\_email.
- `shopmonkey_update_customer`: Update a customer. Update a customer's name, address, note or preferences. Only the fields you pass are sent.
- `shopmonkey_add_customer_email`: Add an email to a customer. Add an email address to an existing customer, optionally as their primary address.
- `shopmonkey_create_vehicle`: Create a vehicle. Create a vehicle, optionally attached to a customer.
- `shopmonkey_create_order`: Create an order. Open a new work order (it starts as an estimate) for a customer and vehicle. Add services and labor with shopmonkey\_add\_service.
- `shopmonkey_update_order`: Update an order. Update a work order — move it to another workflow status, change its status (Estimate, RepairOrder, Invoice), edit complaint/recommendation, due date, service writer, or archive it. Only the fields you pass are sent.
- `shopmonkey_create_appointment`: Book an appointment. Book an appointment on the shop calendar, optionally for a customer, vehicle and order and assigned to technicians. Confirmation/reminder messages are only sent if you ask.
- `shopmonkey_update_appointment`: Update or reschedule an appointment. Change an existing appointment — move it (new startDate/endDate), rename it, change its note, color, technicians, customer, vehicle or linked order, or set its confirmation status. Only the fields you pass are sent, so nothing is duplicated. Find the id with shopmonkey\_search\_appointments.
- `shopmonkey_delete_appointment`: Delete (cancel) an appointment. WRITE — removes an appointment from the shop calendar. To move it instead, use shopmonkey\_update\_appointment. Without confirm it only previews: it reads the appointment and deletes nothing. Show the preview to the user, then call again with confirm: true. After the delete the appointment is read again to verify it is gone.
- `shopmonkey_add_service`: Add a service (job) to an order. Add a new service (job) to a work order, e.g. 'Road Call', optionally with labor lines (name, hours, hourly rate in cents). The service is created first, then each labor line is added to it. Find the order id with shopmonkey\_find\_order\_by\_number. To add labor to a service that exists, use shopmonkey\_add\_labor. Shopmonkey: POST /v3/order/:orderId/service, then POST /v3/order/:orderId/service/:serviceId/labor.
- `shopmonkey_apply_canned_service`: Apply a canned service to an order. Copy a saved canned service onto an existing work order in one vendor request, including its labor, parts and fees. Use shopmonkey\_list\_canned\_services for cannedServiceId. Creates a new service each time; check shopmonkey\_list\_order\_services before retrying an uncertain result. Shopmonkey: POST /v3/order/:orderId/service with fromCannedServiceId.
- `shopmonkey_add_fee`: Add a flat fee to a service. Add a fixed-cent fee/surcharge to an existing work order service, e.g. amountCents: 3000 for a $30 fuel or on-site fee. Uses the vendor's FixedCents fee type, not a labor line. Get serviceId with shopmonkey\_list\_order\_services. Each call creates a fee; check the service before retrying an uncertain result.
- `shopmonkey_send_message`: Send a customer SMS or email. Send a free-form customer message by Email, SMS or All through Shopmonkey messaging. This sends the supplied text without sharing an estimate or changing order authorization. Contact ids must belong to customerId; omitted ids use the primary or only contact (or the selected order contact when orderId is given). Optional orderId must belong to this customer. Returns message delivery statuses; creation does not guarantee delivery. Shopmonkey: GET /v3/customer/:id, optionally GET /v3/order/:id, then POST /v3/message.
- `shopmonkey_add_labor`: Add a labor line to a service. Add a labor line (name, hours, hourly rate in cents, technician) to a service on a work order. Get the service id with shopmonkey\_list\_order\_services; to start a new service, use shopmonkey\_add\_service.
- `shopmonkey_send_estimate`: Send an estimate for customer authorization. Share a work order's estimate through Shopmonkey messaging by Email, SMS or All. Reads the order and customer, enables customer authorization on the order, then creates an Order share message. This requests the customer's approval; it does not record approval. Supply the message text. Contact ids must belong to the order's customer; omitted ids use the order's selected contact, the primary contact, or the only contact. Returns Shopmonkey's message and delivery statuses (creation does not guarantee delivery). Invoiced or deleted orders cannot be sent.
- `shopmonkey_add_part`: Add a part to a work order service. Add a part line to an existing service on a work order. Use shopmonkey\_list\_order\_services for serviceId and shopmonkey\_search\_inventory\_parts for inventoryPartId. Prices are per unit in cents; quantity may be fractional. Inventory reservation and reduction happen only if explicitly requested. Returns data.part with the new part id. This does not create or fulfill a vendor purchase order: those writes are not documented in Shopmonkey's public API.
- `shopmonkey_delete_service`: Remove a work order service and its lines. Preview then remove one service and all its labor, parts, fees, tires and subcontract lines. Show the cascade preview before confirming with its fingerprint. Refuses authorized/invoiced/paid/archived/deleted/read-only orders, orders with payments or a non-Unlocked invoiceLockState, authorized services, and parts or tires that are reserved, reduced inventory (inventoryStatus InventoryReduced) or link a purchase order or transfer. A plain inventory catalog link (inventoryPartId) does not block. Verifies absence after deletion.
- `shopmonkey_delete_labor`: Remove a labor line. Preview then remove one labor line belonging to this work order service. Show the preview, then confirm with its fingerprint. Refuses authorized/invoiced/paid/archived/deleted/read-only orders, orders with payments or a non-Unlocked invoiceLockState, and authorized services. Verifies absence.
- `shopmonkey_delete_part`: Remove a part line. Preview then remove one part line belonging to this work order service. Show the preview, then confirm with its fingerprint. Refuses authorized/invoiced/paid/archived/deleted/read-only orders, orders with payments or a non-Unlocked invoiceLockState, authorized services, and parts that are reserved, reduced inventory (inventoryStatus InventoryReduced) or link a purchase order or transfer. A plain inventory catalog link (inventoryPartId) does not block. Verifies absence.

### Your UsefulAPI plan (4)

- `shopmonkey_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shopmonkey_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shopmonkey tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shopmonkey_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shopmonkey (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shopmonkey_cancel_subscription`: Cancel the paid plan. Cancel every paid Shopmonkey subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shopmonkey\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shopmonkey in Claude or ChatGPT?

List work orders with their status and technicians. Find a customer, their vehicles and service history. Check which parts are in stock. Add a customer and vehicle and open a work order. Check the calendar or book an appointment. Move a work order to another status or edit it. See [what you can do](https://usefulapi.io/shopmonkey/#uses) for the details.

### Is this an official Shopmonkey product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shopmonkey. The server calls the Shopmonkey API with your own Shopmonkey access, so it sees only the data that your account can see.

### How do I connect Shopmonkey to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shopmonkey by UsefulAPI** and the URL `https://shopmonkey.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shopmonkey API key**. Then turn on **Shopmonkey by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shopmonkey https://shopmonkey.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shopmonkey/#connect).

### How do I connect Shopmonkey to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shopmonkey by UsefulAPI** and the URL `https://shopmonkey.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shopmonkey API key**. Then install **Shopmonkey by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shopmonkey MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shopmonkey API key**. See [Before you connect](https://usefulapi.io/shopmonkey/#setup) for where to find it.

### Do I put my Shopmonkey key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shopmonkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shopmonkey credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shopmonkey API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shopmonkey.

### Can the AI change my Shopmonkey data?

Yes, if you approve it. 21 of the 47 Shopmonkey tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shopmonkey_usage_status` is free). They do not change the limits of the Shopmonkey API, which still apply. Each subscription covers this Shopmonkey server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shopmonkey_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shopmonkey_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shopmonkey_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shopmonkey tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shopmonkey_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shopmonkey MCP server page](https://usefulapi.io/shopmonkey/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
