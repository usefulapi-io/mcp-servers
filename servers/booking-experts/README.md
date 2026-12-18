# Booking Experts MCP server

> Read reservations, invoices and availability; add memos, check guests in or out in Booking Experts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Booking Experts).

- Server URL: https://booking-experts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/booking-experts/

## Connect Booking Experts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Booking Experts by UsefulAPI, URL https://booking-experts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Booking%20Experts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbooking-experts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http booking-experts https://booking-experts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install booking-experts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Booking Experts by UsefulAPI' https://booking-experts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add booking-experts --url https://booking-experts.usefulapi.io/mcp`, then `codex mcp login booking-experts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Booking Experts by UsefulAPI, URL https://booking-experts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Booking Experts by UsefulAPI, URL https://booking-experts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://booking-experts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Booking Experts API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a private app in Booking Experts (**Apps → Developers → New App**, authentication method **API key**), tick the permissions you want the AI to have, install it on your organization and copy the API key from the installation page. The key can only do what those permissions allow. It is used only to call the Booking Experts API on your behalf; it is never shown to anyone.

## Example requests

- Who arrives at my park tomorrow, and which units are they staying in?
- Which reservations were created in the last 7 days?
- Is a 6-person chalet free from 4 to 11 July?
- Add a memo to reservation 48213: guests arrive after 22:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Booking Experts server only.

## Tools (30)

### Read only (23)

- `bookingexperts_get_subscription`: Get subscription. Show what this API key may do: the app subscription of the key, its organization and current\_scopes (the permissions the app was granted, such as reservation|read). Use it to explain a 403 NO\_VALID\_SCOPE.
- `bookingexperts_get_organization`: Get organization. The organization (company) the API key belongs to: name, website, locale and currency.
- `bookingexperts_list_administrations`: List administrations. List the administrations (parks, campsites, hotels) the key can access. Their ids are needed by almost every other tool.
- `bookingexperts_get_administration`: Get administration. One administration (park): address, contact details, currency, timezone, guest-data settings.
- `bookingexperts_list_reservations`: List reservations. List reservations (a stay of one accommodation: dates, guests, prices). Useful filters: start\_date and end\_date as ranges (2026-07-01..2026-07-08), guest\_name, checked\_in\_on, booking, rentable\_type, created\_at. Add include=booking.customer,main\_order\_items for who and how much. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_get_reservation`: Get reservation. One reservation with its dates, guests and prices.
- `bookingexperts_list_bookings`: List bookings. List bookings (the customer-facing order that holds one or more reservations). Useful filters: state, booking\_nr, reference\_nr, customer, channel, created\_at. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_get_booking`: Get booking. One booking with its state, customer and reservations (use include=customer,reservations).
- `bookingexperts_list_orders`: List orders. List orders (the financial side of a booking: totals, invoices, downpayment). Useful filters: state, booking\_nr, customer, channel, created\_at. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_customers`: List customers. List customers (the booker): name, email, phone, address, company. Contains personal data. Useful filters: email, last\_name (~term to search), company, city, country\_code. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_get_customer`: Get customer. One customer record. Contains personal data.
- `bookingexperts_list_guests`: List guests. List the guests present in the park on one night (stay\_date is required by Booking Experts): names, birth dates, nationality, identity documents. Contains personal data. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_rentable_types`: List rentable types. List accommodation types (for example 'Chalet 6 persons', 'Pitch XL'): descriptions, capacity, rules. Archived types are left out. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_rentables`: List rentables. List individual rentable units (a numbered pitch, one chalet) with their type and active period. Archived units are left out. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_invoices`: List invoices. List invoices: number, date, debtor, totals. Useful filters: date, type, invoice\_nr, booking, debtor, total. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_get_invoice`: Get invoice. One invoice (use include=invoice\_items for the lines).
- `bookingexperts_list_payments`: List payments. List payments received: amount, method, date, booking and invoice. Useful filters: paid\_at as a range, payment\_method, booking, invoice. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_extras`: List extras. List extras (add-ons such as linen, firewood, a pet fee) with their names, prices and settings. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_agenda_periods`: List agenda periods. List the periods on the occupancy calendar: reservations, blocked and maintenance periods per unit. Useful filters: start\_date, end\_date, type, rentable, reservation. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_reviews`: List reviews. List guest reviews with score, text and stay dates. Useful filters: score, visible, stayed\_date, rentable\_type. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_list_channels`: List channels. List the sales channels of the administration (own website, OTAs, tour operators, front desk). Archived channels are left out. Paged (30 per page by default): the reply's links.next is the next page.
- `bookingexperts_search_availability`: Search availability. Search which accommodations are available across the channels the key can access, with prices. Give an arrival date range and length of stay as filters, for example {"start\_date":"2026-07-04..2026-07-05","los":7,"guest\_group\[adults\]":2,"administration\_ids":"12"} (date ranges end exclusive). Other filters: rentable\_type\_ids, semantic\_segments (house, pitch, room, berth, apartment, ...), amenity\_ids, country\_codes, price.
- `bookingexperts_get_rentable_type_availability`: Get rentable type availability. Day by day availability of one accommodation type on one channel for a date range (up to 24 months ahead, length of stay up to 30). Get channel and type ids from bookingexperts\_list\_channels and bookingexperts\_list\_rentable\_types.

