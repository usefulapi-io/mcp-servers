# Cal.com MCP server

> Read bookings, slots and schedules; create and cancel bookings in Cal.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cal.com).

- Server URL: https://calcom.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/calcom/

## Connect Cal.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cal.com by UsefulAPI, URL https://calcom.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cal.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcalcom.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http calcom https://calcom.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install calcom@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cal.com by UsefulAPI' https://calcom.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add calcom --url https://calcom.usefulapi.io/mcp`, then `codex mcp login calcom`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cal.com by UsefulAPI, URL https://calcom.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cal.com by UsefulAPI, URL https://calcom.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://calcom.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cal.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Cal.com → **Settings → Security → API keys**. Test keys start with `cal_`, live keys with `cal_live_`. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What bookings do I have this week, and who is attending?
- Which time slots are free next Tuesday for my 30-minute discovery call?
- Book the 30-minute discovery call for jane@example.com on Thursday at 10:00 Prague time.
- Cancel the booking with uid abc123 and tell the attendee the meeting moved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Cal.com server only.

## Tools (18)

### Read only (12)

- `calcom_get_my_profile`: Get my profile. Return the Cal.com profile of the account that owns the API key: id, username, email, name, time zone. Good first call to check the connection.
- `calcom_list_event_types`: List event types. List the event types (bookable meeting templates) of the account: title, slug, length, locations, booking link.
- `calcom_get_event_type`: Get event type. Return one event type by its numeric id, with its booking fields and settings.
- `calcom_list_team_event_types`: List team event types. List the event types of one team by its numeric team id.
- `calcom_list_bookings`: List bookings. List bookings of the account with filters: status (upcoming, past, cancelled, unconfirmed, recurring), attendee email, event type, time window. Paginated with cursor.
- `calcom_get_booking`: Get booking. Return one booking by its uid: time, status, attendees, event type, location, meeting link.
- `calcom_get_available_slots`: Get available time slots. Return the free start times of one event type between two times. Use it before calcom\_create\_booking.
- `calcom_list_schedules`: List schedules. List the availability schedules (weekly hours and date overrides) of the account.
- `calcom_get_schedule`: Get schedule. Return one availability schedule by its numeric id.
- `calcom_get_busy_times`: Get busy times. Return the busy periods of the connected calendars between two dates, to see when the account is not free.
- `calcom_list_calendars`: List connected calendars. List the calendars the account connected (Google, Outlook, Apple, ICS feeds) and their status.
- `calcom_list_teams`: List teams. List the teams the account belongs to, with their numeric ids.

### Changes data (2)

- `calcom_create_booking`: Create booking. Book one slot of an event type for an attendee. Creates a real meeting and sends confirmation emails to the attendee. Check the slot with calcom\_get\_available\_slots first.
- `calcom_cancel_booking`: Cancel booking. Cancel one booking by its uid. The attendee is notified by email. The booking cannot be restored by this server.

### Your UsefulAPI plan (4)

- `calcom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `calcom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cal.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `calcom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cal.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `calcom_cancel_subscription`: Cancel the paid plan. Cancel every paid Cal.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run calcom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cal.com in Claude or ChatGPT?

Review upcoming bookings. Find open times for a call. Check event types and availability. Book a meeting for an attendee. Cancel a booking. See [what you can do](https://usefulapi.io/calcom/#uses) for the details.

### Is this an official Cal.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cal.com. The server calls the Cal.com API with your own Cal.com access, so it sees only the data that your account can see.

### How do I connect Cal.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cal.com by UsefulAPI** and the URL `https://calcom.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cal.com API key**. Then turn on **Cal.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http calcom https://calcom.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/calcom/#connect).

### How do I connect Cal.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cal.com by UsefulAPI** and the URL `https://calcom.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cal.com API key**. Then install **Cal.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cal.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cal.com API key**. See [Before you connect](https://usefulapi.io/calcom/#setup) for where to find it.

### Do I put my Cal.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cal.com API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cal.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cal.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cal.com.

### Can the AI change my Cal.com data?

Yes, if you approve it. 2 of the 14 Cal.com tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`calcom_usage_status` is free). They do not change the limits of the Cal.com API, which still apply. Each subscription covers this Cal.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `calcom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `calcom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `calcom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cal.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `calcom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cal.com MCP server page](https://usefulapi.io/calcom/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
