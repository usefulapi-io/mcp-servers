# AgendaPro MCP server

> Read AgendaPro bookings, slots, clients, services and sales; create, update and cancel bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AgendaPro).

- Server URL: https://agendapro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agendapro/

## Connect AgendaPro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AgendaPro by UsefulAPI, URL https://agendapro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AgendaPro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagendapro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agendapro https://agendapro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agendapro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AgendaPro by UsefulAPI' https://agendapro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agendapro --url https://agendapro.usefulapi.io/mcp`, then `codex mcp login agendapro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AgendaPro by UsefulAPI, URL https://agendapro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AgendaPro by UsefulAPI, URL https://agendapro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agendapro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgendaPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

API access needs the **Pro plan**. Create the key in AgendaPro → **Configuraciones → Integraciones** (it is shown only once, and a company can have 2 active keys, so a dedicated key for this connection is easy to revoke). A key limited to some scopes limits the tools in the same way, and it needs at least one of the scopes locations:read, providers:read or services:read (they identify your company). Your key is used only to call the AgendaPro API on your behalf; it is never shown to anyone.

## Example requests

- Which appointments do we have at my main location tomorrow, and which provider has free slots in the afternoon?
- Find the client María López and show her upcoming bookings.
- Book a 60-minute service for client 42 with provider 5 next Tuesday at 10:00.
- What did we sell last week, and which sales are only partially paid?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AgendaPro server only.

## Tools (28)

### Read only (19)

- `agendapro_list_locations`: List locations. List the business's locations (sucursales / locales): id, name, address, phone, email, timezone, opening hours and country. Location ids are needed for bookings, slots and sales filters.
- `agendapro_get_location`: Get location. One location by id, with address, coordinates, timezone and weekly opening hours.
- `agendapro_list_services`: List services. List the services (treatments, classes, sessions) the business offers: id, name, price, duration, type, category, whether online booking/payment is on, and the location. Service ids are needed to book.
- `agendapro_get_service`: Get service. One service by id, including its category, images and the providers who perform it.
- `agendapro_list_service_categories`: List service categories. List service categories, ordered as the business arranges them.
- `agendapro_list_providers`: List providers. List service providers (the staff who take bookings): id, public name, location, active flag, online-booking flag and working hours. Provider ids are needed to book.
- `agendapro_get_provider`: Get provider. One service provider by id, with biography, images and working hours including breaks.
- `agendapro_list_bookings`: List bookings. List bookings (reservas / appointments) with time, status, service, provider, client id, location, price and the linked sale. AgendaPro requires at least ONE of client\_id, location\_id, service\_id or service\_provider\_id; dates only narrow the result. A sale may be a membership covering several bookings, so do not total amounts by sale id.
- `agendapro_get_booking`: Get booking. One booking by id with status, service, provider, client id, location, prices, notes and the linked sale.
- `agendapro_list_available_slots`: List available slots. Free booking time windows at a location on one date (optionally for one service and/or provider): start/end time, provider, plus a metadata summary (service duration, slot count). Use before creating a booking.
- `agendapro_list_clients`: List clients. List the business's clients (customers) page by page: name, email, phone, identification number, address, birth date, record number, active flag. Personal data: only use it for the task at hand. To find one person use agendapro\_search\_clients.
- `agendapro_search_clients`: Search clients. Find clients by free text (name, email, phone, identification number or record number): a short ranked list with id, full name, email, phone. The fastest way to get a client\_id.
- `agendapro_get_client`: Get client. One client by id with contact details, address, birth date, record number and active flag.
- `agendapro_list_client_custom_attributes`: List a client's custom attributes. The custom attribute values stored for one client (id, name, datatype, value).
- `agendapro_list_custom_attributes`: List custom attribute templates. The custom client fields the business defined (id, name, datatype, mandatory, group, choices). Use the template ids when setting custom\_attributes on a client.
- `agendapro_list_sales`: List sales. List sales (ventas): status (partially\_paid, paid, canceled, refunded), paid and pending amounts, paid-at time, location, client id and the payment transactions. Filter by paid date range, location or client.
- `agendapro_get_sale`: Get sale. One sale by id with amounts, status, location and its payment transactions (amount, paid-at, payment method).
- `agendapro_list_products`: List products. List retail products in the catalog: name, SKU, price, active flag, category, brand and display.
- `agendapro_get_product`: Get product. One catalog product by id with description, SKU, price, category, brand and display.

### Changes data (5)

- `agendapro_create_booking`: Create booking. WRITE: create a booking for an existing client, service, provider and location. Check agendapro\_list\_available\_slots first. status\_id must be a non-cancelled status: copy the status.id of an existing booking (agendapro\_list\_bookings). AgendaPro does NOT send email/SMS/WhatsApp notifications for bookings created through the API. Not idempotent: calling twice books twice.
- `agendapro_update_booking`: Update booking. WRITE: change an existing booking (partial update: only the fields you pass change): move it, switch service/provider/location, change status, price or notes. The merchant's customer policy applies: a change too close to the start time, or past the maximum number of changes, is refused with HTTP 422 and must not be retried.
- `agendapro_cancel_booking`: Cancel booking. WRITE: cancel a booking. This cannot be undone through the API. The merchant's customer policy applies: a cancellation that is disabled, too close to the start time or past the maximum number of changes is refused with HTTP 422 (tell the user the merchant does not allow it; do not retry). Confirm with the user before calling.
- `agendapro_create_client`: Create client. WRITE: create a new client. first\_name is required and at least one of last\_name, email or phone must also be given (AgendaPro's rule). Search first (agendapro\_search\_clients) to avoid duplicates; not idempotent. No message is sent to the client.
- `agendapro_update_client`: Update client. WRITE: change an existing client (partial update: only the fields you pass change; it overwrites the stored value).

### Your UsefulAPI plan (4)

- `agendapro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agendapro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AgendaPro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agendapro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AgendaPro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agendapro_cancel_subscription`: Cancel the paid plan. Cancel every paid AgendaPro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agendapro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AgendaPro in Claude or ChatGPT?

List the bookings of a location for a day. Find open booking slots. Find a client and their bookings. Review sales and what is still unpaid. Book an appointment for a client. Move, change or cancel a booking. See [what you can do](https://usefulapi.io/agendapro/#uses) for the details.

### Is this an official AgendaPro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AgendaPro. The server calls the AgendaPro API with your own AgendaPro access, so it sees only the data that your account can see.

### How do I connect AgendaPro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AgendaPro by UsefulAPI** and the URL `https://agendapro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AgendaPro API key**. Then turn on **AgendaPro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agendapro https://agendapro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agendapro/#connect).

### How do I connect AgendaPro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AgendaPro by UsefulAPI** and the URL `https://agendapro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AgendaPro API key**. Then install **AgendaPro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AgendaPro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AgendaPro API key**. See [Before you connect](https://usefulapi.io/agendapro/#setup) for where to find it.

### Do I put my AgendaPro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgendaPro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AgendaPro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AgendaPro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AgendaPro.

### Can the AI change my AgendaPro data?

Yes, if you approve it. 5 of the 24 AgendaPro tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agendapro_usage_status` is free). They do not change the limits of the AgendaPro API, which still apply. Each subscription covers this AgendaPro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agendapro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agendapro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agendapro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AgendaPro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agendapro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AgendaPro MCP server page](https://usefulapi.io/agendapro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
