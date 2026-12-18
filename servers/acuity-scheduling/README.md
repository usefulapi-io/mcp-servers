# Acuity Scheduling MCP server

> Read appointments, types, calendars and availability; create, cancel or reschedule bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Acuity Scheduling).

- Server URL: https://acuity-scheduling.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/acuity-scheduling/

## Connect Acuity Scheduling to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Acuity Scheduling by UsefulAPI, URL https://acuity-scheduling.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Acuity%20Scheduling%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Facuity-scheduling.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http acuity-scheduling https://acuity-scheduling.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install acuity-scheduling@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Acuity Scheduling by UsefulAPI' https://acuity-scheduling.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add acuity-scheduling --url https://acuity-scheduling.usefulapi.io/mcp`, then `codex mcp login acuity-scheduling`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Acuity Scheduling by UsefulAPI, URL https://acuity-scheduling.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Acuity Scheduling by UsefulAPI, URL https://acuity-scheduling.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://acuity-scheduling.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Acuity User ID / Enterprise Instance ID** and **API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Acuity → **Integrations → API** (your User ID and API Key are shown there). Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- What appointments do I have tomorrow? Group them by calendar.
- Find the next three free 60-minute slots for a consultation next week.
- Reschedule Jane Smith's Thursday appointment to Friday at the same time.
- Show the details of today's 3 pm appointment and who booked it.
- How many appointments did each appointment type get last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Acuity Scheduling server only.

## Tools (28)

### Read only (16)

- `acuity_list_appointments`: List appointments. List appointments scheduled on the account. For bulk contact/parent lists, use view: contacts to return only id, firstName, lastName, email, phone and datetime, without forms/formsText. Contacts view or an explicit offset returns {appointments, pagination}; follow pagination.nextOffset with identical filters until null. Pages fit below the tool output cap and can contain fewer than max rows. Offsets are connector-managed by fetching a prefix (Acuity has no documented native offset); at 10,000 appointments per filter/date window, narrow minDate/maxDate and restart at 0. Appointments may change between calls; deduplicate by id. Default full view without offset preserves the original array response but returns up to 10 appointments (25 with excludeForms); pass offset to page with pagination.
- `acuity_bookings_report`: Bookings report. Bookings, cancellations and no-shows per appointment type, calendar or month, computed here in ONE call for \[from, to\]: booked appointments, booked hours (a class session counts its time once), canceled, no-shows (canceled as no-show), cancel and no-show rates, revenue (price of booked appointments), collected (amountPaid), unpaid past appointments and unique clients. Also bookings per weekday, the 10 busiest weekday-hour slots, repeat clients and the 25 past appointments with the most money owed. Times are each appointment's local time; money is in the account currency. Types and calendars with the most bookings first; months in date order. Reads at most 10,000 scheduled and 10,000 canceled appointments; complete is false when there were more (use a shorter period). Acuity: GET /appointments (and canceled=true). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `acuity_get_appointment`: Get appointment. Get a single appointment by its id.
- `acuity_list_appointment_types`: List appointment types. List the account's appointment types (services and classes), including price, duration and calendarIDs (the calendars each type can be booked on). Returns {appointmentTypes, total, returned, next\_offset}; pass next\_offset as offset until it is null. The default summary leaves out description, image and color; use detail "full" for them.
- `acuity_list_calendars`: List calendars. List the account's calendars (staff/resources appointments can be booked on).
- `acuity_availability_dates`: Get available dates. List dates in a month that have availability for an appointment type.
- `acuity_availability_times`: Get available times. List available time slots on a given date for an appointment type.
- `acuity_availability_classes`: Get available classes. List existing group class time slots in a month. To offer a new session use acuity\_offer\_class (Enterprise credentials required); booking an attendee does not offer a new class.
- `acuity_list_clients`: List clients. List clients on the account, optionally filtered by a search string (name/email/phone). Returns {clients, total, returned, next\_offset}; pass next\_offset as offset until it is null.
- `acuity_list_forms`: List intake forms. List the account's custom intake forms and their fields. Returns {forms, total, returned, next\_offset}; pass next\_offset as offset until it is null.
- `acuity_list_products`: List products. List the account's products / packages / gift certificates for sale.
- `acuity_list_orders`: List orders. List store orders (product / package / gift-certificate purchases).
- `acuity_list_blocks`: List blocked-off times. List blocked-off (unavailable) time ranges on the account's calendars.
- `acuity_list_labels`: List labels. List the appointment labels (colored tags) defined on the account.
- `acuity_get_me`: Get account info. Get the authenticated Acuity account's profile (name, email, timezone, plan, currency).
- `acuity_inspect_class`: Check class or camp capabilities. Read this connected account's appointment type, calendar and one month of all class offerings (including private/full sessions). Identifies ordinary classes versus series and whether this connection is configured for Enterprise class creation. Use before adding a camp date. Series edits remain unsupported: Acuity's refreshed class workflow prohibits adding sessions once a series has attendees. This inspects actual account data and makes no writes, bookings or plan changes.

