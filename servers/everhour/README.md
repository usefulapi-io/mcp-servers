# Everhour MCP server

> Start and stop timers, log and edit time records, search tasks and projects in Everhour. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Everhour).

- Server URL: https://everhour.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/everhour/

## Connect Everhour to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Everhour by UsefulAPI, URL https://everhour.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Everhour%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feverhour.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http everhour https://everhour.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install everhour@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Everhour by UsefulAPI' https://everhour.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add everhour --url https://everhour.usefulapi.io/mcp`, then `codex mcp login everhour`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Everhour by UsefulAPI, URL https://everhour.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Everhour by UsefulAPI, URL https://everhour.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://everhour.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Everhour API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Everhour → **your profile page**, at the bottom. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. The key acts with your Everhour role's permissions.

## Example requests

- Start a timer on the 'Website redesign' task.
- How many hours did our team log on projects this week?
- Log 1.5 hours on yesterday's design review task.
- Which tasks match 'invoice' and are still open?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Everhour server only.

## Tools (21)

### Read only (12)

- `everhour_get_current_user`: Get current user. Get the Everhour user that owns the API key: id, name, email, role, timezone and permissions. Good first call to learn the user id.
- `everhour_list_users`: List team members. List team members with their role, status and groups. Search by name with query. Cost fields show 0 unless the key's user has the costs permission.
- `everhour_list_clients`: List clients. List clients, optionally filtered by name.
- `everhour_list_projects`: List projects. List projects, optionally filtered by name, with their users and billing or budget fields.
- `everhour_get_project`: Get a project. Get one project by id, with its users, billing and budget.
- `everhour_list_project_tasks`: List project tasks. List the tasks of one project. Set exclude\_closed to hide closed tasks, or query to search by name.
- `everhour_search_tasks`: Search tasks. Search tasks across projects by name. Narrow to one project with project (an encoded project id). Use the returned task id for time tracking.
- `everhour_get_task`: Get a task. Get one task by id, with its project, status, assignees and tracked time.
- `everhour_list_time_records`: List team time records. List time records across the team for an inclusive date range (from and to, YYYY-MM-DD). Returns the task and user of each record.
- `everhour_list_user_time_records`: List a user's time records. List one user's time records for an inclusive date range (from and to, YYYY-MM-DD).
- `everhour_list_task_time_records`: List a task's time records. List the time records of one task for an inclusive date range (from and to, YYYY-MM-DD).
- `everhour_get_running_timer`: Get the running timer. Get the timer that runs for the key's user now: status, task, start time and elapsed duration.

### Changes data (5)

- `everhour_start_timer`: Start a timer. Start a timer on a task for the key's user. A timer that already runs is stopped first and saved as a time record.
- `everhour_stop_timer`: Stop the running timer. Stop the key's user's running timer. Its elapsed time is saved as a time record on the task, and the saved record is returned.
- `everhour_add_time`: Log time on a task. Log time on a task for one day. At most one record exists per user, date and task: posting again sets the duration to the new value, it does not add to it.
- `everhour_update_time_record`: Update a time record. Change one time record by id: duration, date, task, user or comment. The body replaces the record's fields that you send.
- `everhour_delete_time_record`: Delete a time record. Delete one time record by id. Everhour keeps the history trail, but the record leaves all time listings.

### Your UsefulAPI plan (4)

- `everhour_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `everhour_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Everhour tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `everhour_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Everhour (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `everhour_cancel_subscription`: Cancel the paid plan. Cancel every paid Everhour subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run everhour\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Everhour in Claude or ChatGPT?

Start and stop a timer on a task. Log hours on a task for one day. Review the team's logged time. Correct or delete a time record. Look up clients and project budgets. See [what you can do](https://usefulapi.io/everhour/#uses) for the details.

### Is this an official Everhour product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Everhour. The server calls the Everhour API with your own Everhour access, so it sees only the data that your account can see.

### How do I connect Everhour to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Everhour by UsefulAPI** and the URL `https://everhour.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Everhour API key**. Then turn on **Everhour by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http everhour https://everhour.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/everhour/#connect).

### How do I connect Everhour to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Everhour by UsefulAPI** and the URL `https://everhour.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Everhour API key**. Then install **Everhour by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Everhour MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Everhour API key**. See [Before you connect](https://usefulapi.io/everhour/#setup) for where to find it.

### Do I put my Everhour key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Everhour API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Everhour credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Everhour API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Everhour.

### Can the AI change my Everhour data?

Yes, if you approve it. 5 of the 17 Everhour tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`everhour_usage_status` is free). They do not change the limits of the Everhour API, which still apply. Each subscription covers this Everhour server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `everhour_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `everhour_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `everhour_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Everhour tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `everhour_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Everhour MCP server page](https://usefulapi.io/everhour/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
