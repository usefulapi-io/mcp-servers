# Statuspage MCP server

> Read pages, components, incidents and maintenances; create and update incidents in Statuspage. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Statuspage).

- Server URL: https://statuspage.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/statuspage/

## Connect Statuspage to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Statuspage by UsefulAPI, URL https://statuspage.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Statuspage%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstatuspage.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http statuspage https://statuspage.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install statuspage@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Statuspage by UsefulAPI' https://statuspage.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add statuspage --url https://statuspage.usefulapi.io/mcp`, then `codex mcp login statuspage`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Statuspage by UsefulAPI, URL https://statuspage.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Statuspage by UsefulAPI, URL https://statuspage.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://statuspage.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Statuspage API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Statuspage, open your user menu (bottom left) → **API info** and copy the API key. The key is used only to call the API for you and to derive a private account id.

## Example requests

- Which components on our status page are not operational right now?
- Show the open incidents and the last update of each.
- What was the uptime of our API component in October?
- Set the checkout component to degraded performance.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Statuspage server only.

## Tools (19)

### Read only (12)

- `statuspage_list_pages`: List status pages. List the status pages the API key can see, with ids, names and subdomains. Start here to get a page\_id.
- `statuspage_get_page`: Get a status page. Get the profile of one status page (name, subdomain, domain, time zone, notification settings).
- `statuspage_list_components`: List components. List the components of a page with their current status (operational, degraded\_performance, partial\_outage, major\_outage, under\_maintenance).
- `statuspage_get_component`: Get a component. Get one component with its status, group and description.
- `statuspage_get_component_uptime`: Get component uptime. Get uptime data for one component over a date range (default: the last 90 days). Dates are ISO 8601.
- `statuspage_list_component_groups`: List component groups. List the component groups of a page.
- `statuspage_list_incidents`: List incidents. List incidents of a page, newest first. Use q to search by name, status or impact text.
- `statuspage_list_unresolved_incidents`: List unresolved incidents. List incidents that are not resolved yet (investigating, identified, monitoring).
- `statuspage_list_maintenances`: List maintenances. List scheduled maintenances of a page. kind: scheduled (all planned), upcoming (not started) or active (in progress).
- `statuspage_get_incident`: Get an incident. Get one incident with its full update timeline and affected components.
- `statuspage_count_subscribers`: Count subscribers. Count the subscribers of a page by type (email, sms, webhook and others).
- `statuspage_list_metrics`: List metrics. List the metrics shown on a page (for example response time).

### Changes data (3)

- `statuspage_update_component_status`: Update a component status. WRITE, public. Set the status of one component on the live status page. Visitors see the change at once.
- `statuspage_create_incident`: Create an incident. WRITE, public. Create a real-time incident on the live status page. It is visible to visitors. With deliver\_notifications true (the default of Statuspage) it also sends messages to subscribers. A second call creates a second incident.
- `statuspage_update_incident`: Update an incident. WRITE, public. Post a new update on an incident: change its status, add update text, or set the status of components. Each call with body adds a new timeline entry and can notify subscribers, so do not repeat it. Setting status resolved closes the incident.

### Your UsefulAPI plan (4)

- `statuspage_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `statuspage_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Statuspage tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `statuspage_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Statuspage (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `statuspage_cancel_subscription`: Cancel the paid plan. Cancel every paid Statuspage subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run statuspage\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Statuspage in Claude or ChatGPT?

Check what is broken now. Review the uptime of a component. Prepare a post-incident review. Open an incident. Post an update. See [what you can do](https://usefulapi.io/statuspage/#uses) for the details.

### Is this an official Statuspage product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Statuspage. The server calls the Statuspage API with your own Statuspage access, so it sees only the data that your account can see.

### How do I connect Statuspage to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Statuspage by UsefulAPI** and the URL `https://statuspage.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Statuspage API key**. Then turn on **Statuspage by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http statuspage https://statuspage.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/statuspage/#connect).

### How do I connect Statuspage to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Statuspage by UsefulAPI** and the URL `https://statuspage.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Statuspage API key**. Then install **Statuspage by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Statuspage MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Statuspage API key**. See [Before you connect](https://usefulapi.io/statuspage/#setup) for where to find it.

### Do I put my Statuspage key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Statuspage API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Statuspage credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Statuspage API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Statuspage.

### Can the AI change my Statuspage data?

Yes, if you approve it. 3 of the 15 Statuspage tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`statuspage_usage_status` is free). They do not change the limits of the Statuspage API, which still apply. Each subscription covers this Statuspage server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `statuspage_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `statuspage_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `statuspage_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Statuspage tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `statuspage_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Statuspage MCP server page](https://usefulapi.io/statuspage/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
