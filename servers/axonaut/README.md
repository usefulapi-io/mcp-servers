# Axonaut MCP server

> Read invoices, companies and opportunities; create companies, contacts and events in Axonaut. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Axonaut).

- Server URL: https://axonaut.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/axonaut/

## Connect Axonaut to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Axonaut by UsefulAPI, URL https://axonaut.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Axonaut%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faxonaut.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http axonaut https://axonaut.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install axonaut@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Axonaut by UsefulAPI' https://axonaut.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add axonaut --url https://axonaut.usefulapi.io/mcp`, then `codex mcp login axonaut`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Axonaut by UsefulAPI, URL https://axonaut.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Axonaut by UsefulAPI, URL https://axonaut.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://axonaut.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Axonaut API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the key from Axonaut at **axonaut.com/utilities/api** (the **API v2** tab). The key works with the rights of the Axonaut user it belongs to. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers have an invoice that is not paid yet, and how much do they owe?
- List the opportunities in our pipeline that are still ongoing, with their amounts.
- Create a company Acme SAS as a prospect, with the contact jane@acme.example.
- Log a phone call with Acme from today, with a short note of what we agreed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Axonaut server only.

## Tools (31)

### Read only (20)

- `axonaut_get_me`: Get current user and account. Get the user the API key belongs to and the Axonaut account it works on.
- `axonaut_list_companies`: List companies. List companies (customers, prospects, suppliers) with optional filters.
- `axonaut_get_company`: Get a company. Get one company with its details.
- `axonaut_list_employees`: List employees (contacts). List employees (contacts of companies) with optional filters.
- `axonaut_get_employee`: Get an employee (contact). Get one employee (contact).
- `axonaut_list_invoices`: List invoices. List customer invoices with optional filters on number, date, payment state and update time.
- `axonaut_get_invoice`: Get an invoice. Get one invoice with its lines and totals.
- `axonaut_list_invoice_payments`: List invoice payments. List payments received on customer invoices.
- `axonaut_list_quotations`: List quotations. List quotations (devis) with optional filters.
- `axonaut_get_quotation`: Get a quotation. Get one quotation with its lines and status.
- `axonaut_list_opportunities`: List opportunities. List sales opportunities in the pipeline.
- `axonaut_get_opportunity`: Get an opportunity. Get one sales opportunity.
- `axonaut_list_products`: List products and services. List products and services of the catalogue with optional filters.
- `axonaut_list_projects`: List projects. List projects with optional filters on name, number and end dates.
- `axonaut_list_tasks`: List tasks. List project tasks.
- `axonaut_list_tickets`: List support tickets. List support tickets with optional filters.
- `axonaut_get_ticket`: Get a support ticket. Get one support ticket with its details.
- `axonaut_list_expenses`: List expenses. List business expenses with optional filters on date, payment and update time.
- `axonaut_list_events`: List events. List logged events (meetings, calls, emails, notes) with optional filters.
- `axonaut_list_timetrackings`: List time entries. List logged time entries with optional filters.

### Changes data (7)

- `axonaut_create_company`: Create a company. Create a company (customer or prospect) in Axonaut.
- `axonaut_update_company`: Update a company. Change fields of one existing company; only the fields you pass change.
- `axonaut_create_employee`: Create an employee (contact). Create a contact for a company.
- `axonaut_create_opportunity`: Create an opportunity. Create a sales opportunity in the pipeline.
- `axonaut_mark_opportunity_won`: Mark an opportunity as won. Set one opportunity to won.
- `axonaut_create_event`: Log an event. Log a meeting, call, email, mail, text message or note on a company, contact or opportunity.
- `axonaut_add_ticket_comment`: Add a comment to a support ticket. Post a comment on one support ticket.

### Your UsefulAPI plan (4)

- `axonaut_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `axonaut_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Axonaut tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `axonaut_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Axonaut (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `axonaut_cancel_subscription`: Cancel the paid plan. Cancel every paid Axonaut subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run axonaut\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Axonaut in Claude or ChatGPT?

Chase unpaid customer invoices. Review the sales pipeline. Add a prospect with a contact and an opportunity. Log a call and mark an opportunity as won. Read support tickets and logged time. See [what you can do](https://usefulapi.io/axonaut/#uses) for the details.

### Is this an official Axonaut product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Axonaut. The server calls the Axonaut API with your own Axonaut access, so it sees only the data that your account can see.

### How do I connect Axonaut to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Axonaut by UsefulAPI** and the URL `https://axonaut.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Axonaut API key**. Then turn on **Axonaut by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http axonaut https://axonaut.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/axonaut/#connect).

### How do I connect Axonaut to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Axonaut by UsefulAPI** and the URL `https://axonaut.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Axonaut API key**. Then install **Axonaut by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Axonaut MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Axonaut API key**. See [Before you connect](https://usefulapi.io/axonaut/#setup) for where to find it.

### Do I put my Axonaut key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Axonaut API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Axonaut credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Axonaut API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Axonaut.

### Can the AI change my Axonaut data?

Yes, if you approve it. 7 of the 27 Axonaut tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`axonaut_usage_status` is free). They do not change the limits of the Axonaut API, which still apply. Each subscription covers this Axonaut server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `axonaut_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `axonaut_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `axonaut_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Axonaut tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `axonaut_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Axonaut MCP server page](https://usefulapi.io/axonaut/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