### Changes data (3)

- `bookingexperts_add_reservation_memo`: Add reservation memo. WRITE: add a memo (note) to a reservation; it shows on the reservation's detail page for the park's staff. Plain text or simple HTML. Cannot be undone from here.
- `bookingexperts_check_in_reservation`: Check in reservation. WRITE: register that the guests of a reservation have arrived (sets checked\_in\_on). May trigger the park's check-in automations such as access codes or messages. Only call it when the user clearly asked for this reservation.
- `bookingexperts_check_out_reservation`: Check out reservation. WRITE: register that the guests of a reservation have left (sets checked\_out\_on). May trigger the park's check-out automations. Only call it when the user clearly asked for this reservation.

### Your UsefulAPI plan (4)

- `bookingexperts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bookingexperts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Booking Experts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bookingexperts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Booking Experts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bookingexperts_cancel_subscription`: Cancel the paid plan. Cancel every paid Booking Experts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bookingexperts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Booking Experts in Claude or ChatGPT?

List the reservations that start on a chosen day. Check which accommodations are open for a stay. Review bookings and payments for a period. Read guest reviews and the sales channels. Add a memo to a reservation. Record a guest check-in or check-out. See [what you can do](https://usefulapi.io/booking-experts/#uses) for the details.

### Is this an official Booking Experts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Booking Experts. The server calls the Booking Experts API with your own Booking Experts access, so it sees only the data that your account can see.

### How do I connect Booking Experts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Booking Experts by UsefulAPI** and the URL `https://booking-experts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Booking Experts API key**. Then turn on **Booking Experts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http booking-experts https://booking-experts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/booking-experts/#connect).

### How do I connect Booking Experts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Booking Experts by UsefulAPI** and the URL `https://booking-experts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Booking Experts API key**. Then install **Booking Experts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Booking Experts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Booking Experts API key**. See [Before you connect](https://usefulapi.io/booking-experts/#setup) for where to find it.

### Do I put my Booking Experts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Booking Experts API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Booking Experts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Booking Experts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Booking Experts.

### Can the AI change my Booking Experts data?

Yes, if you approve it. 3 of the 26 Booking Experts tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bookingexperts_usage_status` is free). They do not change the limits of the Booking Experts API, which still apply. Each subscription covers this Booking Experts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bookingexperts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bookingexperts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bookingexperts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Booking Experts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bookingexperts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Booking Experts MCP server page](https://usefulapi.io/booking-experts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
