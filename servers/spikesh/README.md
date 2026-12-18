# Spike.sh MCP server

> Read Spike.sh incidents, on-call, escalations and services; acknowledge, resolve, set priority. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spike.sh).

- Server URL: https://spikesh.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spikesh/

## Connect Spike.sh to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spike.sh by UsefulAPI, URL https://spikesh.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spike.sh%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspikesh.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spikesh https://spikesh.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spikesh@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spike.sh by UsefulAPI' https://spikesh.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spikesh --url https://spikesh.usefulapi.io/mcp`, then `codex mcp login spikesh`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spike.sh by UsefulAPI, URL https://spikesh.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spike.sh by UsefulAPI, URL https://spikesh.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spikesh.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spike.sh API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Spike.sh dashboard → **Settings → API** ([app.spike.sh/api](https://app.spike.sh/api)). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which incidents are open and unacknowledged for our team right now?
- Who is on call next, and when does their shift start?
- Show the activity log for incident number 1042.
- Show triggered incidents for our team and their current priorities.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Spike.sh server only.

## Tools (20)

### Read only (13)

- `spike_list_teams`: List teams. List all teams in the Spike.sh organization — {teams:\[{\_id, name, uid, private, org}\]}. NOT team-scoped (no x-team-id needed). The `_id` values here are what you pass as `teamId` (x-team-id) to every other tool.
- `spike_list_incidents`: List incidents. List incidents for a team — {incidents:\[...\], totalIncidents, totalOpenIncidents, pagination}. Each incident carries title, status, priority, severity, and timing. Spike: GET /incidents (team-scoped).
- `spike_list_triggered_incidents`: List triggered incidents. List currently TRIGGERED (open, unacknowledged) incidents for a team — the active fire-fighting queue. Spike: GET /incidents/triggered (team-scoped).
- `spike_list_acknowledged_incidents`: List acknowledged incidents. List currently ACKNOWLEDGED (being worked on, not yet resolved) incidents for a team. Spike: GET /incidents/acknowledged (team-scoped).
- `spike_get_incident`: Get incident. Get a single incident's full detail by its counterId — {incident, duration, metadata, comments, repeatedIncidents}. Spike: GET /incidents/{counterId} (team-scoped).
- `spike_get_incident_activity_log`: Get incident activity log. Get the chronological activity log for an incident — {incident, activities:\[...\]} (who acknowledged/resolved/commented and when). Spike: GET /incidents/{counterId}/activity-log (team-scoped).
- `spike_list_on_calls`: List on-call schedules. List a team's on-call schedules — {oncalls:\[...\]}. Each on-call has an id, name, timezone, and layers. Use the id with spike\_get\_on\_call / spike\_who\_is\_on\_call\_next. Spike: GET /on-calls (team-scoped).
- `spike_get_on_call`: Get on-call schedule. Get one on-call schedule by id — {oncall:{\_id, name, timezone, teams, users, activeShift, renderedShifts}}. `from` optionally sets the window start for rendered shifts. Spike: GET /on-calls/{oncallId} (team-scoped).
- `spike_who_is_on_call_next`: Who is on call next. Get the NEXT scheduled shift for an on-call schedule — {nextShift:{userId, startTimeInUTC, endTimeInUTC}} (or {} if none). Spike: GET /on-calls/{oncallId}/who-is-on-call-next (team-scoped).
- `spike_list_escalations`: List escalation policies. List a team's escalation policies — {totalEscalations, escalations:\[{\_id, name, teams, org}\], pagination}. Spike: GET /escalations (team-scoped).
- `spike_get_escalation`: Get escalation policy. Get one escalation policy by id — {escalation, integrations:\[...\], isPinned, alertRules}. Spike: GET /escalations/{escalationId} (team-scoped).
- `spike_list_services`: List services. List a team's services — {totalServices, services:\[{\_id, counterId, name, desc, teams, org}\], pagination}. Spike: GET /services (team-scoped).
- `spike_get_service`: Get service. Get one service by its counterId — {service, org, openIncidentsCountForService, incidents, badgeURL}. Spike: GET /services/{counterId} (team-scoped).

### Changes data (3)

- `spike_acknowledge_incidents`: Acknowledge incidents. ACKNOWLEDGES one or more incidents — this CHANGES live incident state (stops escalation and marks them as being worked on). Spike: POST /incidents/acknowledge with {ids:\[...\]}.
- `spike_resolve_incidents`: Resolve incidents. RESOLVES (closes) one or more incidents — this CHANGES live incident state and marks them done. Spike: POST /incidents/resolve with {ids:\[...\]}.
- `spike_set_incident_priority`: Set incident priority. Sets the PRIORITY (p1..p5) on one or more incidents — this CHANGES live incident state. Spike: POST /incidents/priority with {ids:\[...\], priority}.

### Your UsefulAPI plan (4)

- `spike_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spike_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spike.sh tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spike_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spike.sh (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spike_cancel_subscription`: Cancel the paid plan. Cancel every paid Spike.sh subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spike\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spike.sh in Claude or ChatGPT?

See which incidents are open and unacknowledged. Review an incident and its activity log. Find who is on call next. Check escalation policies and services. Acknowledge or resolve incidents and set priority. See [what you can do](https://usefulapi.io/spikesh/#uses) for the details.

### Is this an official Spike.sh product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spike.sh. The server calls the Spike.sh API with your own Spike.sh access, so it sees only the data that your account can see.

### How do I connect Spike.sh to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spike.sh by UsefulAPI** and the URL `https://spikesh.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spike.sh API key**. Then turn on **Spike.sh by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spikesh https://spikesh.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spikesh/#connect).

### How do I connect Spike.sh to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spike.sh by UsefulAPI** and the URL `https://spikesh.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spike.sh API key**. Then install **Spike.sh by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spike.sh MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spike.sh API key**. See [Before you connect](https://usefulapi.io/spikesh/#setup) for where to find it.

### Do I put my Spike.sh key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spike.sh API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spike.sh credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spike.sh API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spike.sh.

### Can the AI change my Spike.sh data?

Yes, if you approve it. 3 of the 16 Spike.sh tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spike_usage_status` is free). They do not change the limits of the Spike.sh API, which still apply. Each subscription covers this Spike.sh server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spike_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spike_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spike_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spike.sh tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spike_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spike.sh MCP server page](https://usefulapi.io/spikesh/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
