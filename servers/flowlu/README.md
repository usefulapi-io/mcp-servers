# Flowlu MCP server

> List, create and update CRM opportunities, accounts and tasks; log time in Flowlu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Flowlu).

- Server URL: https://flowlu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flowlu/

## Connect Flowlu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Flowlu by UsefulAPI, URL https://flowlu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Flowlu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflowlu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flowlu https://flowlu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flowlu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Flowlu by UsefulAPI' https://flowlu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flowlu --url https://flowlu.usefulapi.io/mcp`, then `codex mcp login flowlu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Flowlu by UsefulAPI, URL https://flowlu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Flowlu by UsefulAPI, URL https://flowlu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flowlu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flowlu account code** and **Flowlu API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account code is the part before **.flowlu.com** in your address bar. Create the key in Flowlu under **System Settings → API Settings**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which CRM opportunities are still open in the sales pipeline, and what is their total value?
- List the tasks assigned to me that are due this week.
- Create an opportunity for Acme Ltd with a budget of 12000 in the first pipeline stage.
- Show the time logged by each team member last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Flowlu server only.

## Tools (29)

### Read only (18)

- `flowlu_get_current_user`: Get current user. Get the user who owns the API key: name, username, role flags and timezone.
- `flowlu_list_opportunities`: List opportunities. List CRM opportunities with paging, search and filters (stage, pipeline, assignee, status).
- `flowlu_get_opportunity`: Get an opportunity. Get one CRM opportunity by id.
- `flowlu_list_pipelines`: List pipelines. List CRM sales pipelines. Use the ids when you create or filter opportunities.
- `flowlu_list_pipeline_stages`: List pipeline stages. List CRM pipeline stages with their pipeline ids.
- `flowlu_list_accounts`: List accounts. List CRM accounts (companies and contacts) with paging, search and filters.
- `flowlu_get_account`: Get an account. Get one CRM account by id.
- `flowlu_list_tasks`: List tasks. List tasks with paging, search and filters (assignee, account, dates).
- `flowlu_get_task`: Get a task. Get one task by id.
- `flowlu_list_task_stages`: List task stages. List task stages (workflow columns).
- `flowlu_list_projects`: List projects. List projects with paging, search and filters.
- `flowlu_get_project`: Get a project. Get one project by id.
- `flowlu_list_invoices`: List invoices. List invoices with paging, search and filters. Read-only.
- `flowlu_get_invoice`: Get an invoice. Get one invoice by id. Read-only.
- `flowlu_list_time_logs`: List time logs. List time-tracker entries with paging and filters (user, dates, billable).
- `flowlu_list_products`: List products. List products and services with paging, search and filters. Read-only.
- `flowlu_list_events`: List calendar events. List calendar events with paging and filters. Read-only.
- `flowlu_list_custom_fields`: List custom fields. List custom field definitions. Use them to find cf\_\<id\> names for filters. Read-only.

### Changes data (7)

- `flowlu_create_opportunity`: Create an opportunity. Create a CRM opportunity. Writes a record in the customer's account.
- `flowlu_update_opportunity`: Update an opportunity. Update fields of a CRM opportunity. Only the fields you pass change.
- `flowlu_create_account`: Create an account. Create a CRM account. Writes a record in the customer's account.
- `flowlu_update_account`: Update an account. Update fields of a CRM account. Only the fields you pass change.
- `flowlu_create_task`: Create a task. Create a task. Writes a record in the customer's account.
- `flowlu_update_task`: Update a task. Update fields of a task. Only the fields you pass change.
- `flowlu_create_time_log`: Create a time log. Create a time-tracker entry for a user. Writes a record in the customer's account.

### Your UsefulAPI plan (4)

- `flowlu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flowlu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Flowlu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flowlu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Flowlu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flowlu_cancel_subscription`: Cancel the paid plan. Cancel every paid Flowlu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flowlu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Flowlu in Claude or ChatGPT?

Review the open opportunities in a pipeline. Create an opportunity in the first pipeline stage. Find a company and update its details. Review the tasks due this week. Review the hours logged by the team. See [what you can do](https://usefulapi.io/flowlu/#uses) for the details.

### Is this an official Flowlu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Flowlu. The server calls the Flowlu API with your own Flowlu access, so it sees only the data that your account can see.

### How do I connect Flowlu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Flowlu by UsefulAPI** and the URL `https://flowlu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Flowlu account code** and **Flowlu API key**. Then turn on **Flowlu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flowlu https://flowlu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flowlu/#connect).

### How do I connect Flowlu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Flowlu by UsefulAPI** and the URL `https://flowlu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Flowlu account code** and **Flowlu API key**. Then install **Flowlu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Flowlu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Flowlu account code** and **Flowlu API key**. See [Before you connect](https://usefulapi.io/flowlu/#setup) for where to find them.

### Do I put my Flowlu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Flowlu account code** and **Flowlu API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Flowlu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Flowlu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Flowlu.

### Can the AI change my Flowlu data?

Yes, if you approve it. 7 of the 25 Flowlu tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flowlu_usage_status` is free). They do not change the limits of the Flowlu API, which still apply. Each subscription covers this Flowlu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flowlu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flowlu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flowlu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Flowlu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flowlu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Flowlu MCP server page](https://usefulapi.io/flowlu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
