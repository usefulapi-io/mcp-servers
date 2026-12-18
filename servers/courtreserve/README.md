# CourtReserve MCP server

> Read club members, court availability, reservations, events, attendance and revenue reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CourtReserve).

- Server URL: https://courtreserve.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/courtreserve/

## Connect CourtReserve to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CourtReserve by UsefulAPI, URL https://courtreserve.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CourtReserve%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcourtreserve.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http courtreserve https://courtreserve.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install courtreserve@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CourtReserve by UsefulAPI' https://courtreserve.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add courtreserve --url https://courtreserve.usefulapi.io/mcp`, then `codex mcp login courtreserve`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CourtReserve by UsefulAPI, URL https://courtreserve.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CourtReserve by UsefulAPI, URL https://courtreserve.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://courtreserve.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Username** and **API Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In CourtReserve open **Settings → Additional Features → Integrations → API Access**, click **Create API Key** (choose Restricted Access and Read permission for only the roles you want to share), then **View** to see the Username and Password. API access needs the Advance, Momentum or Enterprise plan, and one key belongs to one location. Your credentials are used only to call the CourtReserve API on your behalf; they are never shown to anyone.

## Example requests

- Which courts are free tomorrow evening between 6 and 9 pm?
- Which memberships end in the next 30 days, and who has not booked a court in a month?
- How many people are registered for Saturday's pickleball clinic, and who is on the waitlist?
- What was yesterday's revenue by category and payment type?
- Show which members checked in yesterday and the courts they booked.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected account, 1,000,000 tool calls / month

Each paid plan covers this CourtReserve server only.

## Tools (27)

### Read only (23)

- `courtreserve_list_members`: List members. List the club's members (name, email, phone, membership type and status, start/end/next payment dates, family id). Filter by member id, family, exact email, phone or the created (at most 30 days) / created-or-updated (at most 31 days) time. Paged: pass next\_page back as page. PIN codes and SSO links are not returned. Needs the Member role (Read).
- `courtreserve_get_member_reservations`: Get a member's reservations. A member's upcoming (or dated) court bookings and event registrations: type, start/end, courts, event name and players. For a family member the reply covers the whole family. Give the member id or your own external id. Needs the Member role (Read).
- `courtreserve_list_families`: List families. List family accounts (family id, name, number, members and membership). Needs the Family role (Read).
- `courtreserve_list_membership_types`: List membership types. The club's membership types (id, name, price, billing and status). Use the ids to filter the membership report. Needs the MembershipType role (Read).
- `courtreserve_membership_report`: Membership report. The Membership report: one row per member or family membership with status, billing cadence, start/end, next payment and cancellation history. Filter by type, assignment (family or individual) and the start, end, next-payment or cancellation dates. Paged. Needs the Membership Report role (Read).
- `courtreserve_list_courts`: List courts. The club's courts: id, label, court type and order. Use the ids in court utilization and court blocks. Needs the Reservation role (Read).
- `courtreserve_list_reservation_types`: List reservation types. The club's reservation types (court booking, lesson, court block and so on) with ids. Needs the Reservation role (Read).
- `courtreserve_get_court_availability`: Get court availability. Court availability: each court's operating hours and the time slots already booked, for one date or a date range of at most 31 days (time zone of the club in the reply). Needs the Reservation role (Read).
- `courtreserve_list_reservations`: List active reservations. Active court reservations for a reservation period (the dates played) or a created/updated period, at most 31 days each: type, courts, start/end, players with contact details and what they owe/paid. Give at least one period. PIN codes are not returned. Needs the ReservationReport role (Read).
- `courtreserve_list_cancelled_reservations`: List cancelled reservations. Cancelled court reservations by the date they were cancelled or by the reservation period, at most 31 days each. Give at least one period. Needs the ReservationReport role (Read).
- `courtreserve_whos_here`: Who is here. Who is booked in a time window (for example today): member reservations and event registrations with the member, court and time, optionally including or only cancelled ones. The window can be at most 31 days. Needs the ReservationReport role (Read).
- `courtreserve_court_utilization`: Court utilization. Court utilization report (booked vs available time per time slot) for a period of at most 7 days, optionally for chosen courts, court types, event types, event tags or reservation types. Needs the ReservationReport role (Read).
- `courtreserve_list_event_categories`: List event categories. Event categories (clinics, round robins, tournaments, open play...) with ids. Needs the EventCalendar role (Read).
- `courtreserve_list_events`: List events. Events on the club calendar between two dates: name, category, start/end, courts, instructors, capacity, registered and waitlist counts, price and rating limits. SSO links are not returned. Needs the EventCalendar role (Read).
- `courtreserve_list_event_registrations`: List event registrations. Active registrations for events, clinics and lessons with the member, event and what was paid. Give an event period or a registration period, at most 31 days each. Needs the EventRegistrationReport role (Read).
- `courtreserve_list_event_waitlist`: List event waitlist. People on event waitlists. Give an event period or a registration period, at most 31 days each. Needs the EventRegistrationReport role (Read).
- `courtreserve_list_cancelled_event_registrations`: List cancelled event registrations. Cancelled event registrations by cancellation date or by event date, at most 31 days each. Give at least one period. Needs the EventRegistrationReport role (Read).
- `courtreserve_list_checkins`: List check-ins. Check-in report: who checked in to court bookings and events, by check-in period or reservation period (at most 31 days each). Give at least one period. Role: the key's access to attendance data.
- `courtreserve_list_transactions`: List transactions. Transactions (fees, membership fees, payments, refunds...) by transaction date or reservation date: id, type, date, subtotal, tax, total, unpaid amount, payment type, category and the member's name, email and phone. Filter by type, paid/unpaid and payment type. Give at least one period. Needs the Transactions role (Read).
- `courtreserve_sales_summary`: Sales summary. Detailed sales summary for a payment period of at most 31 days: paid fees plus refunds by category and payment type. Needs the Transactions role (Read).
- `courtreserve_list_promo_codes`: List promo codes. The club's promo codes: code, name, type, value, dates, limits and what they apply to. Needs the PromoCodes role (Read).
- `courtreserve_list_leagues`: List leagues. The club's leagues, with their sessions (id and name) when include\_sessions is true (default). Paged. Needs the League role (Read).
- `courtreserve_list_league_sessions`: List league sessions. League sessions, for one league or one session, optionally with their game days and registered players. Paged. Needs the League role (Read).

