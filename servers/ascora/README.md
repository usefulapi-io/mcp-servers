# Ascora MCP server

> Read customers, quotes, jobs, bookings and price list; create quotes, jobs and bookings in Ascora. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ascora).

- Server URL: https://ascora.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ascora/

## Connect Ascora to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ascora by UsefulAPI, URL https://ascora.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ascora%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fascora.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ascora https://ascora.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ascora@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ascora by UsefulAPI' https://ascora.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ascora --url https://ascora.usefulapi.io/mcp`, then `codex mcp login ascora`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ascora by UsefulAPI, URL https://ascora.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ascora by UsefulAPI, URL https://ascora.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ascora.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ascora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Ascora under **Administration -\> API Settings -\> Generate New API Key**, then copy it. Generating a new key disconnects anything using the previous one. Your key is used only to call the Ascora API on your behalf; it is never shown to anyone.

## Example requests

- Which quotes have been sent to customers but not yet accepted?
- Show me the jobs that are completed but not yet invoiced.
- Who is booked on the schedule next week?
- Create a quote for customer Acme Plumbing with two hours of the Standard labour role.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ascora server only.

## Tools (32)

### Read only (20)

- `ascora_list_customers`: List customers. Search Ascora customers (sites and billing customers): id, number, name, contact, email, phone, addresses, on-hold flags, customer type, lead source, billing customer and assigned user.
- `ascora_get_customer`: Get customer. One Ascora customer by id (GUID from ascora\_list\_customers), including custom fields.
- `ascora_list_contacts`: List contacts. Search contacts across all customers by name, email or phone.
- `ascora_list_customer_contacts`: List contacts of a customer. All contacts of one customer, with role and default-contact flag.
- `ascora_list_supplies`: List supplies (price list). Search the inventory price list: materials and services with part number, description, cost, sell price ex/inc tax, supplier, categories and reorder flags. Use the supply id to add items to quotes.
- `ascora_list_kits`: List kits. Search kits (bundles of supplies and labour) with part number, description, markup, sell price and pricing method.
- `ascora_list_categories`: List inventory categories. Inventory categories (Category 1 or 2, top-level or sub-categories) used to filter supplies and kits.
- `ascora_list_labour_roles`: List labour roles. Labour roles with their hourly rate ex tax, ordered by name. Use the role id to add labour to a quote.
- `ascora_list_quotes`: List quotes. Search quotes: number, name, status, date, totals ex/inc tax, pricing method, job type and site/billing customer. Status defaults to OPEN (in progress or sent) when omitted.
- `ascora_get_quote`: Get quote. One quote by its full number (e.g. Q57): status, dates, totals, pricing method, addresses, job type, customers and custom fields.
- `ascora_list_jobs`: List jobs. Search jobs: number, name, status, totals, pricing method, job type, site/billing customer, secondary status and pipeline phase. Status defaults to OPEN when omitted.
- `ascora_get_job`: Get job. One job by its full number (e.g. J112): status, dates, totals, pricing method, job type, customers, secondary status and pipeline phase. A deleted job reads as not found.
- `ascora_get_job_labour`: Get job labour. Labour lines on a job: role, hours, hourly rate, totals, staff member, chargeable and invoiced flags.
- `ascora_get_job_timesheets`: Get job timesheets. Timesheet entries on a job: staff member, start/end, hours, meal break and payroll-sent flag (pay and cost rates are not returned).
- `ascora_list_bookings`: List bookings (schedule). Search the schedule: bookings of jobs, quotes and activities with staff member, start/end, notes, arrival window and the job or quote they belong to. Archived bookings are excluded unless include\_archived.
- `ascora_get_booking`: Get booking. One booking by id: type, times (local and UTC), staff member, job/quote/activity, customers, address, notes, arrival window, rates and reminder flags.
- `ascora_list_activity_types`: List activity types. Activity types that non-job bookings (training, leave-style activities, etc.) can be made with.
- `ascora_list_users`: List staff users. Staff users of the Ascora company (archived users excluded): id, name, email, mobile, job title, team, scheduler group, licence and access flags. Pay rates are not returned.
- `ascora_list_suppliers`: List suppliers. Search suppliers by name, supplier number or exact business number (ABN).
- `ascora_list_supplier_invoices`: List supplier invoices. Search supplier invoices and credit notes: supplier, dates, tracking number, lines and totals.

