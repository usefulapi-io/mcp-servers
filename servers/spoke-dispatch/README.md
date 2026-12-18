# Spoke Dispatch MCP server

> Read Spoke Dispatch plans, stops, routes and drivers; create and optimize plans; send routes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spoke Dispatch).

- Server URL: https://spoke-dispatch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spoke-dispatch/

## Connect Spoke Dispatch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spoke Dispatch by UsefulAPI, URL https://spoke-dispatch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spoke%20Dispatch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspoke-dispatch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spoke-dispatch https://spoke-dispatch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spoke-dispatch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spoke Dispatch by UsefulAPI' https://spoke-dispatch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spoke-dispatch --url https://spoke-dispatch.usefulapi.io/mcp`, then `codex mcp login spoke-dispatch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spoke Dispatch by UsefulAPI, URL https://spoke-dispatch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spoke Dispatch by UsefulAPI, URL https://spoke-dispatch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spoke-dispatch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spoke Dispatch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in Spoke Dispatch under **Settings → Integrations → API**. The key acts for your whole team; keep it secret. Your key is used only to call the Spoke Dispatch API on your behalf; it is never shown to anyone.

## Example requests

- What delivery plans do I have for tomorrow?
- Which drivers do we have on the team and are they active?
- How many stops are on today's delivery routes for each driver?
- Create a new delivery plan for tomorrow named Friday Deliveries.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per team, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per team, 100,000 tool calls / month
- Max: $95/mo · $950/yr per team, 1,000,000 tool calls / month

Each paid plan covers this Spoke Dispatch server only.

## Tools (27)

### Read only (17)

