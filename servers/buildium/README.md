# Buildium MCP server

> Read Buildium properties, units, leases, tenants, balances and bills; manage work orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Buildium).

- Server URL: https://buildium.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/buildium/

## Connect Buildium to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Buildium by UsefulAPI, URL https://buildium.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Buildium%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbuildium.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http buildium https://buildium.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install buildium@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Buildium by UsefulAPI' https://buildium.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add buildium --url https://buildium.usefulapi.io/mcp`, then `codex mcp login buildium`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Buildium by UsefulAPI, URL https://buildium.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Buildium by UsefulAPI, URL https://buildium.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://buildium.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An administrator first enables the API in Buildium → **Settings → Application settings → Api settings** (toggle Open API), then creates a key under **Settings → Developer Tools → Create API Key**, choosing which data it may read. The secret is shown only once, at creation. Keys are environment-bound: pick Sandbox for a sandbox account's key. Your credentials are used only to call the Buildium API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which tenants currently owe rent, and how overdue are they?
- Which open work orders are high priority right now?
- List the leases for my properties and when each one ends.
- Which to-do tasks are still open and due this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Buildium server only.

## Tools (39)

### Read only (25)

- `buildium_list_rental_properties`: List rental properties. List rental properties (buildings) with address, unit count, type/subtype and manager. Filter by location (city/state contains), type, subtype, status, rental owner or property ids.
- `buildium_get_rental_property`: Get a rental property. Fetch one rental property by id.
- `buildium_list_rental_units`: List rental units. List rental units with unit number, bedrooms/bathrooms, size, market rent and whether each unit is listed or occupied. Filter by property.
- `buildium_get_rental_unit`: Get a rental unit. Fetch one rental unit by id.
- `buildium_list_rental_owners`: List rental owners. List rental owners (the landlords you manage for) with contact details, management-agreement dates and the property ids they own.
- `buildium_list_leases`: List leases. List leases with unit, dates, lease type/status, current tenants, rent/deposit account details and eviction flag. Filter by property, owner, unit number, tenant name, dates, lease type or status (Active/Past/Future). Sort by a scalar returned lease field, e.g. LastUpdatedDateTime desc,Id asc or LeaseToDate asc,Id asc; nested fields, Name, Rent and LastUpdated are not supported.
- `buildium_get_lease`: Get a lease. Fetch one lease by id, including tenants, cosigners, account details and move-out data.
- `buildium_list_outstanding_balances`: List lease outstanding balances. Delinquency report: leases that owe money, with aged buckets (0-30, 31-60, 61-90, 90+ days), total balance, past-due-email and eviction-pending dates. Leases with zero or credit balances are not returned.
- `buildium_rent_roll_report`: Rent roll and delinquency report. Rent roll per property, computed here in ONE call from Buildium's rentals, units, active leases and outstanding balances: units, occupied and vacant units, occupancy %, active leases, monthly rent of the active leases, market rent of the vacant units, money owed by age (0-30, 31-60, 61-90, over 90 days, as Buildium ages it), delinquent and eviction-pending leases, and leases that end within ending\_within\_days. Rows are sorted by money owed, then vacant units; plus totals, the 25 leases that owe the most and the 25 leases that end first. A unit is occupied when an active lease names it (else Buildium's IsUnitOccupied). Without property\_ids it covers the active properties. A lease without rent details counts in leases\_without\_rent. Amounts are in the account's currency. Reads at most 10,000 records per list; complete is false when a list had more. Buildium: GET /v1/rentals, /v1/rentals/units, /v1/leases?leasestatuses=Active, /v1/leases/outstandingbalances. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `buildium_list_lease_transactions`: List lease transactions. Read a lease's ledger: charges, payments, credits, refunds, deposits and other transactions with date, type, total amount and journal lines. Read-only: this tool never writes. The one lease charge write is buildium\_create\_lease\_charge.
- `buildium_list_tenants`: List tenants. List rental tenants with contact details, emergency contact, address and leases. Filter by name, email, phone, unit number, property, owner, unit ids or lease term status.
- `buildium_get_tenant`: Get a tenant. Fetch one rental tenant by id.
- `buildium_list_applicants`: List applicants. List rental applicants with contact details, status and their applications. Filter by application status, unit, name, email, submission date or entity.
- `buildium_list_work_orders`: List work orders. List work orders with title, status, priority, due date, vendor, amount, line items, linked task and bill ids. Filter by entity, status, priority, task type, unit, vendor, assignee, dates, amount, billed flag or title. Supply entity\_type with entity\_id (Rental for a property); statuses refer to the associated task. Dates must be YYYY-MM-DD, and each from value must be at most its to value. orderby accepts top-level work-order fields such as Id, DueDate, Title, Status or Amount, with optional asc/desc and comma-separated secondary fields. Include Id as a tie breaker for stable pagination. CreatedDateTime and LastUpdatedDateTime are not work-order fields.
- `buildium_get_work_order`: Get a work order. Fetch one work order by id.
- `buildium_list_tasks`: List tasks. List all tasks/requests — contact requests, resident requests, rental owner requests and to-dos — with category, property, unit, requester, assignee, status, priority and due date.
- `buildium_list_vendors`: List vendors. List vendors (contractors, suppliers) with contact details, category, insurance and default expense GL account. Filter by name, email, phone, website, status or insurance expiration.
- `buildium_list_bills`: List bills. List vendor bills (accounts payable) with dates, memo, vendor, linked work order, reference number, approval status and lines. Read-only. Buildium rejects a bill list without a paid filter, so pass paid\_status. Left out, it is Unpaid, or Paid when paid dates are given, and the result says so. Open bills: paid\_status Unpaid. Paid bills: paid\_status Paid with paid\_date\_from and paid\_date\_to. All bills of a property: both statuses, each paged to the end (next offset), paid dates split by year. paid\_status Any sends no status filter and needs both paid dates (bills whose paid date is in that period, any status). Supply entity\_type with entity\_id (Rental for a property). paid\_date\_from/to filter the payment date, not the bill or due date, and must be YYYY-MM-DD with from at most to; send both together. Keep paid\_date\_to at most 365 days after paid\_date\_from (Buildium rejects longer ranges); split a longer period into one call per calendar year. For sorting use bill fields such as Date, DueDate, PaidDate or Id.
- `buildium_list_gl_accounts`: List general ledger accounts. List the chart of accounts: GL accounts with number, name, type/subtype, sub-accounts and bank/credit-card flags. Useful for finding the gl\_account\_id for work order line items.
- `buildium_list_files`: List files. List documents stored in Buildium (Documents \> Files): title, description, category, file name, size, content type, upload time and the record each file belongs to. Filter by record (e.g. a rental owner's or property's documents such as an executed management agreement), category (buildium\_list\_file\_categories), text in the title or description, or upload date. Use buildium\_get\_file to read one. Needs the API key permission Documents \> Files: View.
- `buildium_list_file_categories`: List file categories. List the account's file categories (id, name), e.g. to find the category id of owner agreements for buildium\_list\_files. Needs Documents \> Files: View.
- `buildium_get_file`: Get a file. Open one Buildium document (id from buildium\_list\_files). Returns a secure download link that expires 5 minutes after this call and, when include\_content is true (default), the file itself so you can read it: a PDF as its text, a JPEG/PNG/GIF/WebP image as image content (up to 3 MB), up to 10 MB. Other types (Word, Excel ...) and larger files return the link only, with the reason. Changes nothing in Buildium. Needs Documents \> Files: View. Buildium: POST /v1/files/{fileId}/downloadrequest, then the link.
- `buildium_list_gl_transactions`: List general ledger transactions. Read general ledger transactions (bills, checks, payments, deposits, journal entries, owner contributions and draws ...) in a date range for the given GL accounts, optionally only those with journal lines for one rental property (and unit), rental owner or association: date, type, total, payee/payment detail and journal lines with GL account, amount and accounting entity. This is the property-level accounting ledger. Buildium's API has no owner statement report; build an owner summary from these transactions. gl\_account\_ids is required by Buildium: get the ids from buildium\_list\_gl\_accounts (e.g. every Income and Expense account). Read-only. Needs Accounting \> General Ledger Transactions: View.
- `buildium_list_associations`: List associations. List community/HOA associations with address, manager, reserve, fiscal year and operating bank account.
- `buildium_list_mailing_templates`: List mailing templates. List mailing templates: id, name, description and recipient type. Use a Tenants template id for buildium\_send\_tenant\_email.

