# Mindbody MCP server

> Read Mindbody classes, schedules, clients, staff and sales; book clients and appointments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mindbody).

- Server URL: https://mindbody.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mindbody/

## Connect Mindbody to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mindbody by UsefulAPI, URL https://mindbody.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mindbody%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmindbody.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mindbody https://mindbody.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mindbody@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mindbody by UsefulAPI' https://mindbody.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mindbody --url https://mindbody.usefulapi.io/mcp`, then `codex mcp login mindbody`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mindbody by UsefulAPI, URL https://mindbody.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mindbody by UsefulAPI, URL https://mindbody.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mindbody.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mindbody API key** and **Site ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your credentials are used only to call the Mindbody API on your behalf and to derive a private account id; they are never shown to anyone. Note: Mindbody meters and bills API calls to your developer account.

## Example requests

- Which classes are on the schedule tomorrow and how full is each one?
- Who is booked into this Friday's evening yoga class?
- Show me all the sales we rang up last week with the totals.
- Which memberships does Jane Smith currently hold and how many visits are left?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mindbody server only.

## Tools (24)

### Read only (15)

- `mindbody_list_sites`: List sites. List the Mindbody sites (businesses) your developer account can access, or details for specific site ids. A cheap way to confirm the API key works.
- `mindbody_list_locations`: List locations. List the business's locations (studios / branches) with address, phone and amenities. Location ids are needed to book appointments.
- `mindbody_list_session_types`: List session types. List the session types (the bookable kinds of class or appointment, e.g. '60-min massage') used at the site. Session type ids drive appointment availability and booking.
- `mindbody_list_classes`: List scheduled classes. List scheduled class occurrences in a date range — time, class description, teacher, location, capacity, booked/waitlist counts and cancellation status.
- `mindbody_list_class_schedules`: List class schedules. List recurring class schedules (the templates that generate class occurrences) — days, times, teacher, location and date span.
- `mindbody_get_class_visits`: Get a class's visits (roster). Get one class with its visits — the roster of clients booked into it, with sign-in / late-cancel status.
- `mindbody_list_bookable_items`: Find bookable appointment slots. Find appointment availability — which staff can deliver the given session types, where, and in which time windows. Use before mindbody\_add\_appointment.
- `mindbody_list_staff_appointments`: List appointments. List booked appointments in a date range, by staff member, client or appointment id — the appointment book.
- `mindbody_list_clients`: Search clients. Search or fetch client records by name/email text or by client ids (max 20 ids) — contact details, status, alerts, home location. Requires a staff user token.
- `mindbody_list_client_visits`: List a client's visits. List a client's past and scheduled visits (class and appointment attendance) in a date range, optionally only unpaid ones.
- `mindbody_list_client_memberships`: List a client's active memberships. List a client's active memberships (auto-renewing pricing options) with remaining counts and expiry.
- `mindbody_get_client_account_balances`: Get client account balances. Get the account balance for one or more clients (what they owe or hold in credit), optionally as of a date.
- `mindbody_list_staff`: List staff. List staff members (instructors, practitioners). Filter by role, or find who is available for a session type at a location and time (session\_type\_id + location\_id + start\_date\_time together). Without a staff token only public fields return.
- `mindbody_list_services`: List pricing options. List the pricing options (services — class packs, drop-ins, intro offers) for sale at the site, with price, online price, count and expiry. Read only.
- `mindbody_list_sales`: List sales. List completed sales at the site in a date/time range — purchased items, payments and client. Read only.

### Changes data (5)

- `mindbody_add_client_to_class`: Book a client into a class. Book a client into a class (or onto its waiting list). Does not take payment: by default no pricing option is required; set require\_payment to insist the client has a usable one on account. Undo from the Mindbody front desk. Pass test: true to validate only.
- `mindbody_add_appointment`: Book an appointment. Book an appointment for a client with a staff member at a location. Find a slot first with mindbody\_list\_bookable\_items. No card is charged; apply\_payment (Mindbody's default is true) only applies a pricing option already on the client's account. Pass test: true to validate only. Requires a staff user token.
- `mindbody_update_appointment`: Update an appointment. Reschedule or edit an appointment (start/end time, staff, session type, notes — the only fields Mindbody lets you change) and/or move it through its status: confirm, unconfirm, arrive, unarrive, complete. Cancel and late-cancel are deliberately not offered (a late cancel can charge the client). Pass test: true to validate only. Requires a staff user token.
- `mindbody_add_client`: Add a client. Create a new client record (first and last name required; the site may require more — Mindbody reports which). No card or billing data is accepted. Pass test: true to validate only.
- `mindbody_update_client`: Update a client. Update fields on an existing client record — only the fields you pass change. No card or billing data is accepted. cross\_regional\_update (Mindbody default: true) also updates the client's profiles at the region's other sites. Pass test: true to validate only.

### Your UsefulAPI plan (4)

- `mindbody_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mindbody_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mindbody tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mindbody_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mindbody (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mindbody_cancel_subscription`: Cancel the paid plan. Cancel every paid Mindbody subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mindbody\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mindbody in Claude or ChatGPT?

See a class roster and how full classes are. Check a client's visits, memberships and balance. Review sales and pricing options. Review or update booked appointments. Book a client into a class or an appointment. Add or update a client record. See [what you can do](https://usefulapi.io/mindbody/#uses) for the details.

### Is this an official Mindbody product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mindbody. The server calls the Mindbody API with your own Mindbody access, so it sees only the data that your account can see.

### How do I connect Mindbody to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mindbody by UsefulAPI** and the URL `https://mindbody.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mindbody API key** and **Site ID**. Then turn on **Mindbody by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mindbody https://mindbody.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mindbody/#connect).

### How do I connect Mindbody to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mindbody by UsefulAPI** and the URL `https://mindbody.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mindbody API key** and **Site ID**. Then install **Mindbody by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mindbody MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mindbody API key** and **Site ID**. See [Before you connect](https://usefulapi.io/mindbody/#setup) for where to find them.

### Do I put my Mindbody key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mindbody API key** and **Site ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mindbody credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mindbody API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mindbody.

### Can the AI change my Mindbody data?

Yes, if you approve it. 5 of the 20 Mindbody tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mindbody_usage_status` is free). They do not change the limits of the Mindbody API, which still apply. Each subscription covers this Mindbody server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mindbody_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mindbody_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mindbody_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mindbody tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mindbody_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mindbody MCP server page](https://usefulapi.io/mindbody/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