### Your UsefulAPI plan (4)

- `courtreserve_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `courtreserve_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CourtReserve tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `courtreserve_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CourtReserve (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `courtreserve_cancel_subscription`: Cancel the paid plan. Cancel every paid CourtReserve subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run courtreserve\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CourtReserve in Claude or ChatGPT?

Review court schedules and availability. Review event registrations and waitlists. Summarize club revenue and membership. See [what you can do](https://usefulapi.io/courtreserve/#uses) for the details.

### Is this an official CourtReserve product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CourtReserve. The server calls the CourtReserve API with your own CourtReserve access, so it sees only the data that your account can see.

### How do I connect CourtReserve to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CourtReserve by UsefulAPI** and the URL `https://courtreserve.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Username** and **API Password**. Then turn on **CourtReserve by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http courtreserve https://courtreserve.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/courtreserve/#connect).

### How do I connect CourtReserve to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CourtReserve by UsefulAPI** and the URL `https://courtreserve.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Username** and **API Password**. Then install **CourtReserve by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CourtReserve MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Username** and **API Password**. See [Before you connect](https://usefulapi.io/courtreserve/#setup) for where to find them.

### Do I put my CourtReserve key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Username** and **API Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CourtReserve credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CourtReserve API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CourtReserve.

### Can the AI change my CourtReserve data?

All 23 CourtReserve tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`courtreserve_usage_status` is free). They do not change the limits of the CourtReserve API, which still apply. Each subscription covers this CourtReserve server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `courtreserve_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `courtreserve_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `courtreserve_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CourtReserve tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `courtreserve_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CourtReserve MCP server page](https://usefulapi.io/courtreserve/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
