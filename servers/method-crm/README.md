# Method CRM MCP server

> Query Method CRM customers, leads, activities and invoices; create and update records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Method CRM).

- Server URL: https://method-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/method-crm/

## Connect Method CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Method CRM by UsefulAPI, URL https://method-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Method%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmethod-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http method-crm https://method-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install method-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Method CRM by UsefulAPI' https://method-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add method-crm --url https://method-crm.usefulapi.io/mcp`, then `codex mcp login method-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Method CRM by UsefulAPI, URL https://method-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Method CRM by UsefulAPI, URL https://method-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://method-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Method API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Only a Method **Admin** can create one: sign in to Method, click the blue circle icon (top right) → **Integrations** → **API** → **New**, name it and copy the key at once (it is shown only once). The key acts with that user's permissions and cannot be read-only, so a dedicated user makes its activity easy to track. It is used only to call the Method API on your behalf and is never shown to anyone.

## Example requests

- Which customers and leads were added to Method this week?
- Show every unpaid invoice older than 30 days with the customer's email.
- Log a call note on Acme Landscaping: asked for a quote on spring cleanup.
- Create a lead for Jane Smith, jane@example.com, assigned to me.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Method CRM server only.

## Tools (20)

### Read only (12)

- `method_get_account`: Get API key owner. Who the API key acts as: the Method user behind it (id and name; use the id as an assignee). Also a cheap check that the key works.
- `method_list_tables`: List tables. List every table on this Method account (standard QuickBooks/Xero/Method tables and custom ones) with its source and whether it can be created, updated or deleted. Tables differ per account: call this before querying a table you are unsure of.
- `method_get_table_fields`: Get table fields. The exact field names of a table with type, whether required, creatable and mutable, and for dropdowns the table they reference. Use it to pick `select` fields and to name fields in create/update calls (names are case-sensitive and wrong ones are silently ignored).
- `method_query_records`: Query records. Query any table (Customer, Contacts, Activity, Invoice, Estimate, Item, Users, custom tables ...). Always pass `select`. `filter` uses OData-style syntax: strings in single quotes, dates as '2026-05-26T00:00:00Z' with Z or an offset, operators eq ne lt gt le ge and or not, functions contains(Name,'x') startswith() endswith(); e.g. "BalanceRemaining gt 0 and DueDate lt '2026-10-01T00:00:00Z'". `apply` runs server-side aggregation instead of listing rows, e.g. "aggregate(BalanceRemaining with sum as Outstanding)" or "groupby((Customer), aggregate(Amount with sum as Total))". Default order is RecordID ascending (stable paging); page with next\_skip.
- `method_count_records`: Count records. How many records a table has, optionally matching a filter (same filter syntax as method\_query\_records). Cheap: call it before paging through a big table.
- `method_get_record`: Get record. One record by RecordID from any table. Pass `select` to limit the columns; `expand` names a related CHILD table whose rows are embedded (e.g. InvoiceLine on Invoice; at most 50 rows); a parent such as a contact's Entity is not expanded: read it with its own RecordID (Entity\_RecordID).
- `method_search_customers`: Search customers and leads. Find customers and leads (the Customer table: Customers & Leads in Method) by text in the name or email, by lead/customer type, or list them all. Returns RecordID, name, email, phone, lead flag and status; override `select` for other fields (see method\_get\_table\_fields with table Customer). Page with next\_skip.
- `method_list_contacts`: List contacts. List contacts (people), optionally those of one customer/lead entity (entity\_id = the Customer's RecordID) or matching text in name/email/phone. Returns RecordID, name, email, phone, the entity link and active flag. Use a Contact's RecordID (not the Customer's) when linking activities.
- `method_list_activities`: List activities. List activities (calls, emails, to-dos, notes), newest first. Filter by the entity they belong to, the assigned user or a due-date window. The note text is in Comments. Override `select` for other fields (method\_get\_table\_fields with table Activity).
- `method_list_invoices`: List invoices. List invoices, newest first, optionally only unpaid ones (BalanceRemaining \> 0), one customer's (customer\_id = Customer RecordID) or created since a time. Returns reference number, customer, dates, amount and balance; override `select` for other fields. For totals use method\_query\_records with `apply`.
- `method_list_files`: List files on a record. List the files attached to a record (name, size, who added it, id). Use the id with method\_get\_file\_url.
- `method_get_file_url`: Get file download link. A temporary download link (valid 20 minutes) for an attached file, by the file id from method\_list\_files. The link works without the API key: share it only with someone allowed to see the file.

### Changes data (4)

- `method_create_customer`: Create customer or lead. WRITE: creates a record in Method's Customer table. is\_lead true = a Customer Lead (does not sync to the accounting system); is\_lead false = a full customer, which Method syncs to QuickBooks/Xero (it appears there too). Method also creates the primary Contact; its RecordID is returned as contact\_id when it could be found (use it, not the customer id, to link activities). Name is required (for a person with no company use "First Last"). `extra_fields` sets other fields by their exact names (see method\_get\_table\_fields, table Customer). Not idempotent: calling twice creates two records, so search first (method\_search\_customers).
- `method_create_activity`: Log an activity. WRITE: logs an activity (call, email, to-do, note) on a customer/lead. entity\_id is the Customer RecordID; contact\_id is the Contact RecordID (not the Customer's; method\_list\_contacts finds it). The text goes in Comments. Prefer activity\_type\_id (read it from an existing activity of that type) over the caption activity\_type: a caption that matches zero or several options is silently dropped. Method requires an assignee on standard accounts. The reply re-reads the activity so you can check the links were stored (field names are account-specific; method\_get\_table\_fields with table Activity shows them). It does not email anyone. Not idempotent.
- `method_create_record`: Create a record. WRITE: creates a record in any table that allows it (method\_list\_tables shows canCreate), e.g. Estimate, Invoice, Item, Vendor. For customers/leads and activities use the dedicated tools. Field names are case-sensitive and a wrong one is silently ignored: read them with method\_get\_table\_fields first, and send dropdown links as their `_RecordID` integer. Creating accounting records (Invoice, Estimate, Customer ...) makes Method sync them to QuickBooks/Xero. Child lines (InvoiceLine ...) are not supported here. Not idempotent. Returns the new RecordID.
- `method_update_record`: Update a record. WRITE: changes fields on one record (PATCH: only the fields you pass change). Field names are case-sensitive and Method silently ignores wrong or read-only names, so the reply re-reads the record and shows the stored values of the fields you sent: check them. Linked fields are changed through their `_RecordID` integer field. Updating accounting records (Customer, Invoice ...) makes Method sync the change to QuickBooks/Xero; setting IsLeadStatusOnly to false converts a lead into a synced customer. There is no delete tool.

### Your UsefulAPI plan (4)

- `method_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `method_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Method CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `method_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Method CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `method_cancel_subscription`: Cancel the paid plan. Cancel every paid Method CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run method\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Method CRM in Claude or ChatGPT?

Find customers and leads by name, email or type. List unpaid invoices with the customer's email. Read the calls, emails and notes on a customer. Run a custom query or count on any table. Create a lead or customer and log a call note. Create or update a record in any table. See [what you can do](https://usefulapi.io/method-crm/#uses) for the details.

### Is this an official Method CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Method CRM. The server calls the Method CRM API with your own Method CRM access, so it sees only the data that your account can see.

### How do I connect Method CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Method CRM by UsefulAPI** and the URL `https://method-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Method API key**. Then turn on **Method CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http method-crm https://method-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/method-crm/#connect).

### How do I connect Method CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Method CRM by UsefulAPI** and the URL `https://method-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Method API key**. Then install **Method CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Method CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Method API key**. See [Before you connect](https://usefulapi.io/method-crm/#setup) for where to find it.

### Do I put my Method CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Method API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Method CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Method CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Method CRM.

### Can the AI change my Method CRM data?

Yes, if you approve it. 4 of the 16 Method CRM tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`method_usage_status` is free). They do not change the limits of the Method CRM API, which still apply. Each subscription covers this Method CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `method_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `method_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `method_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Method CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `method_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Method CRM MCP server page](https://usefulapi.io/method-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
