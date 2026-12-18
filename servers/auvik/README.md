# Auvik MCP server

> Read devices, networks, alerts and statistics; dismiss alerts in Auvik. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Auvik).

- Server URL: https://auvik.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/auvik/

## Connect Auvik to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Auvik by UsefulAPI, URL https://auvik.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Auvik%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fauvik.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http auvik https://auvik.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install auvik@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Auvik by UsefulAPI' https://auvik.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add auvik --url https://auvik.usefulapi.io/mcp`, then `codex mcp login auvik`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Auvik by UsefulAPI, URL https://auvik.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Auvik by UsefulAPI, URL https://auvik.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://auvik.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Auvik username (login email)**, **Auvik API key** and **Auvik region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key in Auvik under your user profile. The Auvik user needs role permissions for each API you call. The region is the part of your Auvik web address before **.my.auvik.com**, for example **us1**. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which devices in our client networks are offline right now?
- Show the critical alerts raised in the last 24 hours, with their devices.
- How much bandwidth did this router use per hour yesterday?
- List the networks and the interfaces of one client tenant.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Auvik server only.

## Tools (15)

### Read only (10)

- `auvik_list_tenants`: List tenants. List the tenants (clients and multi-clients) this Auvik user can access. Call this first: the tenant IDs feed the tenants filter of the other tools.
- `auvik_list_devices`: List devices. List devices Auvik discovered, with name, type, make and model, IP addresses and online status. Filter by network, status or last-seen time.
- `auvik_get_device`: Get a device. Get one device by ID with its name, type, make and model, IP addresses and online status.
- `auvik_list_networks`: List networks. List networks Auvik discovered (routed, VLAN, Wi-Fi, layer 2 and others), with name, type and scan status.
- `auvik_get_network`: Get a network. Get one network by ID with its name, type, scan status and description.
- `auvik_list_interfaces`: List interfaces. List device interfaces with name, type, MAC and IP addresses, speed, and admin and operational status.
- `auvik_list_alerts`: List alerts. List alerts Auvik raised, with severity, status, detection time and dismissed flag. Filter by severity, status, time window or device.
- `auvik_get_alert`: Get an alert. Get one alert by ID with its name, description, severity, status and external ticket data.
- `auvik_get_device_statistics`: Get device statistics. Get device metrics over a time range: bandwidth, CPU, memory, storage or packet counts, per minute, hour or day.
- `auvik_get_client_usage`: Get client usage. Get the usage summary of a client and its child tenants for a date range.

### Changes data (1)

- `auvik_dismiss_alert`: Dismiss an alert. Dismiss one alert in Auvik, so it no longer shows as active. This changes alert state in Auvik; call it only when the user asks.

### Your UsefulAPI plan (4)

- `auvik_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `auvik_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Auvik tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `auvik_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Auvik (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `auvik_cancel_subscription`: Cancel the paid plan. Cancel every paid Auvik subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run auvik\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Auvik in Claude or ChatGPT?

Find devices that are offline now. Review critical alerts from the last day. Read bandwidth and CPU of a device. Map the networks and interfaces of a device. Dismiss an alert that is handled. See [what you can do](https://usefulapi.io/auvik/#uses) for the details.

### Is this an official Auvik product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Auvik. The server calls the Auvik API with your own Auvik access, so it sees only the data that your account can see.

### How do I connect Auvik to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Auvik by UsefulAPI** and the URL `https://auvik.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Auvik username (login email)**, **Auvik API key** and **Auvik region**. Then turn on **Auvik by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http auvik https://auvik.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/auvik/#connect).

### How do I connect Auvik to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Auvik by UsefulAPI** and the URL `https://auvik.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Auvik username (login email)**, **Auvik API key** and **Auvik region**. Then install **Auvik by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Auvik MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Auvik username (login email)**, **Auvik API key** and **Auvik region**. See [Before you connect](https://usefulapi.io/auvik/#setup) for where to find them.

### Do I put my Auvik key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Auvik username (login email)**, **Auvik API key** and **Auvik region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Auvik credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Auvik API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Auvik.

### Can the AI change my Auvik data?

Yes, if you approve it. 1 of the 11 Auvik tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`auvik_usage_status` is free). They do not change the limits of the Auvik API, which still apply. Each subscription covers this Auvik server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `auvik_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `auvik_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `auvik_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Auvik tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `auvik_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Auvik MCP server page](https://usefulapi.io/auvik/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