### Changes data (8)

- `ascora_create_enquiry`: Create enquiry (lead). WRITE: create a new enquiry (lead) in Ascora. Every call creates another enquiry (not idempotent; Ascora allows 500 enquiries an hour per company), so do not repeat it. Needs at least a name, company, email, phone or mobile.
- `ascora_create_customer`: Create customer. WRITE: create a new customer (site or billing) in Ascora. Always creates a new record (it never updates an existing customer), so search with ascora\_list\_customers first to avoid duplicates. A customer type or lead source name that does not exist is created.
- `ascora_add_note`: Add note. WRITE: add a note to an enquiry, job, quote, invoice or customer (the entity must already exist). Notes cannot be edited or removed through this server, and every call adds another note.
- `ascora_create_quote`: Create quote. WRITE: create a new quote (status In Progress; it is NOT sent to the customer) for a site customer, optionally with supplies, kits and labour from the price list. Ids that Ascora cannot find are skipped silently when creating, so check the totals in the reply. Every call creates another quote.
- `ascora_update_quote_status`: Update quote status. WRITE: change a quote's status to IN-PROGRESS, SENT-TO-CUSTOMER, LOST or WON. WON converts the quote into a new Job (the same as ascora\_convert\_quote\_to\_job; a second WON returns the existing job). Ascora's reference documents only a status change, not an email to the customer.
- `ascora_convert_quote_to_job`: Convert quote to job. WRITE: convert a quote into a Job (what Convert to Job does in Ascora): supplies, labour, notes, bookings and attachments carry over and the quote is marked converted. Never forces a new job: a variation quote is added onto its original job, a quote whose job still exists is reconnected to it, and a quote already converted is refused with a message naming the existing job. Specify the parent quote number, not a section.
- `ascora_create_job`: Create job. WRITE: create a new job for a site customer (it never updates an existing job). Every call creates another job; add work with a quote or in Ascora. The job is not booked and nothing is sent to the customer.
- `ascora_create_booking`: Create booking. WRITE: schedule staff on a job or a quote (give exactly one of job\_number / quote\_number). One booking is created per staff member and the job or quote moves to Booked; the bookings show on the Scheduler and the staff mobile apps, and Ascora's own reminder settings may notify the customer or staff. Repeating the identical request returns the existing booking. By default a clash with another booking or leave refuses the whole request (reject\_conflicts).

### Your UsefulAPI plan (4)

- `ascora_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ascora_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ascora tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ascora_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ascora (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ascora_cancel_subscription`: Cancel the paid plan. Cancel every paid Ascora subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ascora\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ascora in Claude or ChatGPT?

Find quotes that wait for a customer answer. Check completed jobs before invoicing. See who is booked on the schedule. Build a quote from the price list. Add a new customer or enquiry with a note. Win a quote and book staff on the job. See [what you can do](https://usefulapi.io/ascora/#uses) for the details.

### Is this an official Ascora product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ascora. The server calls the Ascora API with your own Ascora access, so it sees only the data that your account can see.

### How do I connect Ascora to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ascora by UsefulAPI** and the URL `https://ascora.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ascora API key**. Then turn on **Ascora by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ascora https://ascora.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ascora/#connect).

### How do I connect Ascora to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ascora by UsefulAPI** and the URL `https://ascora.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ascora API key**. Then install **Ascora by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ascora MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ascora API key**. See [Before you connect](https://usefulapi.io/ascora/#setup) for where to find it.

### Do I put my Ascora key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ascora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ascora credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ascora API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ascora.

### Can the AI change my Ascora data?

Yes, if you approve it. 8 of the 28 Ascora tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ascora_usage_status` is free). They do not change the limits of the Ascora API, which still apply. Each subscription covers this Ascora server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ascora_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ascora_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ascora_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ascora tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ascora_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ascora MCP server page](https://usefulapi.io/ascora/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
