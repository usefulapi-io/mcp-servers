# Communico MCP server

> Read library events, rooms, reservations, locations and appointments in Communico. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Communico).

- Server URL: https://communico.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/communico/

## Connect Communico to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Communico by UsefulAPI, URL https://communico.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Communico%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcommunico.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http communico https://communico.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install communico@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Communico by UsefulAPI' https://communico.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add communico --url https://communico.usefulapi.io/mcp`, then `codex mcp login communico`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Communico by UsefulAPI, URL https://communico.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Communico by UsefulAPI, URL https://communico.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://communico.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client key** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your library gets these from Communico support (support@communico.co). Your credentials are used only to call the Communico Client API on your behalf; your account is identified by a private id derived from your client key.

## Example requests

- Which library events are published for next week, and in which rooms?
- Who is registered for the reading club event with id 8890?
- Which study rooms are booked at the central branch on Friday?
- List the booked appointments for the job-help category this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Communico server only.

## Tools (19)

### Read only (15)

- `communico_list_events`: List events. List library events between two dates (Attend). Filter by status, location, room, type, age group, tags or a search term. Returns { total, start, limit, entries }.
- `communico_get_event`: Get event. Get one event by its eventId (Attend).
- `communico_get_event_series`: Get event series. List the events of one recurring series by its recurringId (Attend).
- `communico_list_event_registrants`: List event registrants. List the registrants of one event (names, emails, phone numbers and library card fields of the people who signed up). Personal data: use only for the library's own event administration.
- `communico_find_patron_registrations`: Find patron registrations. List the event registrations of one library patron, found by barcode (Attend). Personal data: use only for the library's own patron service.
- `communico_list_event_ages`: List event age groups. List the age group names used on events (Attend).
- `communico_list_event_types`: List event types. List the event type names used on events (Attend).
- `communico_list_locations`: List locations. List the library locations (branches) of this client. Returns { total, start, limit, entries }.
- `communico_get_location`: Get location. Get one library location by its id.
- `communico_list_rooms`: List rooms. List the bookable rooms, optionally for one location (Reserve).
- `communico_list_reservations`: List room reservations. List room reservations between two dates, with optional location, room and status filters (Reserve).
- `communico_get_reservation`: Get room reservation. Get one room reservation by its reservationId (Reserve).
- `communico_list_appointment_categories`: List appointment categories. List the appointment categories, groups and assets of the authenticated library system (Schedule).
- `communico_list_appointments`: List booked appointments. List booked appointments, with optional category, group, asset, date range and status filters (Schedule).
- `communico_get_appointment`: Get booked appointment. Get one booked appointment by its appointmentId (Schedule).

### Your UsefulAPI plan (4)

- `communico_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `communico_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Communico tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `communico_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Communico (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `communico_cancel_subscription`: Cancel the paid plan. Cancel every paid Communico subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run communico\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Communico in Claude or ChatGPT?

List library events for a date range. Review the registrants of an event. Check study room reservations. Review booked appointments in a category. Look up the library locations. See [what you can do](https://usefulapi.io/communico/#uses) for the details.

### Is this an official Communico product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Communico. The server calls the Communico API with your own Communico access, so it sees only the data that your account can see.

### How do I connect Communico to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Communico by UsefulAPI** and the URL `https://communico.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client key** and **Client secret**. Then turn on **Communico by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http communico https://communico.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/communico/#connect).

### How do I connect Communico to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Communico by UsefulAPI** and the URL `https://communico.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client key** and **Client secret**. Then install **Communico by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Communico MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client key** and **Client secret**. See [Before you connect](https://usefulapi.io/communico/#setup) for where to find them.

### Do I put my Communico key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client key** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Communico credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Communico API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Communico.

### Can the AI change my Communico data?

All 15 Communico tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`communico_usage_status` is free). They do not change the limits of the Communico API, which still apply. Each subscription covers this Communico server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `communico_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `communico_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `communico_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Communico tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `communico_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Communico MCP server page](https://usefulapi.io/communico/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
