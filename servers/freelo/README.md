# Freelo MCP server

> Read projects, tasks, comments and work reports; create tasks, add comments, finish tasks in Freelo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freelo).

- Server URL: https://freelo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freelo/

## Connect Freelo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freelo by UsefulAPI, URL https://freelo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freelo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreelo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freelo https://freelo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freelo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freelo by UsefulAPI' https://freelo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freelo --url https://freelo.usefulapi.io/mcp`, then `codex mcp login freelo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freelo by UsefulAPI, URL https://freelo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freelo by UsefulAPI, URL https://freelo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freelo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freelo account email** and **Freelo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Freelo → **Settings** (the API section). The connection acts as your user with your permissions. Your key is sent to Freelo on each call, as Freelo requires for HTTP Basic authentication. Revoke the key in Freelo to stop access.

## Example requests

- Which tasks in the Website project are due this week and still open?
- Create a task 'Check the new landing page copy' in the Marketing tasklist, due Friday.
- Add a comment to task 4821 saying the design is approved.
- Show the work reports for Anna last week and the total hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Freelo server only.

## Tools (24)

### Read only (17)

- `freelo_get_user`: Get the connected user. Show the Freelo user this connection acts as. Also checks that the login still works.
- `freelo_list_users`: List coworkers. List the coworkers the connected user can see (for assigning tasks).
- `freelo_list_projects`: List projects. List the projects the connected user owns or works on (paginated). Freelo: GET /all-projects. Use the project ids in the other tools.
- `freelo_get_project`: Get a project. Get one project with its details and tasklists.
- `freelo_list_tasklists`: List tasklists. List tasklists across projects (paginated), optionally for some projects.
- `freelo_list_tasks`: List tasks. Find tasks (paginated). Filters: state (1 active, 5 finished), project, tasklist, worker, due-date range, text. The text search matches task names of top-level tasks only; use freelo\_search for full text.
- `freelo_get_task`: Get a task. Get one task: name, dates, state, assignee, project, tasklist, labels, time estimates, custom fields and recent comments.
- `freelo_get_task_description`: Get a task description. Read the description text of a task.
- `freelo_list_comments`: List comments. List comments across projects (paginated), newest first by default.
- `freelo_search`: Search Freelo. Full-text search across tasks, subtasks, checklist items, projects, tasklists, files and comments. Use this when freelo\_list\_tasks is too narrow. Freelo: POST /search (read only).
- `freelo_list_clients`: List clients. List clients (paginated).
- `freelo_get_client`: Get a client. Get one client with its contact and company fields.
- `freelo_get_timetracking_status`: Get the running timer. Show the time tracking session that is running now, if any.
- `freelo_list_work_reports`: List work reports. List logged work reports (time entries), paginated. Filter by project, user, task or report date.
- `freelo_list_notifications`: List notifications. List the connected user's notifications (paginated), optionally unread only.
- `freelo_list_issued_invoices`: List issued invoices. List invoices issued from Freelo (paginated), optionally by date range or project.
- `freelo_get_issued_invoice`: Get an issued invoice. Get one issued invoice with its items.

### Changes data (3)

- `freelo_create_task`: Create a task. Create one task in a tasklist. The connected user becomes the author. Each call creates a new task: do not retry it blindly.
- `freelo_add_comment`: Add a comment to a task. Add one comment to a task. Each call posts a new comment: do not retry it blindly.
- `freelo_finish_task`: Finish a task. Mark one task as finished. Finishing a finished task is harmless. Reopen it in Freelo if needed.

### Your UsefulAPI plan (4)

- `freelo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freelo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freelo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freelo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freelo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freelo_cancel_subscription`: Cancel the paid plan. Cancel every paid Freelo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freelo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freelo in Claude or ChatGPT?

List open tasks due this week. Search tasks, files and comments. Check logged hours for one person. Create a task and post a comment. Finish completed tasks. See [what you can do](https://usefulapi.io/freelo/#uses) for the details.

### Is this an official Freelo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freelo. The server calls the Freelo API with your own Freelo access, so it sees only the data that your account can see.

### How do I connect Freelo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freelo by UsefulAPI** and the URL `https://freelo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freelo account email** and **Freelo API key**. Then turn on **Freelo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freelo https://freelo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freelo/#connect).

### How do I connect Freelo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freelo by UsefulAPI** and the URL `https://freelo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freelo account email** and **Freelo API key**. Then install **Freelo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freelo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freelo account email** and **Freelo API key**. See [Before you connect](https://usefulapi.io/freelo/#setup) for where to find them.

### Do I put my Freelo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freelo account email** and **Freelo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freelo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freelo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freelo.

### Can the AI change my Freelo data?

Yes, if you approve it. 3 of the 20 Freelo tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freelo_usage_status` is free). They do not change the limits of the Freelo API, which still apply. Each subscription covers this Freelo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freelo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freelo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freelo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freelo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freelo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freelo MCP server page](https://usefulapi.io/freelo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
