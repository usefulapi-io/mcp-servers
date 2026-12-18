# Status.io MCP server

> Read Status.io components, incidents, maintenance; post incidents, schedule maintenance, set status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Status.io).

- Server URL: https://status-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/status-io/

## Connect Status.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Status.io by UsefulAPI, URL https://status-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Status.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstatus-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http status-io https://status-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install status-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Status.io by UsefulAPI' https://status-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add status-io --url https://status-io.usefulapi.io/mcp`, then `codex mcp login status-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Status.io by UsefulAPI, URL https://status-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Status.io by UsefulAPI, URL https://status-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://status-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID**, **API key** and **Status page id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API ID and API key in your Status.io **Dashboard → API** tab; the status page id is on the same tab. Each team member has their own pair, and the pair acts with that member's permissions. They are used only to call the Status.io API on your behalf and are never shown to anyone.

## Example requests

- Are there any active incidents on my status page right now?
- Which components are on my status page and what is their status?
- Show past incidents that were resolved recently.
- Are there any maintenance events scheduled soon?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Status.io server only.

## Tools (24)

### Read only (12)

- `statusio_get_status_summary`: Get status summary. The current state of the status page in one call: overall status, every component and container with its status code and last update, open incidents and active/upcoming maintenance. Start here.
- `statusio_list_components`: List components. List the components of the status page and the containers (data centers / locations) attached to each, with ids. Component and container ids are needed to update a status or to say what an incident affects ('\<component\_id\>-\<container\_id\>').
- `statusio_list_incidents`: List incident ids. The ids of all active and resolved incidents (ids only, no details): a quick way to see which incidents exist. Fetch one with statusio\_get\_incident.
- `statusio_list_active_incidents`: List active incidents. Active (unresolved) incidents with their messages and affected components.
- `statusio_list_resolved_incidents`: List resolved incidents. Resolved incidents (history) with their messages and affected components.
- `statusio_get_incident`: Get incident. One incident in full: components, containers, infrastructure affected and all its messages.
- `statusio_get_incident_message`: Get incident message. One message (update) of an incident: text, state, status, time and the user who posted it.
- `statusio_list_maintenance_ids`: List maintenance ids. The ids of all active, closed and upcoming maintenance events (ids only). Fetch one with statusio\_get\_maintenance.
- `statusio_list_maintenance`: List maintenance. Maintenance events in one state, with messages and affected components: pending (scheduled, not started), active (in progress) or closed (finished).
- `statusio_get_maintenance`: Get maintenance. One maintenance event in full, with all messages and the infrastructure affected.
- `statusio_get_maintenance_message`: Get maintenance message. One message of a maintenance event.
- `statusio_list_subscribers`: List subscribers. List the people and endpoints subscribed to the status page (email addresses, phone numbers, webhook hosts) with ids and their granular preferences. This is personal data of your subscribers. Webhook URLs are shortened to their host, because they can carry secrets.

### Changes data (8)

- `statusio_update_component_status`: Update component status. WRITE: change the PUBLIC status of one component/container pair (for example to degraded\_performance) without creating an incident. It changes what visitors of your status page see right away. Set it back to operational when done. Ids from statusio\_list\_components.
- `statusio_create_incident`: Create incident. WRITE: open a new incident on the PUBLIC status page. It is visible to every visitor immediately and sets the status of the affected components. No subscriber, Slack, Teams, IRC or Twitter notification is sent unless you switch it on (notify\_\*). Returns the new incident id. Say what is affected with all\_infrastructure\_affected or infrastructure\_affected pairs.
- `statusio_update_incident`: Update incident. WRITE: post a new update message on an existing incident and set its state and component status. The message is public at once. No subscriber or channel notification is sent unless you switch it on (notify\_\*). To close an incident use statusio\_resolve\_incident.
- `statusio_resolve_incident`: Resolve incident. WRITE: resolve an incident with a closing message. The affected components return to operational and the incident moves to history. No notification is sent unless you switch it on (notify\_\*).
- `statusio_schedule_maintenance`: Schedule maintenance. WRITE: schedule a planned maintenance on the PUBLIC status page. It is visible to visitors as upcoming maintenance. Subscribers are told only if you switch on notify\_now / notify\_72\_hr / notify\_24\_hr / notify\_1\_hr (all default off). With automation true Status.io starts and ends it by itself at the planned times. Returns the maintenance id.
- `statusio_start_maintenance`: Start maintenance. WRITE: start a scheduled maintenance now; it moves from pending to active and the affected components show planned maintenance. The message is public at once. No notification is sent unless you switch it on (notify\_\*).
- `statusio_update_maintenance`: Update maintenance. WRITE: post a new status message on an active maintenance event. The message is public at once. No notification is sent unless you switch it on (notify\_\*).
- `statusio_finish_maintenance`: Finish maintenance. WRITE: finish an active maintenance event; it moves to history and the affected components return to operational. The message is public at once. No notification is sent unless you switch it on (notify\_\*).

### Your UsefulAPI plan (4)

- `statusio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `statusio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Status.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `statusio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Status.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `statusio_cancel_subscription`: Cancel the paid plan. Cancel every paid Status.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run statusio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Status.io in Claude or ChatGPT?

Check the current state of your status page. Review active or resolved incidents and their updates. See pending, active or finished maintenance. Open an incident, post updates and resolve it. Schedule, start and finish a maintenance event. Change a component's public status. See [what you can do](https://usefulapi.io/status-io/#uses) for the details.

### Is this an official Status.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Status.io. The server calls the Status.io API with your own Status.io access, so it sees only the data that your account can see.

### How do I connect Status.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Status.io by UsefulAPI** and the URL `https://status-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API ID**, **API key** and **Status page id**. Then turn on **Status.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http status-io https://status-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/status-io/#connect).

### How do I connect Status.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Status.io by UsefulAPI** and the URL `https://status-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API ID**, **API key** and **Status page id**. Then install **Status.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Status.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API ID**, **API key** and **Status page id**. See [Before you connect](https://usefulapi.io/status-io/#setup) for where to find them.

### Do I put my Status.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API ID**, **API key** and **Status page id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Status.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Status.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Status.io.

### Can the AI change my Status.io data?

Yes, if you approve it. 8 of the 20 Status.io tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`statusio_usage_status` is free). They do not change the limits of the Status.io API, which still apply. Each subscription covers this Status.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `statusio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `statusio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `statusio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Status.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `statusio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Status.io MCP server page](https://usefulapi.io/status-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
