# Raken MCP server

> Read projects, daily reports, time cards and observations; create and update projects in Raken. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Raken).

- Server URL: https://raken.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/raken/

## Connect Raken to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Raken by UsefulAPI, URL https://raken.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Raken%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fraken.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http raken https://raken.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install raken@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Raken by UsefulAPI' https://raken.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add raken --url https://raken.usefulapi.io/mcp`, then `codex mcp login raken`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Raken by UsefulAPI, URL https://raken.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Raken by UsefulAPI, URL https://raken.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://raken.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Raken app's client ID and secret, then sign in with your Raken account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the app in the Raken **developer apps** page while signed in as a Raken **Account Administrator**. Enter the redirect URI **https://raken.usefulapi.io/callback**, then enter the app's client ID and secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your Raken access.

This server reads your projects, members, daily reports, work logs, time cards, shifts, equipment, observations, checklists, budgets and cost codes. It can create projects and update their fields; it never deletes anything. It can see only what your Raken user can see. You can revoke access any time in Raken.

## Example requests

- Which of our projects are active, and when did each one start?
- Show the daily reports of the Harbor Tower project for last week.
- List the open safety observations on our projects and who they are assigned to.
- How many hours did the crew log on the Elm Street job this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Raken server only.

## Tools (28)

### Read only (22)

- `raken_get_user_info`: Get my Raken user. Return the Raken user this connection signs in as: user id, name, email, role and company id.
- `raken_list_projects`: List projects. List projects, with name, number, dates, status and address. Filter by name or number, status or change time.
- `raken_get_project`: Get a project. Get one project by UUID: name, number, dates, status, address and email recipients.
- `raken_list_child_projects`: List child projects. List the child projects of a parent project. A child project is the copy a collaborator from another company gets.
- `raken_list_project_members`: List project members. List the members (workers, users, admins) assigned to one project.
- `raken_get_production_insights`: Get production insights. Get budgeted and actual hours, percent complete and remaining hours per cost code division for one project.
- `raken_list_members`: List members. List workers, users and admins of the company. Search by name, employee id, email, phone or contact company. A worker can be on many projects.
- `raken_get_member`: Get a member. Get one member by UUID: name, role, contact details, title, employee id, classification and last login.
- `raken_list_member_projects`: List a member's projects. List the projects one member is assigned to, with the member's team type on each.
- `raken_list_daily_reports`: List daily reports. List daily reports for one or more projects, by report date. Default status COMPLETED.
- `raken_list_work_logs`: List work logs. List work logs (what was worked, by whom and when) for one or more projects, by date or change time. Default status COMPLETED.
- `raken_list_time_cards`: List time cards. List time cards (clock hours per worker and project) by date range or change time. Filter by project or worker. Deleted time cards come back when deletedFrom and deletedTo are given (then only deleted ones).
- `raken_list_shifts`: List shifts. List the shift definitions (code and name) of the company, optionally for some projects.
- `raken_list_equipment`: List equipment. List equipment (owned or rented) with its condition, rate and deployment. Search by text or filter by condition or project.
- `raken_list_equipment_logs`: List equipment deployments. List equipment deployments (which equipment was on which project, and when). Filter by project, equipment or date.
- `raken_list_observations`: List observations. List safety and quality observations of one or more projects, with status, priority and category.
- `raken_get_observation`: Get an observation. Get one observation by UUID: description, assignees with corrective actions, and attachments.
- `raken_list_toolbox_talks`: List toolbox talks. List the company's toolbox talk library (safety talks) with name, status and content link.
- `raken_list_checklists`: List checklists. List checklists (inspections and forms) by project, status, author, template or creation time. Default status COMPLETED.
- `raken_get_checklist`: Get a checklist. Get one checklist by UUID with its sections, answers and attachments.
- `raken_list_budgets`: List budgets. List the budgets of one or more projects: budgeted hours and budgeted materials per cost code.
- `raken_list_cost_codes`: List cost codes. List cost codes (code, division and description), for the company or for some projects, by change time.

### Changes data (2)

- `raken_create_project`: Create a project. Create a project with a name and a start date. Status is ACTIVE or INACTIVE; this server cannot delete projects.
- `raken_update_project`: Update a project. Change the fields you pass on one project (name, number, dates, status ACTIVE or INACTIVE, address, recipients). Fields you leave out stay as they are.

### Your UsefulAPI plan (4)

- `raken_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `raken_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Raken tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `raken_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Raken (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `raken_cancel_subscription`: Cancel the paid plan. Cancel every paid Raken subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run raken\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Raken in Claude or ChatGPT?

Review the daily reports of a project. Check hours against the budget. Review hours logged by a worker. Follow up open safety observations. Create a project and set its status. See [what you can do](https://usefulapi.io/raken/#uses) for the details.

### Is this an official Raken product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Raken. The server calls the Raken API with your own Raken access, so it sees only the data that your account can see.

### How do I connect Raken to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Raken by UsefulAPI** and the URL `https://raken.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Raken** app's client ID and secret, then sign in and approve the access. Then turn on **Raken by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http raken https://raken.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/raken/#connect).

### How do I connect Raken to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Raken by UsefulAPI** and the URL `https://raken.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Raken** app's client ID and secret, then sign in and approve the access. Then install **Raken by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Raken MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Raken API app (see [Before you connect](https://usefulapi.io/raken/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Raken account with API access and your own Raken API app (its client ID and secret). See [Before you connect](https://usefulapi.io/raken/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Raken app's client ID and secret, then sign in with your Raken account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Raken credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Raken API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Raken at any time.

### Can the AI change my Raken data?

Yes, if you approve it. 2 of the 24 Raken tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`raken_usage_status` is free). They do not change the limits of the Raken API, which still apply. Each subscription covers this Raken server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `raken_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `raken_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `raken_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Raken tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `raken_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Raken MCP server page](https://usefulapi.io/raken/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
