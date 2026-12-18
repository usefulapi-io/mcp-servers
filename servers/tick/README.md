# Tick MCP server

> Read Tick clients, projects, tasks, users and time entries; log and edit time entries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tick).

- Server URL: https://tick.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tick/

## Connect Tick to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tick by UsefulAPI, URL https://tick.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tick%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftick.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tick https://tick.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tick@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tick by UsefulAPI' https://tick.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tick --url https://tick.usefulapi.io/mcp`, then `codex mcp login tick`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tick by UsefulAPI, URL https://tick.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tick by UsefulAPI, URL https://tick.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tick.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tick subscription id** and **Tick API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both values are in Tick under **My Profile** (the subscription id is also the number in your Tick address, `https://www.tickspot.com/**12345**/...`). The token belongs to one user and one subscription and acts with that user's rights. Your token is used only to call the Tick API on your behalf; it is never shown to anyone.

## Example requests

- How many hours did the team log on the Acme project this month?
- List my open projects and their budgets.
- Show all the time entries my team logged last week.
- Log 2 hours on the design task today with the note client call.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Tick server only.

## Tools (18)

### Read only (9)

- `tick_list_clients`: List clients. List Tick clients. By default only clients that have open projects; set include\_all=true for every client (also archived or without projects). 100 per page.
- `tick_get_client`: Get client. One client by id, with a summary of its projects (count and URL).
- `tick_list_projects`: List projects. List Tick projects with budget (hours or money), billable flag, client\_id and owner\_id. Open projects by default; status=closed for closed ones. 100 per page.
- `tick_get_project`: Get project. One project by id, with total\_hours entered, a summary of its tasks (count and URL) and its client.
- `tick_list_tasks`: List tasks. List Tick tasks (the budget lines that time entries are logged against). Across all projects, or for one project when project\_id is given. Open tasks by default; status=closed for closed ones. You need a task id to log time. 100 per page.
- `tick_get_task`: Get task. One task by id, with total\_hours entered, a summary of its entries (count and URL) and its project.
- `tick_list_users`: List users. List the users of the Tick subscription (id, name, e-mail, timezone). A non-administrator sees only themself. Use deleted=true for removed users who still have time entries (administrators only).
- `tick_list_entries`: List time entries. List time entries. Tick requires EITHER start\_date AND end\_date (entries dated in that range) OR updated\_at (entries created or changed after that time). Optional filters: project\_id, task\_id, user\_id, billable, billed. Each entry has date, hours, notes, task\_id, user\_id. 100 per page.
- `tick_get_entry`: Get time entry. One time entry by id, with its task.

### Changes data (5)

- `tick_create_entry`: Log time entry. WRITE: log a new time entry on a task (POST /entries.json). Needs the task id (see tick\_list\_tasks). hours is a decimal (1.5 = 1h30m). user\_id is only honored for administrators (otherwise the entry is yours). Creates a new entry every call; nothing is sent to anyone.
- `tick_update_entry`: Update time entry. WRITE: change an existing time entry (PUT /entries/{id}.json): hours, notes, date, task, or mark it billed. Only the fields you pass change; the previous values are overwritten.
- `tick_create_client`: Create client. WRITE: create a new client (POST /clients.json). Tick administrators only (403 otherwise). Creates a new client every call.
- `tick_create_project`: Create project. WRITE: create a new project (POST /projects.json). Tick administrators only. The project has no tasks: create at least one with tick\_create\_task before time can be logged. Creates a new project every call.
- `tick_create_task`: Create task. WRITE: create a new task on a project (POST /tasks.json). Tick administrators only. Creates a new task every call.

### Your UsefulAPI plan (4)

- `tick_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tick_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tick tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tick_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tick (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tick_cancel_subscription`: Cancel the paid plan. Cancel every paid Tick subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tick\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tick in Claude or ChatGPT?

Sum up hours logged on a project. Review open projects and their budgets. See what the team logged last week. Log or fix a time entry. Set up a new client, project and task. See [what you can do](https://usefulapi.io/tick/#uses) for the details.

### Is this an official Tick product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tick. The server calls the Tick API with your own Tick access, so it sees only the data that your account can see.

### How do I connect Tick to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tick by UsefulAPI** and the URL `https://tick.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tick subscription id** and **Tick API token**. Then turn on **Tick by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tick https://tick.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tick/#connect).

### How do I connect Tick to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tick by UsefulAPI** and the URL `https://tick.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tick subscription id** and **Tick API token**. Then install **Tick by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tick MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tick subscription id** and **Tick API token**. See [Before you connect](https://usefulapi.io/tick/#setup) for where to find them.

### Do I put my Tick key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tick subscription id** and **Tick API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tick credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tick API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tick.

### Can the AI change my Tick data?

Yes, if you approve it. 5 of the 14 Tick tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tick_usage_status` is free). They do not change the limits of the Tick API, which still apply. Each subscription covers this Tick server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tick_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tick_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tick_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tick tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tick_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tick MCP server page](https://usefulapi.io/tick/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
