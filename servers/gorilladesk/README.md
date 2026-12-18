# GorillaDesk MCP server

> Read customers, jobs, invoices and schedules; create leads and update customers in GorillaDesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GorillaDesk).

- Server URL: https://gorilladesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gorilladesk/

## Connect GorillaDesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GorillaDesk by UsefulAPI, URL https://gorilladesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GorillaDesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgorilladesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gorilladesk https://gorilladesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gorilladesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GorillaDesk by UsefulAPI' https://gorilladesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gorilladesk --url https://gorilladesk.usefulapi.io/mcp`, then `codex mcp login gorilladesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GorillaDesk by UsefulAPI, URL https://gorilladesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GorillaDesk by UsefulAPI, URL https://gorilladesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gorilladesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GorillaDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in GorillaDesk → **Add-Ons → API** (the public API is a Pro add-on; activate it, then add an API key). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which jobs are scheduled for tomorrow, and who is assigned to each?
- Show me all unpaid invoices from the last 30 days.
- Find the customer with account number 5000 and list their locations.
- Add a note to Jane Smith's customer record that the gate code changed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GorillaDesk server only.

## Tools (27)

### Read only (18)

- `gorilladesk_get_company`: Get company. Get the company that owns this API key. Good first call.
- `gorilladesk_list_users`: List users. List the users of the company.
- `gorilladesk_get_user`: Get a user. Get one staff user by id.
- `gorilladesk_list_customers`: List customers. List customers. Filter by status, account number, or created or updated dates.
- `gorilladesk_get_customer`: Get a customer. Get one customer by id, optionally with its locations and contacts.
- `gorilladesk_list_leads`: List leads. List inbound leads by source and creation date.
- `gorilladesk_list_jobs`: List jobs. List jobs, filtered by customer, state, keyword or job date.
- `gorilladesk_get_job`: Get a job. Get one job by id, optionally with its customer, location, schedules and sold\_by.
- `gorilladesk_list_job_activities`: List job activities. List the activity records of one job, optionally between two dates.
- `gorilladesk_list_job_statuses`: List job statuses. List the job statuses of the company.
- `gorilladesk_list_schedules`: List schedules. List the company's schedules.
- `gorilladesk_list_invoices`: List invoices. List invoices, filtered by customer, job, status or issue date.
- `gorilladesk_get_invoice`: Get an invoice. Get one invoice by id, optionally with its customer, location and items.
- `gorilladesk_list_estimates`: List estimates. List estimates (quotes), filtered by customer, job, status or date.
- `gorilladesk_list_payments`: List payments. List payments received, filtered by customer, invoice, status or date.
- `gorilladesk_list_line_items`: List line items. List the company's line items.
- `gorilladesk_list_service_templates`: List service templates. List the company's service templates.
- `gorilladesk_list_time_entries`: List time entries. List technician clock-in and clock-out entries, filtered by user or clock-in time.

### Changes data (5)

- `gorilladesk_create_customer`: Create a customer. Create a customer with its first location (the API requires a location). Creates a new record each call; do not repeat it.
- `gorilladesk_update_customer`: Update a customer. Update a customer. The API needs first\_name on every update. PUT /v1/customers/{customerId}. Not verified on a real account: send every field you want kept, because PUT may clear fields you leave out. Read the customer first with gorilladesk\_get\_customer.
- `gorilladesk_add_customer_location`: Add a customer location. Add a service location to an existing customer.
- `gorilladesk_add_customer_note`: Add a customer note. Add a note to a customer record. Creates a new note each call. POST /v1/customers/{customerId}/notes (multipart form).
- `gorilladesk_create_lead`: Create a lead. Create an inbound lead. Creates a new lead each call.

### Your UsefulAPI plan (4)

- `gorilladesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gorilladesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GorillaDesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gorilladesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GorillaDesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gorilladesk_cancel_subscription`: Cancel the paid plan. Cancel every paid GorillaDesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gorilladesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GorillaDesk in Claude or ChatGPT?

Check the schedule and open jobs. Find unpaid invoices. Look up a customer and their locations. Add a new customer with a location. Add a note to a customer record. Review technician time entries. See [what you can do](https://usefulapi.io/gorilladesk/#uses) for the details.

### Is this an official GorillaDesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GorillaDesk. The server calls the GorillaDesk API with your own GorillaDesk access, so it sees only the data that your account can see.

### How do I connect GorillaDesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GorillaDesk by UsefulAPI** and the URL `https://gorilladesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GorillaDesk API key**. Then turn on **GorillaDesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gorilladesk https://gorilladesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gorilladesk/#connect).

### How do I connect GorillaDesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GorillaDesk by UsefulAPI** and the URL `https://gorilladesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GorillaDesk API key**. Then install **GorillaDesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GorillaDesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GorillaDesk API key**. See [Before you connect](https://usefulapi.io/gorilladesk/#setup) for where to find it.

### Do I put my GorillaDesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GorillaDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GorillaDesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GorillaDesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GorillaDesk.

### Can the AI change my GorillaDesk data?

Yes, if you approve it. 5 of the 23 GorillaDesk tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gorilladesk_usage_status` is free). They do not change the limits of the GorillaDesk API, which still apply. Each subscription covers this GorillaDesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gorilladesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gorilladesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gorilladesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GorillaDesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gorilladesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GorillaDesk MCP server page](https://usefulapi.io/gorilladesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