### Changes data (10)

- `buildium_create_work_order`: Create a work order. Create a work order for a vendor. Attach it to an existing task (task\_id) or create a new task with it (task: title, priority, status, assigned staff user, optional due date/property/unit). vendor\_id and entry\_allowed are required. Line items are optional (quantity x unit price, optional GL account).
- `buildium_update_work_order`: Update a work order. Update a work order's details. Buildium's PUT replaces the whole record, so this reads the current work order first and only changes the fields you pass — everything else (including line items and entry contacts) is preserved. Passing line\_items REPLACES all existing line items. Status/priority/due date live on the linked task. Buildium: GET then PUT /v1/workorders/{workOrderId}.
- `buildium_create_todo_task`: Create a to-do task. Create an internal to-do task assigned to a staff user, optionally tied to a property/unit and category, with a due date.
- `buildium_update_todo_task`: Update a to-do task. Update a to-do task — change status (e.g. mark Completed), priority, assignee, due date, title or category, optionally with an update message. Buildium's PUT replaces the whole record, so this reads the current task first and only changes the fields you pass. Buildium: GET then PUT /v1/tasks/todorequests/{toDoTaskId}.
- `buildium_update_request`: Update a resident, contact or owner request. Update a resident, contact or rental owner request: post an update message and change its status (e.g. Completed or Closed), priority, assignee, due date, title or category. Take request\_type and the id from buildium\_list\_tasks (TaskType and Id). For a to-do task use buildium\_update\_todo\_task. Buildium's PUT replaces the whole record, so this reads the current request first and only changes the fields you pass (a new category\_id without subcategory\_id clears the old subcategory). Buildium has no lock: put all changes to one request in ONE call, never in parallel calls. Buildium may show or notify the update to the person who made the request: show the user the exact message before you send it. Buildium: GET then PUT /v1/tasks/residentrequests|contactrequests|rentalownerrequests/{id}.
- `buildium_create_bill`: Create a bill. WRITE: create a vendor bill (accounts payable). Preview first: without confirm: true nothing is sent and the exact request comes back. Ask the user before you set confirm: true. due\_date must be after date. Each line needs an accounting entity, a GL account and an amount. Buildium does not reject a duplicate reference number, so this refuses a bill with the same reference (or, without one, the same date and total) for the vendor unless allow\_duplicate is true. Confirm with the preview's preview\_hash; a changed input needs a new preview. One approved preview creates at most one bill. Needs the Accounting \> Bills View and Edit permissions.
- `buildium_record_bill_payment`: Record a bill payment. WRITE: record a payment against a vendor bill. MONEY LEAVES THE BANK ACCOUNT. Preview first: without confirm: true nothing is sent, and the preview shows the bill, its existing payments and the exact request. Ask the user before you set confirm: true. Each line pays one bill line id (see list\_bills). A payment with the same entry date and total as an existing payment is refused unless allow\_duplicate is true. A payment larger than what is still open on the bill's GL accounts is refused. Confirm with the preview's preview\_hash; a changed input or a new payment on the bill needs a new preview. One approved preview records at most one payment. Do not send two confirmed payments for one bill at the same time. Needs View and Edit on Accounting \> Bills and Accounting \> Bank Accounts to pay (View alone only reads). Buildium: GET /v1/bills/{billId}, GET and POST /v1/bills/{billId}/payments.
- `buildium_update_file`: Update a file's details. WRITE: change a stored file's title, description or category. Ask the user before you change a file. Buildium's PUT replaces the record, so this reads the file first and keeps every field you do not pass. null clears the description. Buildium requires a title and a category. Do not run two updates on one file at the same time. Needs the Documents \> Files View and Edit permissions. Buildium: GET then PUT /v1/files/{fileId}.
- `buildium_create_lease_charge`: Post a lease charge. WRITE: post a one-time charge to a lease ledger, for example a late fee. The tenant owes this amount. Preview first: without confirm: true nothing is sent and the exact request comes back. Ask the user before you set confirm: true. Each line needs a GL account (not a bank account) and an amount. A charge with the same date and total as an existing charge on the lease is refused unless allow\_duplicate is true. Confirm with the preview's preview\_hash; a changed input or a new charge on the lease needs a new preview. One approved preview posts at most one charge. Needs Rentals \> Lease transactions View and Edit. Buildium: GET /v1/leases/{leaseId}, GET /v1/glaccounts/{id}, GET and POST /v1/leases/{leaseId}/charges.
- `buildium_send_tenant_email`: Email a tenant. WRITE: send one email to one tenant, using a Tenants mailing template (see list\_mailing\_templates). Buildium fills the template; you set only the subject. Preview first: without confirm: true nothing is sent and the recipient and template come back. Ask the user before you set confirm: true. The email goes to the tenant's primary address only. Buildium sends only to current tenants. A tenant who already got an email with the same subject in the last 7 days is refused unless allow\_duplicate is true. Statement and invoice templates are never sent. Confirm with the preview's preview\_hash; a changed input needs a new preview. One approved preview sends at most one email. Needs Communications \> Mailing Templates View and Communication \> Emails View and Edit. Buildium: GET /v1/communications/templates/{id}, GET /v1/leases/tenants/{id}, GET and POST /v1/communications/emails.

