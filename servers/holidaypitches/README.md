# HolidayPitches MCP server

> Check pitch availability and bookings; create bookings and update their status in HolidayPitches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HolidayPitches).

- Server URL: https://holidaypitches.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/holidaypitches/

## Connect HolidayPitches to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HolidayPitches by UsefulAPI, URL https://holidaypitches.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HolidayPitches%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fholidaypitches.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http holidaypitches https://holidaypitches.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install holidaypitches@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HolidayPitches by UsefulAPI' https://holidaypitches.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add holidaypitches --url https://holidaypitches.usefulapi.io/mcp`, then `codex mcp login holidaypitches`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HolidayPitches by UsefulAPI, URL https://holidaypitches.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HolidayPitches by UsefulAPI, URL https://holidaypitches.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://holidaypitches.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HolidayPitches API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in HolidayPitches → **Admin → API Keys**. Give it the scopes you need: read_campsite, read_pitches, read_availability, read_bookings and write_bookings. Your key is used only to call the HolidayPitches API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which pitches are free for 14 to 18 August, and which take dogs?
- Show me today's arrivals and departures from the bookings list.
- Check in booking HP-101 and tell me its total cost.
- Create a booking for pitch A1 for two adults and one dog from 1 to 7 September.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HolidayPitches server only.

## Tools (11)

### Read only (5)

- `holidaypitches_get_campsite`: Get campsite details. Get the campsite's name, address, contact details, season dates, business types and vocabulary labels. HolidayPitches API: GET /api/ext/v1/campsite (scope read\_campsite).
- `holidaypitches_list_pitches`: List pitches. List the campsite's pitches and units with unit type, services, dog policy, length limit and price per night. Set active to true for bookable units only. HolidayPitches API: GET /api/ext/v1/pitches (scope read\_pitches).
- `holidaypitches_check_availability`: Check pitch availability. List every active pitch for an arrival and departure window, with an is\_available flag per pitch. HolidayPitches API: GET /api/ext/v1/availability (scope read\_availability).
- `holidaypitches_list_bookings`: List bookings. List bookings with guest, pitch, dates, party size, status and cost. Filter by status or arrival window. Use offset to page; count gives the total. HolidayPitches API: GET /api/ext/v1/bookings (scope read\_bookings).
- `holidaypitches_get_booking`: Get a booking. Get one booking by its reference (e.g. HP-101) or numeric id, with guest, pitch, dates, party size, status and total cost. HolidayPitches API: GET /api/ext/v1/bookings/{ref} (scope read\_bookings).

### Changes data (2)

- `holidaypitches_create_booking`: Create a booking. Create a confirmed booking for one pitch and date range. Reuses the guest account with the same email or creates one. Fails with a conflict when the pitch is taken. Adds a booking; it does not change existing ones. HolidayPitches API: POST /api/ext/v1/bookings/create (scope write\_bookings).
- `holidaypitches_update_booking_status`: Update a booking status. Move a booking to a new status. Allowed moves: pending → confirmed or cancelled; confirmed → checked\_in or cancelled; checked\_in → checked\_out. Read the booking first with holidaypitches\_get\_booking. HolidayPitches API: PATCH /api/ext/v1/bookings/{ref}/status (scope write\_bookings).

### Your UsefulAPI plan (4)

- `holidaypitches_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `holidaypitches_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HolidayPitches tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `holidaypitches_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HolidayPitches (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `holidaypitches_cancel_subscription`: Cancel the paid plan. Cancel every paid HolidayPitches subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run holidaypitches\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HolidayPitches in Claude or ChatGPT?

Find pitches open for a stay. Review today's arrivals and departures. Read the campsite profile and season dates. Create a booking for one pitch. Check a guest in or out. See [what you can do](https://usefulapi.io/holidaypitches/#uses) for the details.

### Is this an official HolidayPitches product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HolidayPitches. The server calls the HolidayPitches API with your own HolidayPitches access, so it sees only the data that your account can see.

### How do I connect HolidayPitches to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HolidayPitches by UsefulAPI** and the URL `https://holidaypitches.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HolidayPitches API key**. Then turn on **HolidayPitches by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http holidaypitches https://holidaypitches.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/holidaypitches/#connect).

### How do I connect HolidayPitches to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HolidayPitches by UsefulAPI** and the URL `https://holidaypitches.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HolidayPitches API key**. Then install **HolidayPitches by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HolidayPitches MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HolidayPitches API key**. See [Before you connect](https://usefulapi.io/holidaypitches/#setup) for where to find it.

### Do I put my HolidayPitches key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HolidayPitches API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HolidayPitches credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HolidayPitches API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HolidayPitches.

### Can the AI change my HolidayPitches data?

Yes, if you approve it. 2 of the 7 HolidayPitches tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`holidaypitches_usage_status` is free). They do not change the limits of the HolidayPitches API, which still apply. Each subscription covers this HolidayPitches server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `holidaypitches_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `holidaypitches_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `holidaypitches_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HolidayPitches tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `holidaypitches_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HolidayPitches MCP server page](https://usefulapi.io/holidaypitches/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
