# Motion MCP server

> Read tasks, projects, workspaces and schedules; create tasks in Motion. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Motion).

- Server URL: https://motion.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/motion/

## Connect Motion to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Motion by UsefulAPI, URL https://motion.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Motion%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmotion.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http motion https://motion.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install motion@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Motion by UsefulAPI' https://motion.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add motion --url https://motion.usefulapi.io/mcp`, then `codex mcp login motion`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Motion by UsefulAPI, URL https://motion.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Motion by UsefulAPI, URL https://motion.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://motion.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Motion API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Motion under **Settings → API**. Motion shows the key only once. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which tasks are due this week in my Motion workspace?
- Create a high-priority task called 'Send the Q4 report' due Friday at 17:00.
- Which projects are in my workspace, and what is their status?
- What are my working hours on Tuesdays?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Motion server only.

## Tools (13)

### Read only (6)

- `motion_get_my_user`: Get my user. Get the owner of the API key: id, name and email. Good first call to confirm which Motion account is connected.
- `motion_list_workspaces`: List workspaces. List the workspaces this user belongs to, with their statuses and labels. Use the workspace ids in the other tools.
- `motion_list_projects`: List projects. List the projects in one workspace, with status and custom field values. First call motion\_list\_workspaces and pass its workspace id; listing projects without a workspace is not supported.
- `motion_list_tasks`: List tasks. List tasks, filtered by workspace, project, assignee, label or name. Completed tasks are left out unless includeAllStatuses is true.
- `motion_get_task`: Get a task. Get one task by id: name, description, due date, duration, status, project, assignee and completion time.
- `motion_get_schedules`: Get schedules. Get the working schedules of this user: the weekly hours and timezone for each schedule.

### Changes data (3)

- `motion_create_project`: Create a project. WRITE: Create a project in a workspace. Each call adds a new project, so ask the user before creating one, and call it once per project. Creates a plain project only: templates (projectDefinitionId, stages) are not supported.
- `motion_create_task`: Create a task. Create a task in a workspace. Writes to the Motion account: it adds a new task each time it runs, so call it once per task. Motion allows 12 requests per minute on an individual account (120 on a team): create many tasks one after another, not in parallel.
- `motion_update_task`: Update a task. WRITE: Update one existing task. Ask the user before changing a task. Omitted optional fields are not sent. Motion's docs mark name and workspaceId as required, so always pass both.

### Your UsefulAPI plan (4)

- `motion_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `motion_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Motion tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `motion_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Motion (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `motion_cancel_subscription`: Cancel the paid plan. Cancel every paid Motion subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run motion\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Motion in Claude or ChatGPT?

Review the tasks in a workspace. Check the projects in a workspace. Check your working hours and time zone. Create a task from a request. See [what you can do](https://usefulapi.io/motion/#uses) for the details.

### Is this an official Motion product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Motion. The server calls the Motion API with your own Motion access, so it sees only the data that your account can see.

### How do I connect Motion to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Motion by UsefulAPI** and the URL `https://motion.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Motion API key**. Then turn on **Motion by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http motion https://motion.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/motion/#connect).

### How do I connect Motion to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Motion by UsefulAPI** and the URL `https://motion.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Motion API key**. Then install **Motion by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Motion MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Motion API key**. See [Before you connect](https://usefulapi.io/motion/#setup) for where to find it.

### Do I put my Motion key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Motion API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Motion credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Motion API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Motion.

### Can the AI change my Motion data?

Yes, if you approve it. 3 of the 9 Motion tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`motion_usage_status` is free). They do not change the limits of the Motion API, which still apply. Each subscription covers this Motion server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `motion_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `motion_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `motion_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Motion tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `motion_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Motion MCP server page](https://usefulapi.io/motion/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