- `spoke_list_plans`: List plans. List route plans (a plan = one day's delivery job: date, depot, drivers, routes), newest first, in pages of up to 20. Filter with e.g. {"title":"Monday run"} or {"startsGte":"2026-10-01"}.
- `spoke_get_plan`: Get plan. One plan: title, start date, depot, driver ids, route ids, whether it is distributed/writable, optimization state and route overrides.
- `spoke_list_plan_stops`: List plan stops. List the stops of a plan, in pages of up to 10. Stops include recipient names, phones, e-mails and addresses (personal data): page only as far as needed.
- `spoke_get_stop`: Get stop. One stop of a plan with address, recipient, timing, ETA, route and delivery outcome (attempted, succeeded, notes, photo/signature links). Contains personal data.
- `spoke_search_stops`: Search stops. Search all stops of the team (planned, unassigned, past) by keyword and/or Spoke's filter language, 2-19 per page. Example filter: address.countryCode = "DE" and deliveryInfo.attempted = false. Filterable: planId, routeId, type, activity, notes, address.address (the full address), address.addressLineOne, address.countryCode and other address.\* subfields (not address alone), createdAt, recipient.name/email/phone/externalId, deliveryInfo.state/attempted/succeeded, orderInfo.\*. Results include personal data. The search index lags real time by a short while.
- `spoke_list_unassigned_stops`: List unassigned stops. List stops that are not on any plan yet (the inbox of imported orders), in pages of up to 20 (default 20). Contains personal data.
- `spoke_get_unassigned_stop`: Get unassigned stop. One unassigned stop by id. Contains personal data.
- `spoke_list_drivers`: List drivers. List the team's drivers (name, e-mail/phone, active flag, depots, route overrides), up to 50 per page. Contains personal data.
- `spoke_get_driver`: Get driver. One driver by id. Contains personal data.
- `spoke_list_depots`: List depots. List depots (start/end addresses, working hours, vehicle type, max stops), up to 20 per page. Use the ids when creating plans.
- `spoke_get_depot`: Get depot. One depot by id.
- `spoke_list_routes`: List routes. List routes (one driver's run of a plan: stop count, driver, distributed/started/completed state), up to 20 per page.
- `spoke_get_route`: Get route. One route: title, driver, stop count and state (distributed, started, completed, recipients notified).
- `spoke_list_route_stops`: List route stops. List the stops of one route in driving order, in pages of up to 10. Contains personal data: page only as far as needed.
- `spoke_list_operations`: List operations. List long-running operations (plan optimizations): type, done flag, who started it, result (optimized and skipped stops), up to 20 per page.
- `spoke_get_operation`: Get operation. One operation, e.g. the optimization started by spoke\_optimize\_plan: poll until done is true.
- `spoke_list_custom_stop_properties`: List custom stop properties. The team's custom stop property definitions (ids and names). Their ids are the keys of customProperties on stops. Needs a subscription that includes custom properties (HTTP 403 otherwise).

### Changes data (6)

- `spoke_create_plan`: Create plan. WRITE: create a new route plan for a date (no stops yet, nothing is sent to drivers). Optionally assign drivers (up to 50, they must be active and share the plan's depot) and a depot (default: the team's main depot). Does not optimize or distribute.
- `spoke_update_plan`: Update plan. WRITE: change a plan's title, date, drivers and/or depot. Only the fields you pass change, but driver\_ids REPLACES the plan's whole driver list. Fails if the plan is not writable (already distributed). Nothing is sent to drivers.
- `spoke_create_stop`: Create stop. WRITE: add one stop to a writable (not yet distributed) plan. Needs an address (text fields or latitude+longitude). The recipient's phone/e-mail are stored on the stop and Spoke may contact the recipient later when the route runs; nothing is sent now. For many stops use spoke\_import\_stops.
- `spoke_import_stops`: Import stops. WRITE: add up to 100 stops to a writable (not yet distributed) plan in one request (better geocoding than one at a time; Spoke limits imports to 30 requests a minute). Returns the created stop ids and any failures. Recipient contact data is stored on the stops; nothing is sent now.
- `spoke_optimize_plan`: Optimize plan. WRITE: start the route optimization of a plan (orders and assigns its stops to its drivers). Rewrites the plan's routes if it was optimized before, and uses Spoke's optimization quota (30 per minute, 100 per 10 minutes). Does NOT send anything to drivers. Returns an operation: poll spoke\_get\_operation until done. Needs at least one driver and one stop.
- `spoke_distribute_plan`: Distribute plan to drivers. WRITE (SENDS TO REAL PEOPLE): distribute an optimized plan, which immediately sends each driver of the plan their route on their phone (push notification / message) and locks the plan for edits. Cannot be undone. Only for a plan with 1-10 drivers, and only after the user has explicitly said to send the routes: set confirm\_send\_to\_drivers to true.

### Your UsefulAPI plan (4)

- `spoke_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spoke_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spoke Dispatch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spoke_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spoke Dispatch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spoke_cancel_subscription`: Cancel the paid plan. Cancel every paid Spoke Dispatch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spoke\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spoke Dispatch in Claude or ChatGPT?

Review a day's plans and routes. Find stops that failed or were not attempted. See the stops that are not on a plan yet. List the drivers and depots. Create a plan and add its stops. Optimize a plan and send it to drivers. See [what you can do](https://usefulapi.io/spoke-dispatch/#uses) for the details.

### Is this an official Spoke Dispatch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spoke Dispatch. The server calls the Spoke Dispatch API with your own Spoke Dispatch access, so it sees only the data that your account can see.

### How do I connect Spoke Dispatch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spoke Dispatch by UsefulAPI** and the URL `https://spoke-dispatch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spoke Dispatch API key**. Then turn on **Spoke Dispatch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spoke-dispatch https://spoke-dispatch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spoke-dispatch/#connect).

### How do I connect Spoke Dispatch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spoke Dispatch by UsefulAPI** and the URL `https://spoke-dispatch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spoke Dispatch API key**. Then install **Spoke Dispatch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spoke Dispatch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spoke Dispatch API key**. See [Before you connect](https://usefulapi.io/spoke-dispatch/#setup) for where to find it.

### Do I put my Spoke Dispatch key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spoke Dispatch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spoke Dispatch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spoke Dispatch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spoke Dispatch.

### Can the AI change my Spoke Dispatch data?

Yes, if you approve it. 6 of the 23 Spoke Dispatch tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spoke_usage_status` is free). They do not change the limits of the Spoke Dispatch API, which still apply. Each subscription covers this Spoke Dispatch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spoke_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spoke_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spoke_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spoke Dispatch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spoke_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spoke Dispatch MCP server page](https://usefulapi.io/spoke-dispatch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
