# Teamwork.com MCP server

> Read projects, tasks, people and time; create and complete tasks and log time in Teamwork.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teamwork.com).

- Server URL: https://teamwork.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamwork/

## Connect Teamwork.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teamwork.com by UsefulAPI, URL https://teamwork.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teamwork.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamwork.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamwork https://teamwork.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamwork@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teamwork.com by UsefulAPI' https://teamwork.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamwork --url https://teamwork.usefulapi.io/mcp`, then `codex mcp login teamwork`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teamwork.com by UsefulAPI, URL https://teamwork.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teamwork.com by UsefulAPI, URL https://teamwork.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamwork.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teamwork site name**, **Hosting region** and **Teamwork personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your site name is the part before .teamwork.com in your address bar (for example **acme** for acme.teamwork.com). Find the key in Teamwork → **Edit my details → API & Mobile**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which tasks are due this week across all our projects?
- Show me the open tasks assigned to Maria in the Website launch project.
- Log 90 minutes on the 'Write release notes' task for today.
- Mark the 'Send invoice' task as complete.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teamwork.com server only.

## Tools (17)

### Read only (8)

- `teamwork_me`: Get the signed-in user. Return the Teamwork person behind the API key (name, email, company, id). Use it to learn your own user id.
- `teamwork_list_projects`: List projects. List projects visible to the API key, with status, dates and company. Filter by search text.
- `teamwork_get_project`: Get a project. Get one project by id: name, status, start and end dates, description and company.
- `teamwork_list_tasklists`: List task lists. List task lists (the groups tasks sit in). Give project\_id to list one project's lists, or leave it out for all visible lists.
- `teamwork_list_tasks`: List tasks. List tasks, with assignees, due dates and status. Give tasklist\_id or project\_id to narrow the list; tasklist\_id wins when both are given.
- `teamwork_get_task`: Get a task. Get one task by id: name, description, status, assignees, tasklist, start and due dates.
- `teamwork_list_people`: List people. List people (users) visible to the API key. Give project\_id to list one project's members.
- `teamwork_list_timelogs`: List time entries. List time entries (timelogs) with minutes, billable flag, user and date. Give task\_id or project\_id to narrow the list; task\_id wins when both are given. Dates are inclusive.

### Changes data (5)

- `teamwork_create_task`: Create a task. Create a task in a task list. Give a name and optionally a description and start and due dates.
- `teamwork_update_task`: Update a task. Change a task's name, description, start or due date, or move it to another task list. Only the fields you pass change.
- `teamwork_complete_task`: Complete a task. Mark a task as complete. Reverse it with teamwork\_uncomplete\_task.
- `teamwork_uncomplete_task`: Reopen a task. Mark a completed task as open again.
- `teamwork_create_timelog`: Log time on a task. Add a time entry to a task for a day. Give hours, minutes or both.

### Your UsefulAPI plan (4)

- `teamwork_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamwork_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teamwork.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamwork_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teamwork.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamwork_cancel_subscription`: Cancel the paid plan. Cancel every paid Teamwork.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamwork\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teamwork.com in Claude or ChatGPT?

Find tasks due this week. Review projects, task lists and members. Check logged time by task or project. Create a task in a task list. Complete, reopen or move a task. Log time on a task. See [what you can do](https://usefulapi.io/teamwork/#uses) for the details.

### Is this an official Teamwork.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teamwork.com. The server calls the Teamwork.com API with your own Teamwork.com access, so it sees only the data that your account can see.

### How do I connect Teamwork.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teamwork.com by UsefulAPI** and the URL `https://teamwork.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Teamwork site name**, **Hosting region** and **Teamwork personal API key**. Then turn on **Teamwork.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamwork https://teamwork.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamwork/#connect).

### How do I connect Teamwork.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teamwork.com by UsefulAPI** and the URL `https://teamwork.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Teamwork site name**, **Hosting region** and **Teamwork personal API key**. Then install **Teamwork.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teamwork.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Teamwork site name**, **Hosting region** and **Teamwork personal API key**. See [Before you connect](https://usefulapi.io/teamwork/#setup) for where to find them.

### Do I put my Teamwork.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Teamwork site name**, **Hosting region** and **Teamwork personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teamwork.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teamwork.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teamwork.com.

### Can the AI change my Teamwork.com data?

Yes, if you approve it. 5 of the 13 Teamwork.com tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamwork_usage_status` is free). They do not change the limits of the Teamwork.com API, which still apply. Each subscription covers this Teamwork.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamwork_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamwork_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamwork_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teamwork.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamwork_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teamwork.com MCP server page](https://usefulapi.io/teamwork/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
