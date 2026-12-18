# Firmao MCP server

> Read customers, tasks, transactions and opportunities, and create customers or notes in Firmao. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Firmao).

- Server URL: https://firmao.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/firmao/

## Connect Firmao to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Firmao by UsefulAPI, URL https://firmao.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Firmao%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffirmao.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http firmao https://firmao.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install firmao@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Firmao by UsefulAPI' https://firmao.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add firmao --url https://firmao.usefulapi.io/mcp`, then `codex mcp login firmao`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Firmao by UsefulAPI, URL https://firmao.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Firmao by UsefulAPI, URL https://firmao.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://firmao.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Firmao organization id**, **API user login** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Firmao, go to **Company → Settings → API settings**, switch the API on, download the API login and generate a password. The organization id is the word shown in your Firmao URL after login. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which open tasks are overdue in our projects?
- Find all customers whose name contains 'Kompserwis' and show their contact persons.
- Add a sales note to customer 51 saying we called about the renewal.
- List the sales opportunities that are expected to close this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Firmao server only.

## Tools (18)

### Read only (10)

- `firmao_list_customers`: List customers. List customers (counterparties) with name, label, NIP, addresses, contacts and customer groups. Supports paging, sorting and filters.
- `firmao_list_contacts`: List contact persons. List contact persons (people linked to customers) with name, e-mail, phone and company.
- `firmao_list_projects`: List projects. List projects with name, dates, team members, managers, budget and profit summary.
- `firmao_list_tasks`: List tasks. List tasks with name, status, priority, project, responsible users, planned dates and estimated hours.
- `firmao_list_products`: List products and services. List products and services with name, price, VAT rate and stock levels.
- `firmao_list_transactions`: List transactions. List transactions (invoices, receipts, proformas and other sales or purchase documents) with number, counterparty, dates, amounts and payment status.
- `firmao_list_offers`: List offers and orders. List offers, orders and contracts with number, counterparty, dates and totals.
- `firmao_list_sales_opportunities`: List sales opportunities. List sales opportunities (deals in the pipeline) with name, customer, value, stage and expected close date.
- `firmao_list_sales_notes`: List sales notes. List sales notes (customer contact history entries) with type, description, customer and date.
- `firmao_list_time_entries`: List work time entries. List logged work time entries with user, task or project, start and end, and duration.

### Changes data (4)

- `firmao_create_customer`: Create customer. Create a customer (counterparty) in Firmao. Creates a new record in the customer's CRM.
- `firmao_create_project`: Create project. Create a project in Firmao with optional team members and managers. Creates a new record.
- `firmao_create_task`: Create task. Create a task in Firmao, optionally inside a project and with responsible users. Creates a new record.
- `firmao_create_sales_note`: Create sales note. Add a sales note (contact history entry) to a customer in Firmao. Creates a new record.

### Your UsefulAPI plan (4)

- `firmao_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `firmao_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Firmao tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `firmao_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Firmao (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `firmao_cancel_subscription`: Cancel the paid plan. Cancel every paid Firmao subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run firmao\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Firmao in Claude or ChatGPT?

Find customers and their contact persons. Track tasks, projects and logged time. Review the sales pipeline. Look up transactions and payment status. Add a customer and a sales note. Create a project and its tasks. See [what you can do](https://usefulapi.io/firmao/#uses) for the details.

### Is this an official Firmao product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Firmao. The server calls the Firmao API with your own Firmao access, so it sees only the data that your account can see.

### How do I connect Firmao to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Firmao by UsefulAPI** and the URL `https://firmao.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Firmao organization id**, **API user login** and **API user password**. Then turn on **Firmao by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http firmao https://firmao.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/firmao/#connect).

### How do I connect Firmao to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Firmao by UsefulAPI** and the URL `https://firmao.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Firmao organization id**, **API user login** and **API user password**. Then install **Firmao by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Firmao MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Firmao organization id**, **API user login** and **API user password**. See [Before you connect](https://usefulapi.io/firmao/#setup) for where to find them.

### Do I put my Firmao key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Firmao organization id**, **API user login** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Firmao credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Firmao API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Firmao.

### Can the AI change my Firmao data?

Yes, if you approve it. 4 of the 14 Firmao tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`firmao_usage_status` is free). They do not change the limits of the Firmao API, which still apply. Each subscription covers this Firmao server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `firmao_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `firmao_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `firmao_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Firmao tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `firmao_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Firmao MCP server page](https://usefulapi.io/firmao/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
