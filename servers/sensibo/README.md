# Sensibo MCP server

> Read room temperature, humidity and AC state; set AC power, mode, temperature and timers in Sensibo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sensibo).

- Server URL: https://sensibo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sensibo/

## Connect Sensibo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sensibo by UsefulAPI, URL https://sensibo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sensibo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsensibo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sensibo https://sensibo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sensibo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sensibo by UsefulAPI' https://sensibo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sensibo --url https://sensibo.usefulapi.io/mcp`, then `codex mcp login sensibo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sensibo by UsefulAPI, URL https://sensibo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sensibo by UsefulAPI, URL https://sensibo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sensibo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sensibo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it at **home.sensibo.com/me/api** (sign in, then **Add API key**). The key controls the devices in your account; delete it there to revoke access. Your key is used only to call the Sensibo API on your behalf; it is never shown to anyone.

## Example requests

- What is the temperature and humidity in the bedroom right now?
- Turn on the living room AC in cool mode at 23 degrees.
- Set a timer to switch off the office AC in 2 hours.
- Show the bedroom temperature over the last 24 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sensibo server only.

## Tools (18)

### Read only (11)

- `sensibo_list_devices`: List devices. List the Sensibo devices (pods) on the account: id, room name, model, firmware, connection status, current AC state (on/off, mode, target temperature, fan, swing) and the latest measurements (temperature, humidity). Use the ids in the other tools. Location, Wi-Fi and network details are never returned.
- `sensibo_get_device`: Get device. One Sensibo device: room, model, firmware, connection status, current AC state, latest measurements, active timer and Climate React summary. For the modes, fan levels and temperature ranges the device supports use sensibo\_get\_capabilities.
- `sensibo_get_capabilities`: Get device capabilities. What this device's AC accepts: for each mode (cool, heat, fan, dry, auto) the valid fan levels, swing positions, light settings and the target temperature values per unit (C and F), plus the current AC state. Read this before sensibo\_set\_ac\_state. GET /pods/{device\_id}?fields=remoteCapabilities,acState.
- `sensibo_get_measurements`: Get current measurements. The latest sensor readings of a device: temperature, humidity and, depending on the model, air quality values (TVOC, CO2, PM2.5), with timestamps.
- `sensibo_get_ac_states`: Get AC state history. The most recent AC states of a device (newest first): what was set, when, and whether it succeeded.
- `sensibo_get_historical_measurements`: Get historical measurements. Past temperature and humidity readings of a device over the last N days (1-7). The reply can be long for several days.
- `sensibo_get_device_events`: Get device events. Recent events of a device (AC state changes, schedule and Climate React changes, motion, door, geofence events) with id, time, kind and description, newest kept first up to the limit.
- `sensibo_get_timer`: Get timer. The device's pending timer (when it fires and the AC state it will set), or none.
- `sensibo_list_schedules`: List schedules. The device's schedules: id, days, time, the AC state each applies and whether it is enabled.
- `sensibo_get_schedule`: Get schedule. One schedule of a device.
- `sensibo_get_climate_react`: Get Climate React settings. The device's Climate React (smart mode) settings: whether it is enabled, the temperature or humidity thresholds and the AC states it applies. Read-only.

### Changes data (3)

- `sensibo_set_ac_state`: Set AC state. WRITE: changes the real air conditioner or heat pump immediately (power, mode, fan, swing, target temperature). Pass only what should change; the rest is kept from the device's current state. The result is checked against the device's own capabilities first: an unsupported mode, fan level or a temperature outside the device's range for that mode is refused and nothing is sent. Turning the AC on needs a target temperature in modes that have one.
- `sensibo_set_timer`: Set timer. WRITE: sets (replacing any existing) timer that will change the real air conditioner after N minutes, e.g. turn it off in 30 minutes. Pass the AC state to apply when the timer fires (on, and for turning on also mode and target\_temperature); the rest is kept from the current state. Checked against the device's capabilities like sensibo\_set\_ac\_state. Does not change the AC now.
- `sensibo_clear_timer`: Clear timer. WRITE: deletes the device's pending timer, so the AC change it was going to make will not happen. Does not change the AC now.

### Your UsefulAPI plan (4)

- `sensibo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sensibo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sensibo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sensibo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sensibo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sensibo_cancel_subscription`: Cancel the paid plan. Cancel every paid Sensibo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sensibo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sensibo in Claude or ChatGPT?

Check room temperature and humidity. Review temperature history. Check what the AC accepts before a change. Turn on the AC at a set temperature. Switch the AC off after a delay. See [what you can do](https://usefulapi.io/sensibo/#uses) for the details.

### Is this an official Sensibo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sensibo. The server calls the Sensibo API with your own Sensibo access, so it sees only the data that your account can see.

### How do I connect Sensibo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sensibo by UsefulAPI** and the URL `https://sensibo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sensibo API key**. Then turn on **Sensibo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sensibo https://sensibo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sensibo/#connect).

### How do I connect Sensibo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sensibo by UsefulAPI** and the URL `https://sensibo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sensibo API key**. Then install **Sensibo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sensibo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sensibo API key**. See [Before you connect](https://usefulapi.io/sensibo/#setup) for where to find it.

### Do I put my Sensibo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sensibo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sensibo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sensibo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sensibo.

### Can the AI change my Sensibo data?

Yes, if you approve it. 3 of the 14 Sensibo tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sensibo_usage_status` is free). They do not change the limits of the Sensibo API, which still apply. Each subscription covers this Sensibo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sensibo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sensibo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sensibo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sensibo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sensibo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sensibo MCP server page](https://usefulapi.io/sensibo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
