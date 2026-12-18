# Zenbooker MCP server

> Read Zenbooker jobs, customers, invoices and timeslots; add customers and job notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zenbooker).

- Server URL: https://zenbooker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zenbooker/

## Connect Zenbooker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zenbooker by UsefulAPI, URL https://zenbooker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zenbooker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzenbooker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zenbooker https://zenbooker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zenbooker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zenbooker by UsefulAPI' https://zenbooker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zenbooker --url https://zenbooker.usefulapi.io/mcp`, then `codex mcp login zenbooker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zenbooker by UsefulAPI, URL https://zenbooker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zenbooker by UsefulAPI, URL https://zenbooker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zenbooker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenbooker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Zenbooker → **Settings → Developers → API** → **Create API Key**. A Zenbooker key has full access to the account. Your key is used only to call the Zenbooker API on your behalf; it is never shown to anyone.

## Example requests

- What jobs are scheduled for tomorrow and who is assigned to each?
- Find the customer with phone 555-0134 and show their past jobs.
- Which invoices are still unpaid this month?
- What time slots are open in my Downtown territory next week for a 2-hour cleaning?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Zenbooker server only.

## Tools (25)

### Read only (19)

- `zenbooker_list_jobs`: List jobs. List jobs (booked appointments), by start time by default, with filters: customer id, assigned team member id, territory id, recurring booking id, status, canceled flag, creation time and scheduled start window. Returns { results, count, has\_more, next\_cursor }; pass next\_cursor as cursor for the next page.
- `zenbooker_get_job`: Get job. One job by id: appointment time, status, customer, service address, services and fields, assigned providers, notes and invoice summary.
- `zenbooker_list_recurring_bookings`: List recurring bookings. List recurring bookings (repeating job series), by status (active or canceled), customer id, assigned team member id, territory id or creation time. Max 40 per page. Returns { results, count, has\_more, next\_cursor }.
- `zenbooker_get_recurring_booking`: Get recurring booking. One recurring booking by id: first job date, job count, time slot, status, territory, service, pricing and its job ids.
- `zenbooker_list_customers`: List customers. List or search customers by name, email or phone, by creation time, or by default address near a place (location + radius in miles). Returns { results, count, has\_more, next\_cursor }.
- `zenbooker_get_customer`: Get customer. One customer by id: contact details, notes, addresses, job and recurring booking ids and linked Stripe customer.
- `zenbooker_list_invoices`: List invoices. List invoices, optionally by status (draft, unpaid, partial\_paid, paid, void), customer id, territory id or creation time. Each invoice has line items, totals, amount paid and due and its transactions. Returns { results, count, has\_more, next\_cursor }.
- `zenbooker_get_invoice`: Get invoice. One invoice by id: recipient, line items, discounts, tax, totals, amount paid and due, status and transactions.
- `zenbooker_list_transactions`: List transactions. List payment transactions, optionally by type (stripe\_payment, external\_transaction), payment method, status (succeeded, failed, voided), customer id, territory id, creation time or payment date. Returns { results, count, has\_more, next\_cursor }.
- `zenbooker_get_transaction`: Get transaction. One payment transaction by id: status, type, method, amount, invoice and customer ids, Stripe references.
- `zenbooker_list_services`: List services. List the services a business offers, with pricing method, base price and duration, option sections and recurring frequencies.
- `zenbooker_get_service`: Get service. One service by id: pricing, duration, option sections and their options.
- `zenbooker_list_territories`: List service territories. List the service territories (areas a business serves) with timezone, service area, providers and operating hours. Use the ids to filter jobs and invoices or to look up time slots.
- `zenbooker_get_territory`: Get service territory. One service territory by id.
- `zenbooker_list_team_members`: List team members. List team members (staff and service providers) with role, status, assigned territories, skill tags and work hours. Use the ids to filter jobs by assigned provider.
- `zenbooker_get_team_member`: Get team member. One team member by id: contact details, role, status, territories, skill tags and work hours.
- `zenbooker_list_service_requests`: List service requests. List incoming service requests (booking requests and quote requests) with status, customer, territory, duration, requested dates, services and pricing. Returns { results, count, has\_more, next\_cursor }.
- `zenbooker_check_service_area`: Check service area. Check whether a location is inside the business's service area: returns in\_service\_area, the matching territory and other territories that serve it (or the closest territory when it is outside every area). Give a postal code, an address, or lat + lng.
- `zenbooker_get_timeslots`: Get available time slots. Available booking time slots for a service territory, grouped by day (days\[\].timeslots\[\] with start, end and id). Needs the territory id (zenbooker\_list\_territories or zenbooker\_check\_service\_area) and the service duration in minutes.

### Changes data (2)

- `zenbooker_add_job_note`: Add a note to a job. WRITE: add an internal note (text) to a job. Notes are appended, never replaced, and cannot be deleted through this server, so check the job first.
- `zenbooker_create_customer`: Create customer. WRITE: create a new customer record in Zenbooker (name required; phone and email optional). It does not look for an existing customer, so search with zenbooker\_list\_customers first to avoid duplicates.

### Your UsefulAPI plan (4)

- `zenbooker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zenbooker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zenbooker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zenbooker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zenbooker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zenbooker_cancel_subscription`: Cancel the paid plan. Cancel every paid Zenbooker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zenbooker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zenbooker in Claude or ChatGPT?

See scheduled jobs and who is assigned. Find a customer and their jobs. Find unpaid invoices and failed payments. Find open time slots for a service area. Review incoming booking and quote requests. Add a customer or a note on a job. See [what you can do](https://usefulapi.io/zenbooker/#uses) for the details.

### Is this an official Zenbooker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zenbooker. The server calls the Zenbooker API with your own Zenbooker access, so it sees only the data that your account can see.

### How do I connect Zenbooker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zenbooker by UsefulAPI** and the URL `https://zenbooker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zenbooker API key**. Then turn on **Zenbooker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zenbooker https://zenbooker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zenbooker/#connect).

### How do I connect Zenbooker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zenbooker by UsefulAPI** and the URL `https://zenbooker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zenbooker API key**. Then install **Zenbooker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zenbooker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zenbooker API key**. See [Before you connect](https://usefulapi.io/zenbooker/#setup) for where to find it.

### Do I put my Zenbooker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenbooker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zenbooker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zenbooker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zenbooker.

### Can the AI change my Zenbooker data?

Yes, if you approve it. 2 of the 21 Zenbooker tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zenbooker_usage_status` is free). They do not change the limits of the Zenbooker API, which still apply. Each subscription covers this Zenbooker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zenbooker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zenbooker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zenbooker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zenbooker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zenbooker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zenbooker MCP server page](https://usefulapi.io/zenbooker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
