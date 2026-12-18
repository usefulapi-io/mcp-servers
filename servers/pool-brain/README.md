# Pool Brain MCP server

> Read customers, routes, jobs and invoices; create or update customers and add notes in Pool Brain. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pool Brain).

- Server URL: https://pool-brain.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pool-brain/

## Connect Pool Brain to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pool Brain by UsefulAPI, URL https://pool-brain.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pool%20Brain%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpool-brain.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pool-brain https://pool-brain.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pool-brain@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pool Brain by UsefulAPI' https://pool-brain.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pool-brain --url https://pool-brain.usefulapi.io/mcp`, then `codex mcp login pool-brain`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pool Brain by UsefulAPI, URL https://pool-brain.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pool Brain by UsefulAPI, URL https://pool-brain.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pool-brain.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pool Brain ACCESS-KEY**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Ask Pool Brain for an Open API key. A Master API Key can reach several companies; leave COMPANY-ID empty for it. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers have open alerts on their pools right now?
- List the route stop jobs for this week and who is assigned to each route.
- Show all unpaid invoices for the last 30 days.
- Add a note to customer 12345 that the gate code changed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pool Brain server only.

## Tools (28)

### Read only (21)

- `poolbrain_list_companies`: List companies. List the companies a Master API Key can reach, with companyId, name and subscription status. A company key gets an error here.
- `poolbrain_list_users`: List users. List staff users with userId, name, email, role, permissions and active flag.
- `poolbrain_get_billing_defaults`: Get billing defaults. Read the company's billing defaults (terms, tax and invoice settings).
- `poolbrain_list_service_levels`: List service levels. Read service level details, including the pool types linked to each service level.
- `poolbrain_search_customers`: Search customers. Search customers: contact details, addresses and service history. Filter by any field below.
- `poolbrain_list_customer_notes`: List customer notes. List customer notes, optionally for one customer.
- `poolbrain_list_quotes`: List quotes. List quotes with their line items, totals, tax, status and assigned sales rep.
- `poolbrain_get_pool_details`: Get water body details. Read a customer's pool details, including water bodies and their associated data.
- `poolbrain_list_products`: List products and services. List the products and services of the company.
- `poolbrain_list_product_categories`: List product categories. List product and service categories, with child categories up to level 3.
- `poolbrain_list_invoices`: List invoices. List invoices with balance due, customer, dates and payment link.
- `poolbrain_get_invoice_details`: Get invoice details. Read invoice details, including product details, for one invoice or a date window.
- `poolbrain_list_payments`: List payments. List customer payments, with their method and amount.
- `poolbrain_list_one_time_jobs`: List one-time jobs. List one-time jobs with their dates and status.
- `poolbrain_get_one_time_job`: Get one-time job details. Read one-time job details: job title, instructions, notes, inventory used and schedule status.
- `poolbrain_list_route_stop_jobs`: List route stop jobs. List jobs on route stops within a date range.
- `poolbrain_get_route_stop_job`: Get route stop job details. Read route stop job details, including chemical readings and chemical status.
- `poolbrain_list_alerts`: List alerts. List alerts on jobs, with the alert type and whether it is dismissed.
- `poolbrain_get_technician`: Get technician jobs. Read technician details in a date window, optionally for one technician.
- `poolbrain_get_technician_routes`: Get technician routes. Read technician routes, with stops and schedules, for one day or a date range.
- `poolbrain_get_technician_pay`: Get technician pay. Read technician pay and payment history in a date window.

### Changes data (3)

- `poolbrain_create_customer`: Create customer. Create a customer with contact, address and water body details. Writes a new customer record.
- `poolbrain_update_customer`: Update customer details. Update a customer's and one property's contact and address details. Pass customerId and addressId with the fields to update.
- `poolbrain_create_customer_note`: Add customer note. Add a note to a customer record. Writes a new note.

### Your UsefulAPI plan (4)

- `poolbrain_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `poolbrain_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pool Brain tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `poolbrain_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pool Brain (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `poolbrain_cancel_subscription`: Cancel the paid plan. Cancel every paid Pool Brain subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run poolbrain\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pool Brain in Claude or ChatGPT?

Find customers with open alerts on their pools. Review the route stop jobs for a week. Review technician routes and technician pay. Show invoices with a balance due and recent payments. Add a note to a customer record. Create a customer and update the details later. See [what you can do](https://usefulapi.io/pool-brain/#uses) for the details.

### Is this an official Pool Brain product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pool Brain. The server calls the Pool Brain API with your own Pool Brain access, so it sees only the data that your account can see.

### How do I connect Pool Brain to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pool Brain by UsefulAPI** and the URL `https://pool-brain.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pool Brain ACCESS-KEY**. Then turn on **Pool Brain by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pool-brain https://pool-brain.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pool-brain/#connect).

### How do I connect Pool Brain to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pool Brain by UsefulAPI** and the URL `https://pool-brain.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pool Brain ACCESS-KEY**. Then install **Pool Brain by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pool Brain MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pool Brain ACCESS-KEY**. See [Before you connect](https://usefulapi.io/pool-brain/#setup) for where to find it.

### Do I put my Pool Brain key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pool Brain ACCESS-KEY**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pool Brain credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pool Brain API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pool Brain.

### Can the AI change my Pool Brain data?

Yes, if you approve it. 3 of the 24 Pool Brain tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`poolbrain_usage_status` is free). They do not change the limits of the Pool Brain API, which still apply. Each subscription covers this Pool Brain server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `poolbrain_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `poolbrain_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `poolbrain_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pool Brain tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `poolbrain_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pool Brain MCP server page](https://usefulapi.io/pool-brain/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