### Changes data (8)

- `acuity_block_off_time`: Block off calendar time. WRITE: block a date and time range so clients cannot book it on the selected calendar. Get the calendar ID and timezone from acuity\_list\_calendars. Preview with confirm=false and ask the user before sending the same range with confirm=true.
- `acuity_update_appointment`: Edit appointment details. WRITE: edit contact details, internal notes or the label on one existing appointment. Get the label id from acuity\_list\_labels. Preview with confirm=false and ask the user before applying the same changes with confirm=true.
- `acuity_offer_class`: Offer a new group class session. Offer one NEW session of an existing group class appointment type. Requires Acuity Enterprise API access: reconnect with the Scheduling Instance ID, Enterprise API key and optional Enterprise ID field filled. First call previews; set confirm=true only after the user approves the calendar, date and time. Creates an offering, not an attendee booking. Existing offerings are rejected, and series are excluded to avoid changing enrolled clients' schedules. Dates/times use the calendar's timezone. Acuity Enterprise: POST /information/availability/classes, with no update id.
- `acuity_create_appointment`: Create appointment. CREATES a new appointment (books a client into an existing time slot). To offer an additional group class session use acuity\_offer\_class; this tool books attendees. This MODIFIES the calendar and, unless suppressed, may send confirmation emails.
- `acuity_cancel_appointment`: Cancel appointment. CANCELS an existing appointment. This MODIFIES the calendar and, unless suppressed, may send cancellation emails.
- `acuity_reschedule_appointment`: Reschedule appointment. RESCHEDULES an existing appointment to a new time (and optionally a new calendar). This MODIFIES the calendar and, unless suppressed, may send update emails.
- `acuity_create_client`: Create client. CREATES a new client record in the account's client list. This ADDS data to the account.
- `acuity_create_certificate`: Create package or coupon code. WRITE: Creates a package or coupon code. Give productID for a package or couponID for a coupon, not both. Email assigns a package code to that client. The first call previews (confirm=false); set confirm=true only after the user approves. Creation is never retried.

### Your UsefulAPI plan (4)

- `acuity_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `acuity_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Acuity Scheduling tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `acuity_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Acuity Scheduling (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `acuity_cancel_subscription`: Cancel the paid plan. Cancel every paid Acuity Scheduling subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run acuity\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Acuity Scheduling in Claude or ChatGPT?

Find open times for an appointment type. Review the appointments for a day or week. Book a client, and add them if new. Reschedule or cancel an appointment. See which group classes have space. See [what you can do](https://usefulapi.io/acuity-scheduling/#uses) for the details.

### Is this an official Acuity Scheduling product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Acuity Scheduling. The server calls the Acuity Scheduling API with your own Acuity Scheduling access, so it sees only the data that your account can see.

### How do I connect Acuity Scheduling to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Acuity Scheduling by UsefulAPI** and the URL `https://acuity-scheduling.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Acuity User ID / Enterprise Instance ID** and **API Key**. Then turn on **Acuity Scheduling by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http acuity-scheduling https://acuity-scheduling.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/acuity-scheduling/#connect).

### How do I connect Acuity Scheduling to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Acuity Scheduling by UsefulAPI** and the URL `https://acuity-scheduling.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Acuity User ID / Enterprise Instance ID** and **API Key**. Then install **Acuity Scheduling by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Acuity Scheduling MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Acuity User ID / Enterprise Instance ID** and **API Key**. See [Before you connect](https://usefulapi.io/acuity-scheduling/#setup) for where to find them.

### Do I put my Acuity Scheduling key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Acuity User ID / Enterprise Instance ID** and **API Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Acuity Scheduling credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Acuity Scheduling API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Acuity Scheduling.

### Can the AI change my Acuity Scheduling data?

Yes, if you approve it. 8 of the 24 Acuity Scheduling tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`acuity_usage_status` is free). They do not change the limits of the Acuity Scheduling API, which still apply. Each subscription covers this Acuity Scheduling server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `acuity_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `acuity_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `acuity_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Acuity Scheduling tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `acuity_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Acuity Scheduling MCP server page](https://usefulapi.io/acuity-scheduling/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
