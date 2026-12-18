# GPS Insight MCP server

> Read vehicles, positions, idle time, fault codes, driving scores and alerts in GPS Insight. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GPS Insight).

- Server URL: https://gps-insight.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gps-insight/

## Connect GPS Insight to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GPS Insight by UsefulAPI, URL https://gps-insight.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GPS%20Insight%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgps-insight.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gps-insight https://gps-insight.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gps-insight@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GPS Insight by UsefulAPI' https://gps-insight.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gps-insight --url https://gps-insight.usefulapi.io/mcp`, then `codex mcp login gps-insight`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GPS Insight by UsefulAPI, URL https://gps-insight.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GPS Insight by UsefulAPI, URL https://gps-insight.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gps-insight.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GPS Insight username**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

API access must be on for your GPS Insight account, and GPS Insight may charge for it. Create the App Token in the portal: **Account → Manage Users → Manage access to api V2 functions → API App**. Use an API user for API access only. GPS Insight's terms let GPS Insight use Customer Data to develop and train AI and machine-learning technologies. Your details are used only to call your own GPS Insight account and are never shown to anyone.

## Example requests

- Which of our vehicles are idling right now, and where are they?
- Show the speeding and idle alerts from the last 3 days for the Delivery group.
- Which vehicles reported fault codes on 10/3/2026, and what do they mean?
- Give me the fuel card transactions for Truck 150 this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GPS Insight server only.

## Tools (19)

### Read only (15)

- `gpsinsight_list_vehicles`: List vehicles. List the vehicles on the account with their ids, VINs and labels. Use details=1 for all columns, or a comma list such as make,model,odometer. Good first call to find a vehicle.
- `gpsinsight_read_vehicle`: Read a vehicle. Read the record of one vehicle: id, VIN, label and serial number.
- `gpsinsight_vehicle_location`: Get vehicle location. Get the latest position of one vehicle: address, landmark, speed, heading, ignition, odometer, driver and inputs.
- `gpsinsight_vehicle_history`: Get vehicle position history. Get the recorded positions of one vehicle between two times, with speed, ignition and odometer.
- `gpsinsight_vehicle_idle_detail`: Get vehicle idle detail. List the idle periods of one vehicle on one day, with place, duration and fuel used while idling.
- `gpsinsight_vehicle_dtc`: Get vehicle fault codes. List the diagnostic trouble codes (DTC) one vehicle reported on one day, with counts and times.
- `gpsinsight_vehicle_scorecard`: Get vehicle scorecard. Get the driving score of one vehicle for a period, with daily scores and the events behind them.
- `gpsinsight_vehicle_fuel_card_transactions`: List fuel card transactions. List the fuel card transactions of one vehicle between two days.
- `gpsinsight_list_vehicle_groups`: List vehicle groups. List the vehicle groups with their ids and vehicle counts.
- `gpsinsight_list_drivers`: List drivers. List the drivers on the account with their ids and contact fields.
- `gpsinsight_list_users`: List portal users. List the portal users on the account with their usernames and names.
- `gpsinsight_list_landmarks`: List landmarks. List the landmarks (named places with a radius or polygon), optionally one landmark group.
- `gpsinsight_list_alerts`: List alert types. List the alert types configured on the account and whether each one is active.
- `gpsinsight_alert_history`: Get alert history. List alert events, for one vehicle or one alert id, from the last alert\_minutes\_age minutes.
- `gpsinsight_reverse_geocode`: Reverse geocode a point. Turn a latitude and longitude into a street address and city.

### Your UsefulAPI plan (4)

- `gpsinsight_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gpsinsight_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GPS Insight tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gpsinsight_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GPS Insight (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gpsinsight_cancel_subscription`: Cancel the paid plan. Cancel every paid GPS Insight subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gpsinsight\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GPS Insight in Claude or ChatGPT?

See where vehicles are now. Review idle time and fault codes for a day. Compare driving scores for a period. Check fuel card spend for a vehicle. Review alerts of the last days. See [what you can do](https://usefulapi.io/gps-insight/#uses) for the details.

### Is this an official GPS Insight product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GPS Insight. The server calls the GPS Insight API with your own GPS Insight access, so it sees only the data that your account can see.

### How do I connect GPS Insight to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GPS Insight by UsefulAPI** and the URL `https://gps-insight.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GPS Insight username**. Then turn on **GPS Insight by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gps-insight https://gps-insight.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gps-insight/#connect).

### How do I connect GPS Insight to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GPS Insight by UsefulAPI** and the URL `https://gps-insight.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GPS Insight username**. Then install **GPS Insight by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GPS Insight MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GPS Insight username**. See [Before you connect](https://usefulapi.io/gps-insight/#setup) for where to find it.

### Do I put my GPS Insight key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GPS Insight username**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GPS Insight credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GPS Insight API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GPS Insight.

### Can the AI change my GPS Insight data?

All 15 GPS Insight tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gpsinsight_usage_status` is free). They do not change the limits of the GPS Insight API, which still apply. Each subscription covers this GPS Insight server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gpsinsight_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gpsinsight_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gpsinsight_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GPS Insight tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gpsinsight_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GPS Insight MCP server page](https://usefulapi.io/gps-insight/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
