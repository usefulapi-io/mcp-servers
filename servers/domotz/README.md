# Domotz MCP server

> Read devices, alerts and audit logs; resolve alerts and set inventory fields in Domotz. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Domotz).

- Server URL: https://domotz.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/domotz/

## Connect Domotz to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Domotz by UsefulAPI, URL https://domotz.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Domotz%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdomotz.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http domotz https://domotz.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install domotz@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Domotz by UsefulAPI' https://domotz.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add domotz --url https://domotz.usefulapi.io/mcp`, then `codex mcp login domotz`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Domotz by UsefulAPI, URL https://domotz.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Domotz by UsefulAPI, URL https://domotz.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://domotz.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Domotz region** and **Domotz API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Domotz open **Settings → API Keys** and create a key. The key is shown once. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which devices are offline across our collectors right now?
- Show the open critical alerts from the last 24 hours and the device each one is on.
- List the unmanaged devices on the office collector so I can decide what to monitor.
- Set the inventory field 'Owner' on device 1234 to 'Network team'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Domotz server only.

## Tools (26)

### Read only (20)

- `domotz_get_account`: Get account details. Return the Domotz account the API key belongs to. Good first call to confirm the connection.
- `domotz_get_api_usage`: Get API usage and limits. Return API usage and the limits of the subscription (the API Calls allowance).
- `domotz_list_organizations`: List organizations. List the organizations (customers or sites) in the account, with optional filters. Use the ids to find their collectors.
- `domotz_list_collectors`: List collectors. List the Domotz collectors (agents) that monitor the networks, with their names and teams.
- `domotz_get_collector`: Get a collector. Return one collector's details: name, status, version and team.
- `domotz_get_collector_uptime`: Get collector uptime. Return the uptime of one collector over a time window.
- `domotz_get_network_topology`: Get network topology. Return the network topology that one collector sees: devices and their links.
- `domotz_list_devices`: List devices. List the devices that one collector monitors: IP, MAC, type, vendor and status. Hidden devices are off by default.
- `domotz_list_unmanaged_devices`: List unmanaged devices. List the devices of one collector that are found but not monitored (unmanaged).
- `domotz_get_device`: Get a device. Return one device's details: addresses, type, vendor, model and status.
- `domotz_get_device_uptime`: Get device uptime. Return the uptime of one device over a time window.
- `domotz_get_device_status_history`: Get device status history. Return the online and offline changes of one device over a time window (state change history).
- `domotz_get_device_rtd_history`: Get device round-trip history. Return the round-trip delay (RTD, ping latency) statistics of one device over a time window.
- `domotz_get_device_inventory`: Get device inventory. Return the inventory fields (custom owner, location and similar values) of one device.
- `domotz_list_device_variables`: List device variables. List the variables (metrics and values Domotz reads from one device) with paging and filters.
- `domotz_list_alerts`: List alerts. List alert events in a time window, newest first. Filter by severity, status (Open or Resolved), rule, collector or device.
- `domotz_list_alert_rules`: List alert rules. List the alert rules of the account: what triggers an alert and how it is sent.
- `domotz_get_alert_rule`: Get an alert rule. Return one alert rule's details and conditions.
- `domotz_list_contact_channels`: List contact channels. List the contact channels that alerts are sent to (for example Teams, Slack or webhook targets).
- `domotz_list_audit_logs`: List audit logs. List account actions in a time window, newest first: who did what, from which surface, and on which collector or device.

### Changes data (2)

- `domotz_resolve_alert`: Resolve an alert. Resolve one active alert by hand. The API records the account that resolved it. Changes alert state: confirm with the user first.
- `domotz_set_device_inventory_field`: Set a device inventory field. Set the value of one inventory field on one device (max 255 characters; null is not accepted). Repeating the call with the same value gives the same result.

### Your UsefulAPI plan (4)

- `domotz_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `domotz_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Domotz tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `domotz_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Domotz (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `domotz_cancel_subscription`: Cancel the paid plan. Cancel every paid Domotz subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run domotz\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Domotz in Claude or ChatGPT?

Find devices that are offline across collectors. Review outages and latency of one device. Review open alerts and the rules behind them. Find unmanaged devices to decide what to monitor. Resolve an alert after the fix. Set an owner on a device inventory field. See [what you can do](https://usefulapi.io/domotz/#uses) for the details.

### Is this an official Domotz product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Domotz. The server calls the Domotz API with your own Domotz access, so it sees only the data that your account can see.

### How do I connect Domotz to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Domotz by UsefulAPI** and the URL `https://domotz.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Domotz region** and **Domotz API key**. Then turn on **Domotz by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http domotz https://domotz.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/domotz/#connect).

### How do I connect Domotz to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Domotz by UsefulAPI** and the URL `https://domotz.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Domotz region** and **Domotz API key**. Then install **Domotz by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Domotz MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Domotz region** and **Domotz API key**. See [Before you connect](https://usefulapi.io/domotz/#setup) for where to find them.

### Do I put my Domotz key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Domotz region** and **Domotz API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Domotz credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Domotz API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Domotz.

### Can the AI change my Domotz data?

Yes, if you approve it. 2 of the 22 Domotz tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`domotz_usage_status` is free). They do not change the limits of the Domotz API, which still apply. Each subscription covers this Domotz server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `domotz_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `domotz_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `domotz_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Domotz tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `domotz_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Domotz MCP server page](https://usefulapi.io/domotz/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
