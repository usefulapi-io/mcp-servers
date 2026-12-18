# Waitwhile MCP server

> Read Waitwhile visits, bookings, customers, services and analytics; add, update and cancel visits. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Waitwhile).

- Server URL: https://waitwhile.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/waitwhile/

## Connect Waitwhile to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Waitwhile by UsefulAPI, URL https://waitwhile.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Waitwhile%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwaitwhile.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http waitwhile https://waitwhile.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install waitwhile@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Waitwhile by UsefulAPI' https://waitwhile.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add waitwhile --url https://waitwhile.usefulapi.io/mcp`, then `codex mcp login waitwhile`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Waitwhile by UsefulAPI, URL https://waitwhile.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Waitwhile by UsefulAPI, URL https://waitwhile.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://waitwhile.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Waitwhile API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Waitwhile → **Settings → Developers → API & Webhooks** → Create API key (the API needs the Business plan or higher). Your key is used only to call the Waitwhile API on your behalf; it is never shown to anyone.

## Example requests

- Who is waiting in line at my shop right now?
- What bookings do I have tomorrow, and for which customers?
- How many visits did we have last week, bookings and walk-ins?
- What are the first free appointment slots for the haircut service?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Waitwhile server only.

## Tools (33)

### Read only (25)

- `waitwhile_list_locations`: List locations. List the account's locations (businesses/sites): id, name, short name, address, time zone, opening hours and waitlist/booking settings. Use the ids to filter visits, services and resources.
- `waitwhile_get_location`: Get location. One location by id or short name (the part of its public Waitwhile URL).
- `waitwhile_list_location_status`: List location status (live waitlist). Live status of every location: open/closed, number of people waiting and being served, current estimated wait time, and booking counters.
- `waitwhile_get_location_status`: Get location status (live waitlist). Live status of one location: open/closed, waiting and serving counts, estimated wait.
- `waitwhile_list_visits`: List visits (waitlist entries and bookings). List visits: waitlist entries (people in line) and bookings (appointments), with customer, state (PENDING, DRAFT, BOOKED, WAITING, SERVING, COMPLETE), tags (e.g. NO-SHOW, CANCELLED, ARRIVED), services, resources, party size, position and timestamps. Filter by location, state, tag, customer, service, resource, booking date (local time) or created/updated date. Cursor-paged. Contains customer contact details.
- `waitwhile_search_visits`: Search visits. Search visits by a prefix match on customer name, phone, e-mail or customer id, optionally filtered by location, state, tag and excluded tags. Page-numbered. Contains customer contact details.
- `waitwhile_get_visit`: Get visit. One visit (waitlist entry or booking) by id: customer, state, tags, services, resources, party size, position, estimated wait and all timestamps.
- `waitwhile_list_booking_slots`: List booking slots. Booking slots of a location for a date range with the free spots per resource and service, so you can see when an appointment can be booked. Dates are local to the location, YYYY-MM-DDThh:mm.
- `waitwhile_first_available_slots`: First available booking slots. The first available booking slots of a location (optionally for a party size, services and resources) from a date. Use it to propose appointment times.
- `waitwhile_list_customers`: List customers. List customers (name, phone, e-mail, tags, last visit per location, created/updated). Cursor-paged, 20 per page by default; filter by location, external id or created/updated date. Contains personal data.
- `waitwhile_search_customers`: Search customers. Search customers by a prefix match on name, phone, e-mail or customer id; optionally narrowed by location, visit state or tag. Page-numbered. Contains personal data.
- `waitwhile_get_customer`: Get customer. One customer by id: contact details, tags, per-location state and last visit. Contains personal data.
- `waitwhile_list_customer_notes`: List customer notes. The staff notes recorded on a customer (content, author, visit and location, timestamps).
- `waitwhile_list_services`: List services. List services (what customers book or queue for): name, duration, price, locations, resources and category structure.
- `waitwhile_get_service`: Get service. One service by id.
- `waitwhile_list_resources`: List resources (staff, rooms, tables). List resources — the people, rooms, tables or equipment that serve customers: name, locations, services, availability flag and category structure.
- `waitwhile_get_resource`: Get resource. One resource by id.
- `waitwhile_resources_availability`: Resource availability. Working hours/availability of a location's resources on a date (e.g. who is working today).
- `waitwhile_list_data_fields`: List data fields (intake form fields). List the custom data fields (intake/booking form questions) with type, options and where they apply. Use the ids to read answers on visits.
- `waitwhile_get_data_field`: Get data field. One data field by id.
- `waitwhile_list_users`: List users (staff). List the staff users of the account: name, e-mail, roles, locations. Password data and tokens are never returned.
- `waitwhile_list_messages`: List messages. List the SMS/e-mail messages Waitwhile sent to and received from customers: channel, recipient, body, delivery state (PENDING, BLOCKED, FAILED, DELIVERED, UNCONFIRMED, RECEIVED) and error. Filter by location, visit, customer, state or date. Contains personal data. This only reads; it cannot send.
- `waitwhile_get_message`: Get message. One message by id. Contains personal data.
- `waitwhile_visit_analytics`: Visit analytics. Aggregated visit statistics for a period: visits, waitlisted, bookings, served, no-shows, cancellations, wait and serve duration quantiles, and breakdowns by location, resource, service, party size, user, day of week and hour of day. GET /analytics/visits (JSON).
- `waitwhile_list_audit_entries`: List audit entries. The account's audit log: who changed what and when (visits, customers, locations, services, resources, users, messages). Filter by type, event, entity, location or date.

