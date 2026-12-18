# PestScan MCP server

> Read customers, locations, orders, appointments, infestations and bait stations in PestScan. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PestScan).

- Server URL: https://pestscan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pestscan/

## Connect PestScan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PestScan by UsefulAPI, URL https://pestscan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PestScan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpestscan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pestscan https://pestscan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pestscan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PestScan by UsefulAPI' https://pestscan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pestscan --url https://pestscan.usefulapi.io/mcp`, then `codex mcp login pestscan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PestScan by UsefulAPI, URL https://pestscan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PestScan by UsefulAPI, URL https://pestscan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pestscan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PestScan appCustomerId**, **PestScan API username** and **PestScan API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

PestScan supplies the appCustomerId and creates an API user with the ApiUser role for your company. Ask your PestScan account manager or support for them. They are used only to log in to the PestScan API on your behalf; they are never shown to anyone.

## Example requests

- Which locations had new infestations recorded this month?
- List the orders completed in the last 7 days.
- Show the bait station records for location 1234.
- Which employees have appointments tomorrow?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PestScan server only.

## Tools (19)

### Read only (15)

- `pestscan_test_connection`: Test connection. Log in and check that the PestScan API answers. Good first call.
- `pestscan_list_customers`: List customers. List customers (companies and private persons) with their names and external ids. Use it to find a customer id.
- `pestscan_list_locations`: List locations. List customer locations (the sites that pests are checked at), with their customer id.
- `pestscan_get_location`: Get location. Get one location with its full details by PestScan id.
- `pestscan_list_orders`: List orders. List orders (visits) created in a date range, with status, visit type and planned dates.
- `pestscan_list_new_orders`: List new orders. List order sheets that are new for this integration, not yet taken over. Reading does not confirm them.
- `pestscan_list_completed_orders`: List completed orders. List order sheets that are completed and ready for the integration. Reading does not confirm them.
- `pestscan_list_appointments`: List appointments. List appointments with their employees, in a date range (end on or after fromDate, start on or before toDate).
- `pestscan_list_infestations`: List infestations. List infestations (pest findings) recorded at a location, filtered by survey, bait station, pest type or date.
- `pestscan_list_bait_stations`: List bait stations. List bait stations (monitoring points) with their location, optionally from a date.
- `pestscan_list_recommendations`: List recommendations. List recommendations (advice from the inspector) for locations, filtered by survey and status.
- `pestscan_list_consumption`: List material consumption. List materials used (consumption) per location or visit, in a date range.
- `pestscan_list_employees`: List employees. List employees (technicians and office users) with their names and external ids.
- `pestscan_list_articles`: List articles. List articles (products and materials) with their category. Category 0 = rodents, 1 = insects, 2 = electric traps.
- `pestscan_list_visit_types`: List visit types. List the visit types (kinds of visit) that the account uses.

### Your UsefulAPI plan (4)

- `pestscan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pestscan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PestScan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pestscan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PestScan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pestscan_cancel_subscription`: Cancel the paid plan. Cancel every paid PestScan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pestscan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PestScan in Claude or ChatGPT?

Review infestations found at a site. Check materials used against completed orders. Plan technician visits for a date range. Review bait station records and advice for a site. Find a customer and its locations. See [what you can do](https://usefulapi.io/pestscan/#uses) for the details.

### Is this an official PestScan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PestScan. The server calls the PestScan API with your own PestScan access, so it sees only the data that your account can see.

### How do I connect PestScan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PestScan by UsefulAPI** and the URL `https://pestscan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PestScan appCustomerId**, **PestScan API username** and **PestScan API password**. Then turn on **PestScan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pestscan https://pestscan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pestscan/#connect).

### How do I connect PestScan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PestScan by UsefulAPI** and the URL `https://pestscan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PestScan appCustomerId**, **PestScan API username** and **PestScan API password**. Then install **PestScan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PestScan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PestScan appCustomerId**, **PestScan API username** and **PestScan API password**. See [Before you connect](https://usefulapi.io/pestscan/#setup) for where to find them.

### Do I put my PestScan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PestScan appCustomerId**, **PestScan API username** and **PestScan API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PestScan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PestScan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PestScan.

### Can the AI change my PestScan data?

All 15 PestScan tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pestscan_usage_status` is free). They do not change the limits of the PestScan API, which still apply. Each subscription covers this PestScan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pestscan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pestscan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pestscan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PestScan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pestscan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PestScan MCP server page](https://usefulapi.io/pestscan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
