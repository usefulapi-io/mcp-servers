# Bookafy MCP server

> Review appointments, customers and staff, and manage Bookafy bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bookafy).

- Server URL: https://bookafy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bookafy/

## Connect Bookafy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bookafy by UsefulAPI, URL https://bookafy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bookafy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbookafy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bookafy https://bookafy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bookafy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bookafy by UsefulAPI' https://bookafy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bookafy --url https://bookafy.usefulapi.io/mcp`, then `codex mcp login bookafy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bookafy by UsefulAPI, URL https://bookafy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bookafy by UsefulAPI, URL https://bookafy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bookafy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookafy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Bookafy → **Settings → Integrations** (the API key of an admin user; API access depends on your Bookafy plan). Your key is used only to call the Bookafy API on your behalf; it is never shown to anyone.

## Example requests

- What appointments does Maria have next week?
- Which services do I offer and what are their booking links?
- Find the customer with the email jane@example.com.
- Reschedule appointment 1788326 to Thursday at 2 pm.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per admin account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per admin account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per admin account, 1,000,000 tool calls / month

Each paid plan covers this Bookafy server only.

## Tools (19)

### Read only (10)

- `bookafy_get_account`: Get account. The account this API key belongs to: the admin user's email. Use it to confirm which Bookafy account is connected.
- `bookafy_list_appointments`: List appointments. List the appointments of ONE staff member (identified by their email: take it from bookafy\_list\_staff), newest first, optionally within a UTC date range. Each item has the service, customer, start/end time (UTC), title, price, duration and status. Page with page/per\_page (default 25). Cancel/reschedule tokens are never returned.
- `bookafy_list_customers`: List customers. List the account's customers (id, name, email, phone and custom booking-form answers). Bookafy returns the whole list at once; use `search` (matches name, email or phone) and `limit`/`offset` to page through it.
- `bookafy_list_services`: List services. List every service (appointment type) with id, name, price, duration, buffers, category, scheduling mode and online-meeting options. Use the ids when booking.
- `bookafy_list_appointment_types`: List appointment types with booking links. The appointment types grouped by category, each with its public booking-page link — use it to give a customer the link to book themselves.
- `bookafy_list_staff`: List staff. List the staff users (id, name, email, booking-page URL). Use the id or email for appointments.
- `bookafy_list_classes`: List classes. List classes and one-off appointments with price, duration, location, seats, booking link and their sessions (date, seats total/filled/remaining, zoom link).
- `bookafy_get_class`: Get class with sessions and attendees. One class with its sessions and the attendees booked on each (name, email, phone, booking time). Optional filters narrow the sessions.
- `bookafy_list_session_attendees`: List session attendees. The attendees of one class session (name, email, phone). Get session ids from bookafy\_list\_classes.
- `bookafy_list_webhooks`: List webhook subscriptions. List the webhook subscriptions (id, callback URL, event type such as appointment\_created or customer\_updated). Read-only.

### Changes data (5)

- `bookafy_create_appointment`: Create appointment. WRITE: book an appointment for a customer with a staff member and service (ids from bookafy\_list\_staff and bookafy\_list\_services). The customer is created from the given name/email/phone. Bookafy may email the booking confirmation to the customer and add the event to connected calendars, so only call it when the user clearly asked to book. Times are converted to UTC.
- `bookafy_update_appointment`: Update appointment. WRITE: reschedule or edit an existing appointment. Send the required staff, service, new times and customer name — read current values with bookafy\_list\_appointments first. Omitted optional fields are not sent. The customer may be notified of the change. Times are converted to UTC.
- `bookafy_cancel_appointment`: Cancel appointment. WRITE, IRREVERSIBLE: delete (cancel) an appointment. Bookafy may notify the customer and remove the event from connected calendars, and the appointment cannot be restored through the API. Only call it when the user explicitly asked to cancel this appointment.
- `bookafy_create_customer`: Create customer. WRITE: add a customer record (name required; email, phone and custom booking-form answers optional). It does not book anything.
- `bookafy_update_customer`: Update customer. WRITE: change a customer's details. Bookafy needs the name every time, so pass the current name when you only change the email or phone. Fields you leave out are not sent.

### Your UsefulAPI plan (4)

- `bookafy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bookafy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bookafy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bookafy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bookafy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bookafy_cancel_subscription`: Cancel the paid plan. Cancel every paid Bookafy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bookafy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bookafy in Claude or ChatGPT?

Review a staff calendar. Share a self-booking link. Find a customer record. Reschedule an appointment. See [what you can do](https://usefulapi.io/bookafy/#uses) for the details.

### Is this an official Bookafy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bookafy. The server calls the Bookafy API with your own Bookafy access, so it sees only the data that your account can see.

### How do I connect Bookafy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bookafy by UsefulAPI** and the URL `https://bookafy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bookafy API key**. Then turn on **Bookafy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bookafy https://bookafy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bookafy/#connect).

### How do I connect Bookafy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bookafy by UsefulAPI** and the URL `https://bookafy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bookafy API key**. Then install **Bookafy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bookafy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bookafy API key**. See [Before you connect](https://usefulapi.io/bookafy/#setup) for where to find it.

### Do I put my Bookafy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookafy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bookafy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bookafy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bookafy.

### Can the AI change my Bookafy data?

Yes, if you approve it. 5 of the 15 Bookafy tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bookafy_usage_status` is free). They do not change the limits of the Bookafy API, which still apply. Each subscription covers this Bookafy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bookafy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bookafy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bookafy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bookafy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bookafy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bookafy MCP server page](https://usefulapi.io/bookafy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
