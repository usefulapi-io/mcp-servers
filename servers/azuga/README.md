# Azuga MCP server

> Read driver scores, trips, driving events, vehicle locations and fault codes in Azuga. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Azuga).

- Server URL: https://azuga.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/azuga/

## Connect Azuga to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Azuga by UsefulAPI, URL https://azuga.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Azuga%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fazuga.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http azuga https://azuga.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install azuga@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Azuga by UsefulAPI' https://azuga.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add azuga --url https://azuga.usefulapi.io/mcp`, then `codex mcp login azuga`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Azuga by UsefulAPI, URL https://azuga.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Azuga by UsefulAPI, URL https://azuga.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://azuga.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Azuga Webservices API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Azuga web portal: **Admin → Users**, column **Webservices API key**. Your key is used only to call the Azuga API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which drivers had the most harsh-braking events this month? Show their fleet scores.
- Show me the events on trip 561TRP12 and where each one happened.
- Where is each vehicle right now, and which ones are idling?
- List the diagnostic trouble codes our vehicles reported last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Azuga server only.

## Tools (20)

### Read only (16)

- `azuga_get_profile`: Get profile. Get the signed-in Azuga user's profile: user name, device, vehicle, fleet score, reward counts and privileges. Also the cheapest authenticated call.
- `azuga_list_driver_scores`: List driver scores. List driver scores with rank, fleet score, and the speeding, braking, hard-acceleration and idling sub-scores. Per driver, not per group.
- `azuga_list_trips`: List trips. List trips that started and ended between two times, with distance, duration and trip ids.
- `azuga_get_trip_events`: Get trip events. Get the driving events of one trip: hard braking, extreme braking, sudden acceleration, over-speeding and idling, with time, speed, location and fuel. Good first workflow for harsh-driving reviews. Azuga: GET /trip/eventdetail.json (reports host).
- `azuga_list_events`: List vehicle events. List fleet events for vehicles or groups between two times, for example speeding, idling or device events, with sorting and paging. Azuga: POST /events.json (read only).
- `azuga_list_live_locations`: List live vehicle status. List the live status and last known location of vehicles, optionally filtered by vehicle or group.
- `azuga_get_vehicle_location`: Get last vehicle location. Get the last known location of one tracked user (username of the device holder).
- `azuga_list_vehicles`: List vehicles. List vehicles with their names, ids, groups and device details. Filter by name, group or id.
- `azuga_list_drivers`: List drivers. List users of the account of one type (default driver), with names, usernames and ids.
- `azuga_list_groups`: List groups. List vehicle and driver groups, with ids and names.
- `azuga_list_geofences`: List geofences. List geofences (virtual areas), with names and shapes. Filter by name or group.
- `azuga_list_landmarks`: List landmarks. List landmarks (points of interest), with names, types and addresses. Filter by name, group or type.
- `azuga_get_breadcrumbs`: Get vehicle breadcrumb trail. Get the GPS trail of one vehicle (by name or VIN) between two UTC times, one point per recording, paged.
- `azuga_list_pairing_history`: List device pairing history. List which driver was paired with which vehicle or device, between two times.
- `azuga_list_rewards`: List reward history. List driver rewards between two times, with status (pending, processed or all).
- `azuga_get_vehicle_diagnostics`: Get vehicle diagnostic trouble codes. Get OBD diagnostic trouble codes (DTCs) reported by vehicles in a period, with code, definition, vehicle, location and time. Several vehicles per call. Azuga: POST /diagnostics.json (read only).

### Your UsefulAPI plan (4)

- `azuga_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `azuga_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Azuga tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `azuga_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Azuga (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `azuga_cancel_subscription`: Cancel the paid plan. Cancel every paid Azuga subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run azuga\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Azuga in Claude or ChatGPT?

Find drivers who need coaching. Review the events of one trip. See where vehicles are now. Check diagnostic trouble codes for a week. Review driver rewards. See [what you can do](https://usefulapi.io/azuga/#uses) for the details.

### Is this an official Azuga product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Azuga. The server calls the Azuga API with your own Azuga access, so it sees only the data that your account can see.

### How do I connect Azuga to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Azuga by UsefulAPI** and the URL `https://azuga.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Azuga Webservices API key**. Then turn on **Azuga by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http azuga https://azuga.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/azuga/#connect).

### How do I connect Azuga to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Azuga by UsefulAPI** and the URL `https://azuga.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Azuga Webservices API key**. Then install **Azuga by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Azuga MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Azuga Webservices API key**. See [Before you connect](https://usefulapi.io/azuga/#setup) for where to find it.

### Do I put my Azuga key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Azuga Webservices API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Azuga credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Azuga API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Azuga.

### Can the AI change my Azuga data?

All 16 Azuga tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`azuga_usage_status` is free). They do not change the limits of the Azuga API, which still apply. Each subscription covers this Azuga server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `azuga_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `azuga_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `azuga_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Azuga tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `azuga_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Azuga MCP server page](https://usefulapi.io/azuga/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
