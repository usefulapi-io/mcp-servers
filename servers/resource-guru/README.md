# Resource Guru MCP server

> Read bookings, resources, projects and timesheets; create bookings in Resource Guru. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Resource Guru).

- Server URL: https://resource-guru.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/resource-guru/

## Connect Resource Guru to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Resource Guru by UsefulAPI, URL https://resource-guru.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Resource%20Guru%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fresource-guru.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http resource-guru https://resource-guru.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install resource-guru@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Resource Guru by UsefulAPI' https://resource-guru.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add resource-guru --url https://resource-guru.usefulapi.io/mcp`, then `codex mcp login resource-guru`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Resource Guru by UsefulAPI, URL https://resource-guru.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Resource Guru by UsefulAPI, URL https://resource-guru.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://resource-guru.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Resource Guru account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your accounts, resources, clients, projects, bookings, timesheets and reports. It can create a booking when you ask it to. You can revoke access any time in Resource Guru under your account's integrations or API settings.

## Example requests

- Who is booked on which projects next week?
- Which resources have free capacity between 1 and 15 July?
- How many hours did each resource log on the Acme project last month?
- Book Ana on the Website redesign project for Monday, 6 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Resource Guru server only.

## Tools (27)

### Read only (22)

- `resourceguru_list_accounts`: List accounts. List the Resource Guru accounts this user can access, with each account's subdomain. Call this first: the subdomain is the `account` argument of every other tool. Scope: accounts:read.
- `resourceguru_get_my_user`: Get my user. Get the signed-in Resource Guru user: name, email, timezone, and rights across accounts. Scope: users:read.
- `resourceguru_list_users`: List users. List the active users of an account (people who can sign in). Scope: users:read.
- `resourceguru_list_resources`: List resources. List the active resources of an account. A resource is a person or item that can be booked. Set `show_availability` for custom availability periods. Scope: resources:read.
- `resourceguru_get_resource`: Get a resource. Get one resource by id, with its type, timezone, notes, custom field values and booking approvers. Scope: resources:read.
- `resourceguru_list_resource_types`: List resource types. List the resource types of an account (for example people or equipment). Scope: resources:read.
- `resourceguru_list_clients`: List clients. List the active clients of an account. Set `include_archived` to also return archived clients; then `limit` and `offset` are ignored. Scope: clients:read.
- `resourceguru_get_client`: Get a client. Get one client by id, with its notes and custom field values. Scope: clients:read.
- `resourceguru_list_projects`: List projects. List the active projects of an account. Set `include_archived` to also return archived projects; then `limit` and `offset` are ignored. Scope: projects:read.
- `resourceguru_get_project`: Get a project. Get one project by id, with its client, dates, team, notes and custom field values. Scope: projects:read.
- `resourceguru_list_tasks`: List tasks. List planner tasks, optionally for one project or phase. Scope: planning:read.
- `resourceguru_list_phases`: List phases. List project phases (planner stages with start and end dates). Filter by project or by resource (`me` = the signed-in user). Scope: planning:read.
- `resourceguru_list_milestones`: List milestones. List milestones (dated markers on projects), optionally by project, date range or resource (`me` = the signed-in user). Scope: planning:read.
- `resourceguru_list_bookings`: List bookings. List bookings in a date range, optionally for some resources, a booker (`me` = the signed-in user), approval states, or the waiting list. Scope: bookings:read.
- `resourceguru_get_booking`: Get a booking. Get one booking by id: resources, dates, duration, booker, project, client, approval state and notes. Scope: bookings:read.
- `resourceguru_list_downtimes`: List downtimes. List downtimes (time off, leave and other unavailable periods) in a date range, optionally for some resources or a booker. Scope: downtimes:read.
- `resourceguru_list_timesheets`: List timesheet entries. List logged timesheet entries in a date range, optionally for some resources. Scope: timesheets:read.
- `resourceguru_get_timesheet_report_by_resource`: Timesheet report by resource. Total logged time per resource in a date range. Set `approved_only` to count approved entries only. Scope: timesheets:read.
- `resourceguru_get_timesheet_report_by_project`: Timesheet report by project. Total logged time per project in a date range. Set `approved_only` to count approved entries only. Scope: timesheets:read.
- `resourceguru_get_utilization_report`: Resource utilization report. Report per resource for a date range (both dates required): scheduled, available, unscheduled, overtime, downtime, waiting list and utilization. Scope: reports:read.
- `resourceguru_list_rates`: List rates. List the hourly rates of an account and the resources on each. Scope: rates:read.
- `resourceguru_list_custom_fields`: List custom fields. List the custom fields of an account (their labels, types and the entities they apply to). Scope: custom-fields:read.

### Changes data (1)

- `resourceguru_create_booking`: Create a booking. Create a booking for one or more resources (a write: it changes the schedule). Give `resource_id` or `resource_ids`. `duration` is minutes per day (1-1440), or total minutes when `effort_flexibility` is set. This tool never books overtime or a waiting list: a clash returns the vendor's error. Scope: bookings:write.

### Your UsefulAPI plan (4)

- `resourceguru_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `resourceguru_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Resource Guru tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `resourceguru_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Resource Guru (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `resourceguru_cancel_subscription`: Cancel the paid plan. Cancel every paid Resource Guru subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run resourceguru\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Resource Guru in Claude or ChatGPT?

See who is booked next week. Find resources with available hours. Total the logged hours per project. Book a resource on a project. See [what you can do](https://usefulapi.io/resource-guru/#uses) for the details.

### Is this an official Resource Guru product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Resource Guru. The server calls the Resource Guru API with your own Resource Guru access, so it sees only the data that your account can see.

### How do I connect Resource Guru to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Resource Guru by UsefulAPI** and the URL `https://resource-guru.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Resource Guru** login page: sign in and approve the access. Then turn on **Resource Guru by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http resource-guru https://resource-guru.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/resource-guru/#connect).

### How do I connect Resource Guru to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Resource Guru by UsefulAPI** and the URL `https://resource-guru.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Resource Guru** login page: sign in and approve the access. Then install **Resource Guru by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Resource Guru MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Resource Guru account. You sign in to Resource Guru and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Resource Guru account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Resource Guru credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Resource Guru API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Resource Guru at any time.

### Can the AI change my Resource Guru data?

Yes, if you approve it. 1 of the 23 Resource Guru tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`resourceguru_usage_status` is free). They do not change the limits of the Resource Guru API, which still apply. Each subscription covers this Resource Guru server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `resourceguru_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `resourceguru_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `resourceguru_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Resource Guru tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `resourceguru_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Resource Guru MCP server page](https://usefulapi.io/resource-guru/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
