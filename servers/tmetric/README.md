# TMetric MCP server

> Read time entries, projects and reports; create time entries, clients and projects in TMetric. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TMetric).

- Server URL: https://tmetric.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tmetric/

## Connect TMetric to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TMetric by UsefulAPI, URL https://tmetric.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TMetric%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftmetric.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tmetric https://tmetric.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tmetric@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TMetric by UsefulAPI' https://tmetric.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tmetric --url https://tmetric.usefulapi.io/mcp`, then `codex mcp login tmetric`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TMetric by UsefulAPI, URL https://tmetric.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TMetric by UsefulAPI, URL https://tmetric.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tmetric.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TMetric personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in TMetric → **My Profile** → **Get new API token**. The token is valid for 1 year, and a new token replaces the old one. It is used only to call the API on your behalf and is never shown to anyone.

## Example requests

- What did I log last week, and on which projects?
- Show the project summary report for last month.
- Add a 90-minute time entry for yesterday on the Website project.
- List the invoices from this quarter.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TMetric server only.

## Tools (24)

### Read only (15)

- `tmetric_get_user`: Get my profile. Get the signed-in user's profile, including the workspaces (accounts\[\].id) to use as account\_id in other tools.
- `tmetric_list_members`: List workspace members. List the members of a workspace.
- `tmetric_list_clients`: List clients. List the clients the user can access in a workspace.
- `tmetric_list_projects`: List projects. List projects in a workspace, optionally for one client or one status (active, done, archived).
- `tmetric_get_project_details`: Get project details. Get one project with its details, optionally with costs as of a date.
- `tmetric_list_time_entries`: List time entries. List time entries in a workspace, optionally between two dates (yyyy-mm-dd).
- `tmetric_get_latest_time_entry`: Get latest time entry. Get the user's most recent time entry in a workspace.
- `tmetric_list_recent_tasks`: List recent tasks. List the tasks the user used recently in a workspace.
- `tmetric_get_task`: Get task. Get one task by id.
- `tmetric_get_project_summary_report`: Get project summary report. Get tracked time per project for a date range, optionally for one user or team.
- `tmetric_get_profitability_report`: Get profitability report. Get the profitability report of projects for a date range.
- `tmetric_list_invoices`: List invoices. List invoices in a workspace, optionally for a date range, a status or a template.
- `tmetric_get_invoice`: Get invoice. Get one invoice by id.
- `tmetric_list_timesheets`: List timesheets. List the members' timesheets for the week of a date.
- `tmetric_list_expenses`: List expenses. List expenses in a workspace between two dates (yyyy-mm-dd).

### Changes data (5)

- `tmetric_create_time_entry`: Create time entry. WRITE: add a finished time entry for the user, from start to end. Creates a record in TMetric.
- `tmetric_create_client`: Create client. WRITE: create a client in a workspace.
- `tmetric_create_project`: Create project. WRITE: create a project in a workspace, optionally for a client.
- `tmetric_update_project`: Update project. WRITE: change a project's name, status or billable flag. Only the fields you pass change.
- `tmetric_set_client_status`: Set client status. WRITE: set a client to active or archived.

### Your UsefulAPI plan (4)

- `tmetric_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tmetric_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TMetric tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tmetric_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TMetric (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tmetric_cancel_subscription`: Cancel the paid plan. Cancel every paid TMetric subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tmetric\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TMetric in Claude or ChatGPT?

Review your recent time entries. Browse clients and projects. Summarize time and profitability by project. Check invoices and expenses. Check members and weekly timesheets. Add a finished time entry. See [what you can do](https://usefulapi.io/tmetric/#uses) for the details.

### Is this an official TMetric product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TMetric. The server calls the TMetric API with your own TMetric access, so it sees only the data that your account can see.

### How do I connect TMetric to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TMetric by UsefulAPI** and the URL `https://tmetric.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TMetric personal API token**. Then turn on **TMetric by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tmetric https://tmetric.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tmetric/#connect).

### How do I connect TMetric to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TMetric by UsefulAPI** and the URL `https://tmetric.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TMetric personal API token**. Then install **TMetric by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TMetric MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TMetric personal API token**. See [Before you connect](https://usefulapi.io/tmetric/#setup) for where to find it.

### Do I put my TMetric key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TMetric personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TMetric credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TMetric API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TMetric.

### Can the AI change my TMetric data?

Yes, if you approve it. 5 of the 20 TMetric tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tmetric_usage_status` is free). They do not change the limits of the TMetric API, which still apply. Each subscription covers this TMetric server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tmetric_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tmetric_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tmetric_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TMetric tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tmetric_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TMetric MCP server page](https://usefulapi.io/tmetric/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
