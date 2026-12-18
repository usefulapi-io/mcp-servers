# DispatchTrack MCP server

> Read routes, dispatches and vehicles; create routes and dispatch guides in DispatchTrack. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DispatchTrack).

- Server URL: https://dispatchtrack.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dispatchtrack/

## Connect DispatchTrack to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DispatchTrack by UsefulAPI, URL https://dispatchtrack.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DispatchTrack%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdispatchtrack.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dispatchtrack https://dispatchtrack.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dispatchtrack@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DispatchTrack by UsefulAPI' https://dispatchtrack.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dispatchtrack --url https://dispatchtrack.usefulapi.io/mcp`, then `codex mcp login dispatchtrack`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DispatchTrack by UsefulAPI, URL https://dispatchtrack.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DispatchTrack by UsefulAPI, URL https://dispatchtrack.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dispatchtrack.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DispatchTrack subdomain** and **DispatchTrack API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before **.dispatchtrack.com** in your DispatchTrack web address. Create the API key in DispatchTrack → **Settings → Advanced Settings**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which routes are planned for tomorrow, and which vehicles are on them?
- Show the dispatches that were not delivered in the last 7 days.
- List the vehicles in our fleet.
- Create a route for vehicle ABC-123 on 05-12-2026 with dispatches 1001 and 1002.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DispatchTrack server only.

## Tools (19)

### Read only (13)

- `dispatchtrack_list_contacts`: List contacts. List the contacts (customers or recipients) of the account, 10 per page by default, max 20.
- `dispatchtrack_get_contact`: Get a contact. Show one contact with its guides (dispatch guides addressed to it), paginated.
- `dispatchtrack_list_routes`: List routes for a date. List the routes (one vehicle's planned deliveries) of one day, optionally for one vehicle. Set minified to true for a shorter result without tags and guide items.
- `dispatchtrack_get_route`: Get a route. Show one route by its id, with its dispatches.
- `dispatchtrack_filter_dispatches`: Filter dispatches. Find dispatches by contact, date range, days back from today, or status id (2 = delivered, 3 = not delivered, 4 = partly delivered). DispatchTrack API: GET /api/external/v1/dispatches with the filter parameters i, s, e, rd and st.
- `dispatchtrack_get_dispatch`: Get a dispatch. Show one dispatch guide by its identifier, optionally with histories and evaluations.
- `dispatchtrack_list_reviews`: List reviews. List delivery reviews (customer feedback on dispatches), filtered by guide code or date.
- `dispatchtrack_list_vehicles`: List vehicles. List the vehicles (trucks) of the account.
- `dispatchtrack_get_vehicle`: Get a vehicle. Show one vehicle (truck) by its id.
- `dispatchtrack_list_group_categories`: List group categories. List the group categories of the account (groups that dispatches can belong to).
- `dispatchtrack_list_sub_statuses`: List sub-statuses. List the sub-statuses of the account (reasons that a dispatch was delivered or not).
- `dispatchtrack_list_data_exports`: List data exports. List the most recent data exports of the account.
- `dispatchtrack_get_data_export`: Get a data export. Show the status and details of one data export.

### Changes data (2)

- `dispatchtrack_create_route`: Create a route. Create a route for one vehicle on one day. Each dispatch needs its integer identifier (guide or invoice number) and can carry contact and address fields inline. Creates data in the account.
- `dispatchtrack_create_dispatch_guide`: Create a dispatch guide. Create a dispatch guide (one delivery with its contact, address and items) that a route can use later. Creates data in the account.

### Your UsefulAPI plan (4)

- `dispatchtrack_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dispatchtrack_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DispatchTrack tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dispatchtrack_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DispatchTrack (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dispatchtrack_cancel_subscription`: Cancel the paid plan. Cancel every paid DispatchTrack subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dispatchtrack\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DispatchTrack in Claude or ChatGPT?

Plan the routes for one day. Find dispatches that were not delivered. Review customer feedback on deliveries. Look up a contact and its dispatch guides. Check the data exports of the account. Create dispatch guides and a route for a vehicle. See [what you can do](https://usefulapi.io/dispatchtrack/#uses) for the details.

### Is this an official DispatchTrack product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DispatchTrack. The server calls the DispatchTrack API with your own DispatchTrack access, so it sees only the data that your account can see.

### How do I connect DispatchTrack to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DispatchTrack by UsefulAPI** and the URL `https://dispatchtrack.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DispatchTrack subdomain** and **DispatchTrack API key**. Then turn on **DispatchTrack by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dispatchtrack https://dispatchtrack.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dispatchtrack/#connect).

### How do I connect DispatchTrack to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DispatchTrack by UsefulAPI** and the URL `https://dispatchtrack.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DispatchTrack subdomain** and **DispatchTrack API key**. Then install **DispatchTrack by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DispatchTrack MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DispatchTrack subdomain** and **DispatchTrack API key**. See [Before you connect](https://usefulapi.io/dispatchtrack/#setup) for where to find them.

### Do I put my DispatchTrack key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DispatchTrack subdomain** and **DispatchTrack API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DispatchTrack credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DispatchTrack API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DispatchTrack.

### Can the AI change my DispatchTrack data?

Yes, if you approve it. 2 of the 15 DispatchTrack tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dispatchtrack_usage_status` is free). They do not change the limits of the DispatchTrack API, which still apply. Each subscription covers this DispatchTrack server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dispatchtrack_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dispatchtrack_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dispatchtrack_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DispatchTrack tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dispatchtrack_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DispatchTrack MCP server page](https://usefulapi.io/dispatchtrack/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
