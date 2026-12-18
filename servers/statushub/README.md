# StatusHub MCP server

> Read status pages, services, incidents and uptime; create draft incidents and updates in StatusHub. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by StatusHub).

- Server URL: https://statushub.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/statushub/

## Connect StatusHub to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name StatusHub by UsefulAPI, URL https://statushub.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StatusHub%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstatushub.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http statushub https://statushub.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install statushub@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'StatusHub by UsefulAPI' https://statushub.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add statushub --url https://statushub.usefulapi.io/mcp`, then `codex mcp login statushub`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name StatusHub by UsefulAPI, URL https://statushub.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name StatusHub by UsefulAPI, URL https://statushub.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://statushub.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StatusHub account subdomain**, **StatusHub region** and **StatusHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your StatusHub address, for example `acme` in `acme.app.statushub.io`. Create the API key in your StatusHub account. Write tools create incidents and updates as drafts that subscribers do not see, and they do not notify subscribers, unless you ask otherwise. Your key is used only to call the StatusHub API on your behalf.

## Example requests

- Which services on our status page are down or degraded right now?
- List the incidents from the last 30 days and how long each one lasted.
- Create a draft incident for the payments service with status down, without notifying subscribers.
- What was the uptime of our API service in October?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this StatusHub server only.

## Tools (18)

### Read only (12)

- `statushub_list_hubs`: List status pages. List the status pages (hubs) this API key can see, with their subdomain. Call this first to find the subdomain that other tools need.
- `statushub_get_hub`: Get a status page. Get one status page: name, subdomain, type, custom domain and product URL.
- `statushub_get_status_counters`: Get service status counters. Count the services on a status page by current condition: up, degraded-performance and down. Good first call for "is anything broken now?".
- `statushub_list_services`: List services. List the services (components) on a status page, with their group and name.
- `statushub_get_service_statuses`: Get a service's status history. Show the status changes of one service on a status page. Use the service id from statushub\_list\_services.
- `statushub_list_incidents`: List incidents. List the incidents on a status page, newest first by default. Filter by time range, affected service ids or service status.
- `statushub_get_incident`: Get an incident. Get one incident: title, author, start and end time, and flags.
- `statushub_list_incident_updates`: List incident updates. List the updates posted on one incident (investigating, identified, monitoring, resolved).
- `statushub_list_maintenances`: List maintenance events. List planned maintenance events on a status page. Filter by draft state, time range or affected services.
- `statushub_get_maintenance`: Get a maintenance event. Get one maintenance event: title, start and end time, and affected services.
- `statushub_get_uptime`: Get status page uptime. Get the uptime percentage of a whole status page for a date range (at most 18 months).
- `statushub_get_service_uptime`: Get service uptime. Get the uptime percentage of one service for a date range (at most 18 months).

### Changes data (2)

- `statushub_create_incident`: Create an incident. Create an incident with its first update. The incident starts as a draft (not shown on the status page) and subscribers are not notified, unless you set state and silent.
- `statushub_create_incident_update`: Post an incident update. Post a new update on an incident (investigating, identified, monitoring or resolved). It starts as a draft and subscribers are not notified, unless you set state and silent. A title that differs from the incident's current title RENAMES the incident.

### Your UsefulAPI plan (4)

- `statushub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `statushub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the StatusHub tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `statushub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for StatusHub (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `statushub_cancel_subscription`: Cancel the paid plan. Cancel every paid StatusHub subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run statushub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with StatusHub in Claude or ChatGPT?

Check which services are down or degraded now. Review past incidents and how long they lasted. Report uptime for the page or one service. Plan around scheduled maintenance. Draft an incident without notifying subscribers. See [what you can do](https://usefulapi.io/statushub/#uses) for the details.

### Is this an official StatusHub product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by StatusHub. The server calls the StatusHub API with your own StatusHub access, so it sees only the data that your account can see.

### How do I connect StatusHub to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **StatusHub by UsefulAPI** and the URL `https://statushub.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **StatusHub account subdomain**, **StatusHub region** and **StatusHub API key**. Then turn on **StatusHub by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http statushub https://statushub.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/statushub/#connect).

### How do I connect StatusHub to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **StatusHub by UsefulAPI** and the URL `https://statushub.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **StatusHub account subdomain**, **StatusHub region** and **StatusHub API key**. Then install **StatusHub by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted StatusHub MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **StatusHub account subdomain**, **StatusHub region** and **StatusHub API key**. See [Before you connect](https://usefulapi.io/statushub/#setup) for where to find them.

### Do I put my StatusHub key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StatusHub account subdomain**, **StatusHub region** and **StatusHub API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my StatusHub credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the StatusHub API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in StatusHub.

### Can the AI change my StatusHub data?

Yes, if you approve it. 2 of the 14 StatusHub tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`statushub_usage_status` is free). They do not change the limits of the StatusHub API, which still apply. Each subscription covers this StatusHub server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `statushub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `statushub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `statushub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a StatusHub tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `statushub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [StatusHub MCP server page](https://usefulapi.io/statushub/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