### Changes data (4)

- `waitwhile_create_visit`: Add a customer to the waitlist or create a booking. WRITE: create ONE visit at a location. Without a date it adds the customer to the waitlist; with a local date-time (YYYY-MM-DDThh:mm) it creates a booking. Needs a location and at least a name, phone or e-mail. Not idempotent: calling it twice creates two visits. Visit notes are not supported here (the field is deprecated): use waitwhile\_add\_customer\_note. By default the request asks Waitwhile to suppress the customer message; this may only stop the immediate confirmation, and scheduled reminders/follow-ups can still go out per the location's settings. With send\_notifications=true Waitwhile may text/e-mail this ONE customer.
- `waitwhile_update_visit`: Update a visit (state, tags, time, party). WRITE: change ONE visit — its state (e.g. WAITING to SERVING to COMPLETE, or BOOKED), add/remove tags (e.g. ARRIVED, CONFIRMED, NO-SHOW), booking date/duration or party size. Only the fields you pass change. By default the request asks Waitwhile to suppress the customer message; this may only stop the immediate status message, and scheduled reminders/follow-ups can still go out per the location's settings. With send\_notifications=true Waitwhile may text/e-mail this ONE customer. Use waitwhile\_cancel\_visit to cancel.
- `waitwhile_cancel_visit`: Cancel a visit. WRITE: cancel ONE visit (a waitlist entry or booking). Waitwhile sets its state to COMPLETE and adds the CANCELLED tag; the visit is kept, not deleted. By default the request asks Waitwhile to suppress the customer message; this may only stop the immediate cancellation notice, and scheduled reminders/follow-ups can still go out per the location's settings. With send\_notifications=true Waitwhile may text/e-mail this ONE customer.
- `waitwhile_add_customer_note`: Add a customer note. WRITE: add one staff note to a customer's record (optionally tied to a visit and location). Adds only; nothing is edited or sent to the customer.

### Your UsefulAPI plan (4)

- `waitwhile_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `waitwhile_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Waitwhile tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `waitwhile_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Waitwhile (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `waitwhile_cancel_subscription`: Cancel the paid plan. Cancel every paid Waitwhile subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run waitwhile\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Waitwhile in Claude or ChatGPT?

See who is waiting and the current wait time. Review today's bookings and find a visit. Find the first open appointment slots. Report visits, bookings and no-shows for a period. Add, update or cancel a visit, or add a customer note. See [what you can do](https://usefulapi.io/waitwhile/#uses) for the details.

### Is this an official Waitwhile product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Waitwhile. The server calls the Waitwhile API with your own Waitwhile access, so it sees only the data that your account can see.

### How do I connect Waitwhile to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Waitwhile by UsefulAPI** and the URL `https://waitwhile.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Waitwhile API key**. Then turn on **Waitwhile by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http waitwhile https://waitwhile.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/waitwhile/#connect).

### How do I connect Waitwhile to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Waitwhile by UsefulAPI** and the URL `https://waitwhile.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Waitwhile API key**. Then install **Waitwhile by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Waitwhile MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Waitwhile API key**. See [Before you connect](https://usefulapi.io/waitwhile/#setup) for where to find it.

### Do I put my Waitwhile key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Waitwhile API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Waitwhile credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Waitwhile API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Waitwhile.

### Can the AI change my Waitwhile data?

Yes, if you approve it. 4 of the 29 Waitwhile tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`waitwhile_usage_status` is free). They do not change the limits of the Waitwhile API, which still apply. Each subscription covers this Waitwhile server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `waitwhile_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `waitwhile_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `waitwhile_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Waitwhile tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `waitwhile_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Waitwhile MCP server page](https://usefulapi.io/waitwhile/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