### Your UsefulAPI plan (4)

- `buildium_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `buildium_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Buildium tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `buildium_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Buildium (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `buildium_cancel_subscription`: Cancel the paid plan. Cancel every paid Buildium subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run buildium\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Buildium in Claude or ChatGPT?

Find tenants who owe rent. Check which leases end soon. Review open work orders by priority. Create a work order for a vendor. Update to-do tasks and work orders. See [what you can do](https://usefulapi.io/buildium/#uses) for the details.

### Is this an official Buildium product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Buildium. The server calls the Buildium API with your own Buildium access, so it sees only the data that your account can see.

### How do I connect Buildium to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Buildium by UsefulAPI** and the URL `https://buildium.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then turn on **Buildium by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http buildium https://buildium.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/buildium/#connect).

### How do I connect Buildium to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Buildium by UsefulAPI** and the URL `https://buildium.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret** and **Environment**. Then install **Buildium by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Buildium MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret** and **Environment**. See [Before you connect](https://usefulapi.io/buildium/#setup) for where to find them.

### Do I put my Buildium key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Buildium credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Buildium API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Buildium.

### Can the AI change my Buildium data?

Yes, if you approve it. 10 of the 35 Buildium tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`buildium_usage_status` is free). They do not change the limits of the Buildium API, which still apply. Each subscription covers this Buildium server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `buildium_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `buildium_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `buildium_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Buildium tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `buildium_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Buildium MCP server page](https://usefulapi.io/buildium/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
