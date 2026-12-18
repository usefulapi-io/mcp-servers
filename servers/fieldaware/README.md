# FieldAware MCP server

> Read jobs, customers, contacts and invoices; create customers, create or update jobs in FieldAware. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FieldAware).

- Server URL: https://fieldaware.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fieldaware/

## Connect FieldAware to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FieldAware by UsefulAPI, URL https://fieldaware.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FieldAware%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffieldaware.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fieldaware https://fieldaware.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fieldaware@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FieldAware by UsefulAPI' https://fieldaware.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fieldaware --url https://fieldaware.usefulapi.io/mcp`, then `codex mcp login fieldaware`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FieldAware by UsefulAPI, URL https://fieldaware.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FieldAware by UsefulAPI, URL https://fieldaware.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fieldaware.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FieldAware API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

FieldAware issues API keys per user account. Ask your FieldAware administrator to create one for your user, or ask FieldAware support. Your plan or admin may need to enable API access first. The key is sent only to the FieldAware API on your behalf; it is never shown to anyone.

## Example requests

- List the jobs scheduled for next Monday with their state and assigned lead.
- Show the details, crew and tasks of job J2225.
- Create a job for the Plano customer on 25 November at 09:00, 90 minutes, and set its description.
- Find the contact persons at customer Acme and their email addresses.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this FieldAware server only.

## Tools (20)

### Read only (13)

- `fieldaware_whoami`: Who am I. Identify the FieldAware user that the API key belongs to (uuid, user URL, roles and email). Use it to check the key works.
- `fieldaware_get_business`: Get business profile. Read the company profile of the FieldAware account (name, address, contact details and settings).
- `fieldaware_list_jobs`: List jobs. List field-service jobs scheduled in a time window (deferred and recurring jobs included), with state, schedule, location, crew and tasks. The window is required.
- `fieldaware_get_job`: Get job. Read one job: its description, schedule, state, customer location, asset, crew, tasks, items and labor.
- `fieldaware_list_customers`: List customers. List customers (companies or accounts) with their name, customer id and discount. Filter by name, email, tax status or GL account.
- `fieldaware_get_customer`: Get customer. Read one customer by uuid, including its discount, billing details and custom fields.
- `fieldaware_list_contacts`: List contacts. List contact persons (first name, last name, email, phone) and the customer each belongs to.
- `fieldaware_list_locations`: List locations. List service locations (street address, locality, region, postcode, country) and whether each is a billing location.
- `fieldaware_list_invoices`: List invoices. List invoices with their number, created date, location and total amount. Optionally limit to a created-date range.
- `fieldaware_list_items`: List items. List catalogue items (parts and products) with name, part number and prices.
- `fieldaware_list_tasks`: List task templates. List the service task templates (name, price, tax and GL account) that jobs can use.
- `fieldaware_list_assets`: List assets. List customer assets (equipment to service) with name, serial number and manufacturer.
- `fieldaware_list_users`: List users. List FieldAware users (field engineers, dispatchers, managers) with email, role and time zone.

### Changes data (3)

- `fieldaware_create_customer`: Create customer. Create a customer with its first service location (the location is required). Returns the new customer's uuid. POST /customer/. Creates a real record in the account.
- `fieldaware_create_job`: Create job. Create a job on a date and time, optionally with its location, contact, asset and job lead. Returns the new job (uuid and jobId). POST /job/. Creates a real record that field staff will see.
- `fieldaware_update_job`: Update job. Change the schedule, description, duration, location, contact, asset or lead of one job. Only the fields you pass change. Tasks, items and labor are not changed by this tool. POST /job/{uuid}. Changes a real record.

### Your UsefulAPI plan (4)

- `fieldaware_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fieldaware_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FieldAware tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fieldaware_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FieldAware (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fieldaware_cancel_subscription`: Cancel the paid plan. Cancel every paid FieldAware subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fieldaware\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FieldAware in Claude or ChatGPT?

Plan the jobs for a week. Find a customer's contacts and sites. Review invoices by created date. Schedule a new job for a customer. Change an existing job. See [what you can do](https://usefulapi.io/fieldaware/#uses) for the details.

### Is this an official FieldAware product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FieldAware. The server calls the FieldAware API with your own FieldAware access, so it sees only the data that your account can see.

### How do I connect FieldAware to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FieldAware by UsefulAPI** and the URL `https://fieldaware.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FieldAware API key**. Then turn on **FieldAware by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fieldaware https://fieldaware.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fieldaware/#connect).

### How do I connect FieldAware to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FieldAware by UsefulAPI** and the URL `https://fieldaware.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FieldAware API key**. Then install **FieldAware by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FieldAware MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FieldAware API key**. See [Before you connect](https://usefulapi.io/fieldaware/#setup) for where to find it.

### Do I put my FieldAware key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FieldAware API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FieldAware credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FieldAware API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FieldAware.

### Can the AI change my FieldAware data?

Yes, if you approve it. 3 of the 16 FieldAware tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fieldaware_usage_status` is free). They do not change the limits of the FieldAware API, which still apply. Each subscription covers this FieldAware server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fieldaware_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fieldaware_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fieldaware_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FieldAware tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fieldaware_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FieldAware MCP server page](https://usefulapi.io/fieldaware/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
