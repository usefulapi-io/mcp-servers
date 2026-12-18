# OutSmart MCP server

> Read work orders, invoices and receivables; create work orders and customers in OutSmart. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OutSmart).

- Server URL: https://outsmart.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/outsmart/

## Connect OutSmart to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OutSmart by UsefulAPI, URL https://outsmart.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OutSmart%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foutsmart.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http outsmart https://outsmart.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install outsmart@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OutSmart by UsefulAPI' https://outsmart.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add outsmart --url https://outsmart.usefulapi.io/mcp`, then `codex mcp login outsmart`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OutSmart by UsefulAPI, URL https://outsmart.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OutSmart by UsefulAPI, URL https://outsmart.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://outsmart.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Token** and **Software token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your account needs the paid **Custom API Connection** license: order it in the OutSmart BackOffice under **License Manager → Integrations**, then copy the token and the software token from the connection settings. One connection reaches one administration. Delete or renew the connection in OutSmart to revoke access.

## Example requests

- Which work orders are completed in the field but not yet handled by the office?
- What is Jan scheduled for this week, and which orders are still open?
- Which customers owe us the most, and which invoices are more than 30 days overdue?
- Create a maintenance work order for customer 1042 next Tuesday at 09:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OutSmart server only.

## Tools (21)

### Read only (14)

- `outsmart_list_workorders`: List work orders. List OutSmart work orders (werkbonnen) with status, schedule, customer, employee and type of work. Filters run at OutSmart and are combined with AND; dates of the scheduled work (work\_date\_from/to) are checked here on the returned orders. OutSmart has no paging, so narrow the request (status, modified\_since, customer or employee) on large accounts. Status: Klaargezet = ready for a device, Opgehaald = on a device, Ingepland = planned, Compleet = done in the field, waiting for the office, Afgehandeld = handled by the office. This tool never changes a status (it sends update\_status=false).
- `outsmart_get_workorder`: Get a work order. Get one OutSmart work order in full: customer and invoice address, descriptions, work periods (hours), materials, photos, documents, forms, objects and the PDF link. Give row\_id (the Id from outsmart\_list\_workorders) or workorder\_no. The signature image is left out (has\_signature says whether one exists). Never changes the status (update\_status=false).
- `outsmart_list_relations`: List relations (customers). List OutSmart relations (customers and leads) with debtor number, contact, address and status. search matches the name (contains). Filters run at OutSmart and are combined with AND.
- `outsmart_list_projects`: List projects. List OutSmart projects with code, customer debtor number, status, dates and progress.
- `outsmart_list_employees`: List employees. List OutSmart employees with number, name, contact details, warehouse and vehicle.
- `outsmart_list_hours`: List timesheet hours. List timesheet hour rows (date, start, end, break, hours, hour type, billable, approval status, linked order and project). Filters run at OutSmart and are combined with AND.
- `outsmart_list_invoices`: List invoices. List invoices made in OutSmart with number, type (DEBIT, CREDIT, CONCEPT\_\*), status (OPEN, PAYED, OVERDUE, REMINDER\_1-3…), dates, amounts incl./excl. VAT and the amount paid (inv\_balance). Filters are combined with AND; OutSmart takes one filter per call, so the first one given (debtor, then status, type, dates) runs at OutSmart and the others are applied to the returned rows.
- `outsmart_get_invoice`: Get an invoice. Get one OutSmart invoice with its lines, debtor details and the PDF and UBL links. GET /invoices/ filtered on inv\_id.
- `outsmart_list_quotations`: List quotations. List quotations (offertes) made in OutSmart with number, status, dates, debtor and reference. Filters are combined with AND; the first one given (debtor, then status, dates) runs at OutSmart and the others are applied to the returned rows.
- `outsmart_list_materials`: List materials. List OutSmart materials (articles) with code, description, price and unit. search matches code or description.
- `outsmart_list_objects`: List objects (installations). List OutSmart objects: installations and equipment at customer sites, with brand, model, serial number, installation, inspection and warranty dates. Filter by customer debtor number or search brand/model/serial/code.
- `outsmart_list_workstatusses`: List work statuses. List the custom work status codes and names of the account (used in work order filters and when creating orders).
- `outsmart_list_worktypes`: List work types. List the work types of the account with description, default planning minutes and active flag.
- `outsmart_receivables_report`: Receivables aging report. Currently open (unpaid) OutSmart invoices by customer or by age: open amount = amount incl. VAT minus payments registered (inv\_balance), in cents. Age buckets from the due date: not\_due, 1-30, 31-60, 61-90, 90+ days, no\_due\_date. Only final DEBIT invoices count; concepts and credit invoices are counted in left\_out (credits are not netted). One currency per report (the largest, or the one you name); other currencies are listed in other\_currencies. Customer rows are sorted by overdue amount, highest first; most\_overdue\_invoices lists the 10 oldest overdue invoices. Reads GET /invoices/ (status not PAYED) in one call. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (3)

- `outsmart_create_workorder`: Create a work order. Create ONE new work order in OutSmart. The work order number must be new: this tool checks first and refuses an existing number, because OutSmart's endpoint would otherwise update that order (OutSmart has no create-only call, so a parallel create of the same number in the same moment is not caught). Invoice address fields default to the customer fields. Dates are YYYY-MM-DD and are sent in OutSmart's d-m-Y format.
- `outsmart_mark_workorder_processed`: Mark a completed work order as handled. Mark ONE completed work order (status Compleet) as handled by the office (Afgehandeld), after it was processed (for example invoiced). OutSmart then no longer lists it among completed orders. The tool checks that the status is Compleet first and refuses any other status. OutSmart's API has no way to move it back. GET /GetWorkorder/ with update\_status=true.
- `outsmart_create_relation`: Create a relation (customer). Create ONE new relation (customer or lead) in OutSmart. The debtor number must be new: this tool checks first and refuses an existing number, because OutSmart's endpoint would otherwise update that relation (OutSmart has no create-only call, so a parallel create of the same number in the same moment is not caught).

### Your UsefulAPI plan (4)

- `outsmart_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `outsmart_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OutSmart tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `outsmart_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OutSmart (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `outsmart_cancel_subscription`: Cancel the paid plan. Cancel every paid OutSmart subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run outsmart\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OutSmart in Claude or ChatGPT?

Find completed work orders the office has not handled. Check the planned work for one employee. See which customers owe the most. Create a work order for a customer. Add a new customer to OutSmart. Mark a completed work order as handled. See [what you can do](https://usefulapi.io/outsmart/#uses) for the details.

### Is this an official OutSmart product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OutSmart. The server calls the OutSmart API with your own OutSmart access, so it sees only the data that your account can see.

### How do I connect OutSmart to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OutSmart by UsefulAPI** and the URL `https://outsmart.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Token** and **Software token**. Then turn on **OutSmart by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http outsmart https://outsmart.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/outsmart/#connect).

### How do I connect OutSmart to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OutSmart by UsefulAPI** and the URL `https://outsmart.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Token** and **Software token**. Then install **OutSmart by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OutSmart MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Token** and **Software token**. See [Before you connect](https://usefulapi.io/outsmart/#setup) for where to find them.

### Do I put my OutSmart key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Token** and **Software token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OutSmart credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OutSmart API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OutSmart.

### Can the AI change my OutSmart data?

Yes, if you approve it. 3 of the 17 OutSmart tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`outsmart_usage_status` is free). They do not change the limits of the OutSmart API, which still apply. Each subscription covers this OutSmart server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `outsmart_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `outsmart_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `outsmart_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OutSmart tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `outsmart_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OutSmart MCP server page](https://usefulapi.io/outsmart/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
