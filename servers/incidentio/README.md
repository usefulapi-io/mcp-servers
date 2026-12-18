# incident.io MCP server

> Read incidents, follow-ups, alerts, escalations and on-call schedules in incident.io. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by incident.io).

- Server URL: https://incidentio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/incidentio/

## Connect incident.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name incident.io by UsefulAPI, URL https://incidentio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=incident.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fincidentio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http incidentio https://incidentio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install incidentio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'incident.io by UsefulAPI' https://incidentio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add incidentio --url https://incidentio.usefulapi.io/mcp`, then `codex mcp login incidentio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name incident.io by UsefulAPI, URL https://incidentio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name incident.io by UsefulAPI, URL https://incidentio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://incidentio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **incident.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in incident.io → **Settings → API keys**. Give it the view permissions you need (for example View data, View all incident data, View on-call resources). incident.io shows the key only once. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which incidents are open right now, and what severity is each one?
- Show me the follow-ups from the incidents in the last 30 days that are still open.
- Show me the on-call schedule for the platform team and its rotations.
- How many alerts came in from each alert source this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this incident.io server only.

## Tools (22)

### Read only (18)

- `incidentio_get_identity`: Get API key identity. Show which API key is in use: its name, roles, team roles, teams and the organisation dashboard URL. Good first call to confirm the connection.
- `incidentio_list_incidents`: List incidents. List incidents, newest first by default, with status, severity, type, roles and timestamps. Page with `after`.
- `incidentio_get_incident`: Get an incident. Get one incident by id: name, summary, status, severity, type, custom field values, roles, timestamps and workload minutes.
- `incidentio_list_actions`: List actions. List actions (follow-up work items on incidents). Filter with incident\_id to see one incident's actions.
- `incidentio_list_follow_ups`: List follow-ups. List post-incident follow-ups, with their assignee teams and status. Filter by incident\_id or assignee\_team\_id.
- `incidentio_list_alerts`: List alerts. List alerts received from alert sources, with status, source and attributes. Use to check alert noise.
- `incidentio_list_escalations`: List escalations. List escalations (pages sent to on-call responders), with their escalation path, status and timestamps.
- `incidentio_get_escalation`: Get an escalation. Get one escalation by id, including its status and responders.
- `incidentio_list_schedules`: List on-call schedules. List on-call schedules. Use the schedule id with incidentio\_get\_schedule.
- `incidentio_get_schedule`: Get an on-call schedule. Get one on-call schedule by id, including its rotations and configuration.
- `incidentio_list_users`: List users. List users in the organisation. Filter by email or slack\_user\_id. Inactive users are left out unless include\_inactive is true.
- `incidentio_list_teams`: List teams. List teams in the organisation, with their ids. Use a team id as assignee\_team\_id in incidentio\_list\_follow\_ups.
- `incidentio_list_severities`: List severities. List the severity levels set up for incidents, with their ids and rank.
- `incidentio_list_incident_statuses`: List incident statuses. List the incident status values set up in the organisation, with their category.
- `incidentio_list_incident_types`: List incident types. List the incident types set up in the organisation, with their ids.
- `incidentio_list_custom_fields`: List custom fields. List the custom fields set up for incidents, with their types and ids.
- `incidentio_list_status_pages`: List status pages. List public status pages, with their ids and names.
- `incidentio_list_catalog_entries`: List catalog entries. List catalog entries (services, teams or other items) of one catalog type. catalog\_type\_id is required: find it with the catalog types in the dashboard.

### Your UsefulAPI plan (4)

- `incidentio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `incidentio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the incident.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `incidentio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for incident.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `incidentio_cancel_subscription`: Cancel the paid plan. Cancel every paid incident.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run incidentio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with incident.io in Claude or ChatGPT?

See which incidents are open and their severity. Check open follow-ups for a team. Check on-call rotations and who was paged. Measure alert noise by source. See [what you can do](https://usefulapi.io/incidentio/#uses) for the details.

### Is this an official incident.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by incident.io. The server calls the incident.io API with your own incident.io access, so it sees only the data that your account can see.

### How do I connect incident.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **incident.io by UsefulAPI** and the URL `https://incidentio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **incident.io API key**. Then turn on **incident.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http incidentio https://incidentio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/incidentio/#connect).

### How do I connect incident.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **incident.io by UsefulAPI** and the URL `https://incidentio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **incident.io API key**. Then install **incident.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted incident.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **incident.io API key**. See [Before you connect](https://usefulapi.io/incidentio/#setup) for where to find it.

### Do I put my incident.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **incident.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my incident.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the incident.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in incident.io.

### Can the AI change my incident.io data?

All 18 incident.io tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`incidentio_usage_status` is free). They do not change the limits of the incident.io API, which still apply. Each subscription covers this incident.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `incidentio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `incidentio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `incidentio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a incident.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `incidentio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [incident.io MCP server page](https://usefulapi.io/incidentio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
