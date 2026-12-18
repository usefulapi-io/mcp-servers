# Nozbe Teams MCP server

> Read spaces, projects, tasks and comments; create tasks and comments, update tasks in Nozbe Teams. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nozbe Teams).

- Server URL: https://nozbe-teams.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nozbe-teams/

## Connect Nozbe Teams to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nozbe Teams by UsefulAPI, URL https://nozbe-teams.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nozbe%20Teams%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnozbe-teams.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nozbe-teams https://nozbe-teams.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nozbe-teams@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nozbe Teams by UsefulAPI' https://nozbe-teams.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nozbe-teams --url https://nozbe-teams.usefulapi.io/mcp`, then `codex mcp login nozbe-teams`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nozbe Teams by UsefulAPI, URL https://nozbe-teams.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nozbe Teams by UsefulAPI, URL https://nozbe-teams.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nozbe-teams.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nozbe API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Nozbe open **API tokens**, create a token and turn on **Add it as global token** to give access to all spaces. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which tasks in my Nozbe projects are due this week?
- List all active tasks assigned to me in the Marketing project.
- Add a task 'Prepare Q1 report' to the Finance project and assign it to me.
- Show the comments on the task about the website relaunch.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nozbe Teams server only.

## Tools (20)

### Read only (13)

- `nozbeteams_list_teams`: List spaces. List the Nozbe spaces (teams) the token can see, with plan info. Good first call.
- `nozbeteams_get_team`: Get a space. Get one Nozbe space (team) by id.
- `nozbeteams_list_team_members`: List space members. List members of the visible spaces with role (owner/admin/member) and status. Use nozbeteams\_list\_users to resolve user names.
- `nozbeteams_list_users`: List users. List the users visible to the token (id, name, time zone). Use it to turn an author\_id or responsible\_id into a name.
- `nozbeteams_list_projects`: List projects. List projects, optionally for one space. Set is\_single\_actions to true to find the Single Actions project of a space.
- `nozbeteams_get_project`: Get a project. Get one project by id, with description and state.
- `nozbeteams_list_project_sections`: List project sections. List sections (columns or groups) of projects, optionally for one project.
- `nozbeteams_list_tasks`: List tasks. List tasks. Filter by project, assignee, completion and due date. Dates are Unix milliseconds. Each task has name, project\_id, responsible\_id, due\_at, ended\_at.
- `nozbeteams_get_task`: Get a task. Get one task by id with all its fields.
- `nozbeteams_list_comments`: List comments. List comments, optionally for one task.
- `nozbeteams_list_task_events`: List task events. List the activity log of tasks (changes made), optionally for one task.
- `nozbeteams_list_tags`: List tags. List tags, optionally by name or for one task.
- `nozbeteams_list_tag_assignments`: List tag assignments. List which tags are on which tasks, by task or by tag.

### Changes data (3)

- `nozbeteams_create_task`: Create a task. WRITE: create a task. Without project\_id the task goes to the Single Actions project of the token owner. Use responsible\_id 'author' to assign it to the token owner. Not retried on failure.
- `nozbeteams_update_task`: Update a task. WRITE: change fields of a task. Set ended\_at to a Unix ms time to complete the task. Only the fields you pass change.
- `nozbeteams_create_comment`: Add a comment to a task. WRITE: add a comment to a task. Visible to people who can see the task. Not retried on failure.

### Your UsefulAPI plan (4)

- `nozbeteams_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nozbeteams_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nozbe Teams tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nozbeteams_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nozbe Teams (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nozbeteams_cancel_subscription`: Cancel the paid plan. Cancel every paid Nozbe Teams subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nozbeteams\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nozbe Teams in Claude or ChatGPT?

Plan the day from your open tasks. Catch up on a project. Add tasks from a meeting note. Update a task and add a comment. Find tasks by tag. See [what you can do](https://usefulapi.io/nozbe-teams/#uses) for the details.

### Is this an official Nozbe Teams product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nozbe Teams. The server calls the Nozbe Teams API with your own Nozbe Teams access, so it sees only the data that your account can see.

### How do I connect Nozbe Teams to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nozbe Teams by UsefulAPI** and the URL `https://nozbe-teams.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nozbe API token**. Then turn on **Nozbe Teams by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nozbe-teams https://nozbe-teams.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nozbe-teams/#connect).

### How do I connect Nozbe Teams to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nozbe Teams by UsefulAPI** and the URL `https://nozbe-teams.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nozbe API token**. Then install **Nozbe Teams by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nozbe Teams MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nozbe API token**. See [Before you connect](https://usefulapi.io/nozbe-teams/#setup) for where to find it.

### Do I put my Nozbe Teams key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nozbe API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nozbe Teams credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nozbe Teams API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nozbe Teams.

### Can the AI change my Nozbe Teams data?

Yes, if you approve it. 3 of the 16 Nozbe Teams tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nozbeteams_usage_status` is free). They do not change the limits of the Nozbe Teams API, which still apply. Each subscription covers this Nozbe Teams server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nozbeteams_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nozbeteams_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nozbeteams_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nozbe Teams tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nozbeteams_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nozbe Teams MCP server page](https://usefulapi.io/nozbe-teams/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
