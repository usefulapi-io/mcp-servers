# Smoobu MCP server

> Check vacation-rental reservations, rates, availability and guest messages, and update bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smoobu).

- Server URL: https://smoobu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smoobu/

## Connect Smoobu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smoobu by UsefulAPI, URL https://smoobu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smoobu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmoobu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smoobu https://smoobu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smoobu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smoobu by UsefulAPI' https://smoobu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smoobu --url https://smoobu.usefulapi.io/mcp`, then `codex mcp login smoobu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smoobu by UsefulAPI, URL https://smoobu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smoobu by UsefulAPI, URL https://smoobu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smoobu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smoobu API key** and **Smoobu API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create both in the main Smoobu account → **Advanced → API Keys** (a paid account is required; trial accounts cannot create API keys). Enable **Allow access to guest personal data / Guest Data (PII)** on that key if you want guest names, contact details and messages. Smoobu returns empty personal-data fields without it. Message bodies may also be HTML-only. The secret is shown only once, when the key is created. Both are required for HMAC-signed requests. Your credentials are used only to call the Smoobu API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which guests arrive over the next 7 days, and at which properties?
- Which of my properties are free from August 3 to August 8, and at what price?
- Show me the latest guest messages across my bookings.
- Show the check-in time on Jane Smith's booking for Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Smoobu server only.

## Tools (27)

### Read only (18)

- `smoobu_get_user`: Get the current user. Fetch the Smoobu user these credentials belong to (id, name, email). A cheap way to confirm the setup works; the id is the customerId used by availability checks.
- `smoobu_list_apartments`: List properties. List every property (Smoobu calls them apartments) in the account, with id and name. Start here to get apartment ids.
- `smoobu_get_apartment`: Get one property. Fetch one property's details: location, time zone, rooms and beds, max occupancy, amenities, currency, min/max nightly price and type.
- `smoobu_list_reservations`: List reservations. List reservations across all channels (Airbnb, Booking.com, direct, ...), paginated, with guest, dates, check-in/out times, channel, price and payment status. Filter by stay range (from/to), arrival, departure, creation or modification date, and property. For arrival, departure, creation and modification filters, the server checks each booking on the page and adds a note when a booking is outside a requested range or has no date. A page without such a note only shows that its bookings passed this check; it does not prove that Smoobu applied the filter.
- `smoobu_occupancy_report`: Occupancy and revenue report. Occupancy and revenue for a date range (at most 366 days), computed here from every reservation in ONE call: per property, per month, or per property and month — nights available, blocked and booked, occupancy %, stays, revenue, ADR (revenue per booked night) and RevPAR (revenue per available night), plus totals and revenue by channel. Each night of a property counts once (double bookings are counted in double\_booked\_nights). Nights are the evenings of a stay (arrival counts, departure does not); a stay that crosses the range or a month is shared by nights. Blocked periods leave the available nights; cancellations are left out. Revenue is Smoobu's booking price (it can include cleaning and other fees), in each property's own currency, not converted. Reads at most 30 pages of 100 bookings; complete is false when there were more. Smoobu: GET /api/apartments and GET /api/reservations (paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `smoobu_owner_statement`: Owner statements. Monthly owner statements for property managers, computed here in ONE call from the reservations of the period (Smoobu has no owner statement and no owner field): per owner, the stays, nights, gross booking revenue, channel commission, revenue after commission, cleaning fees, city tax (shown only), management fee, the expenses you pass, and the owner payout, with a line per property and per booking, totals, and the bookings that need review. Pass owners as names with their Smoobu property ids (from smoobu\_list\_apartments); a property in no owner's list gets its own statement, and quiet properties show with zeros. basis departure (default) counts a stay in full in the period of its departure date, arrival by its arrival date, nights shares every amount by the nights inside the range. Gross is Smoobu's booking price; commission is its commission-included field (none when empty); cleaning is the cleaning-fee price elements (a list reply can lack some: with deduct\_cleaning a breakdown that does not add up to the price is listed in needs\_review). The management fee is management\_fee\_pct of the revenue after commission (or of gross with fee\_on gross), less cleaning when deduct\_cleaning, rounded once per stay. Unpaid stays count (an accrual statement) and are listed in needs\_review. Blocked periods and cancellations are left out. Amounts are in the booking's currency (its price elements; without one, the property's currency, marked currency\_from property, since a channel can have its own currency) and never added across currencies; amounts are rounded to 2 decimals (3-decimal currencies such as KWD lose their last digit); one statement per owner and currency; a stay without a price or a known currency adds no money and is listed in needs\_review. Range at most 366 days, usually one month. Reads at most 30 pages of 100 bookings (complete is false when there were more or paging failed); at most 100 booking lines per reply (page with bookings\_offset). Smoobu: GET /api/apartments, GET /api/apartments/{id} (currency) and GET /api/reservations with price elements (paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `smoobu_get_reservation`: Get one reservation. Fetch one reservation by id: guest, dates, check-in/out times, channel and its reference id, price, prepayment and deposit status, and the guest-app URL.
- `smoobu_list_price_elements`: List a reservation's price elements. List the financial breakdown of one reservation: base price, cleaning fee, add-ons, long-stay discounts and coupons, with amounts, tax and currency.
- `smoobu_get_reservation_placeholders`: Get a reservation's message placeholders. Get every placeholder value Smoobu would substitute into a message for this reservation: guest name, dates and times, nights, price and balance, online check-in link, guest-app link, door PIN codes and more. Useful for drafting a guest message.
- `smoobu_get_rates`: Get rates and availability. Get the nightly price, minimum length of stay and availability (0 = not available) for each date in a range, for one or more properties.
- `smoobu_check_availability`: Check availability and quote a stay. Check which properties can be booked for an arrival/departure pair and get the total price for each; unavailable ones come back with the reason (minimum stay, too many guests, arrival day, lead time...). Read-only, books nothing.
- `smoobu_list_message_threads`: List inbox threads. List the unified guest inbox: booking.guest\_name, latest\_message.subject, latest\_message.text\_content and latest\_message.html\_content, plus property and unread count. Read HTML when plain text is empty. Guest names and messages require Guest Data (PII) enabled for the key; missing upstream content is not reconstructed.
- `smoobu_get_conversation`: Read a booking conversation. Read one reservation and one page of its actual messages directly, rather than relying on an inbox thread's latest-message summary. Returns the guest name from the reservation and unmodified message subject, plain-text and HTML fields with pagination. If the reservation name is blank and it identifies a guest, also checks that guest's documented profile for a name. Uses only this connection's permissions; does not reconstruct missing content or change the key's PII access. At most three read requests. An empty body remains explicitly unresolved; a successful HTTP response is not evidence that content is present.
- `smoobu_list_reservation_messages`: List a reservation's messages. Get a reservation's conversation, paginated, preserving subject, message (plain text), messageHtml/htmlMessage (HTML), and type (1 = inbox / from guest, 2 = outbox / sent). Read HTML when message is empty. Guest names are on smoobu\_get\_reservation (guest-name) or smoobu\_list\_message\_threads (booking.guest\_name), not this endpoint; Guest Data (PII) must be enabled for the key. Missing upstream content is not reconstructed.
- `smoobu_list_guests`: List guests. List guests from the Smoobu CRM with their emails, phone numbers, address, notes and bookings; optionally search. Rows are compact by default: each booking shows only id, reference-id, type, arrival, departure, apartment, channel, price and is-blocked-booking; detail "full" returns every booking field (guest contact, check-in/out times, payment status ...), or use smoobu\_get\_reservation for one booking.
- `smoobu_get_guest`: Get one guest. Fetch one guest by id (the guestId on a reservation) with contact details, notes and every booking they have made.
- `smoobu_list_addons`: List add-ons. List the bookable add-ons (towels, breakfast, late check-out...) with amount, tax, calculation type (0 per booking, 1 per person, 2 per night, 3 per person and night) and the properties they apply to; optionally for one property.
- `smoobu_list_custom_placeholders`: List custom placeholders. List the account's custom message placeholders (key, default value, and whether they are global, per booking or per property), paginated with limit and offset.

### Changes data (5)

- `smoobu_create_reservation`: Create a reservation. Create a reservation (or a blocked period) on a property. Smoobu treats it like a booking from a channel and SYNCS the blocked dates to every connected channel (Airbnb, Booking.com, ...). Fails if the dates overlap an existing booking. This server offers no cancel — cancel it in Smoobu if needed. Which guest fields are mandatory depends on your booking-tool 'Form Content' settings.
- `smoobu_update_reservation`: Update a reservation. Update an existing reservation's times, guest contact, notes, guest counts, language, or price / prepayment / deposit amounts and paid status. Only the fields you pass are sent. Dates and property cannot be changed here.
- `smoobu_set_rates`: Set rates and minimum stays. Set the nightly price and/or minimum length of stay for dates on one or more properties. Smoobu PUSHES these to every channel with price sync enabled, so this changes live prices guests see. Reversible by setting the old values again — read them first with smoobu\_get\_rates. Each operation needs daily\_price, min\_length\_of\_stay, or both (a minimum stay alone needs an existing price).
- `smoobu_send_message_to_guest`: Send a message to a guest. Send a message to the guest of a reservation through Smoobu (it goes out on the booking's channel, e.g. the Airbnb or Booking.com inbox, or email). Delivered IMMEDIATELY and cannot be unsent — confirm the text with the user first.
- `smoobu_send_message_to_host`: Post a message to the host. Post a message on a reservation's thread addressed to the Smoobu user (the host). With internal=true it is an internal note hidden from the guest — handy for logging. Cannot be unsent.

### Your UsefulAPI plan (4)

- `smoobu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smoobu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smoobu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smoobu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smoobu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smoobu_cancel_subscription`: Cancel the paid plan. Cancel every paid Smoobu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smoobu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smoobu in Claude or ChatGPT?

See who arrives soon and where. Find open properties for dates and quote the price. Read guest conversations and draft a reply. Break down a reservation's price. Set rates, create or update bookings, or message guests. See [what you can do](https://usefulapi.io/smoobu/#uses) for the details.

### Is this an official Smoobu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smoobu. The server calls the Smoobu API with your own Smoobu access, so it sees only the data that your account can see.

### How do I connect Smoobu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smoobu by UsefulAPI** and the URL `https://smoobu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Smoobu API key** and **Smoobu API secret**. Then turn on **Smoobu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smoobu https://smoobu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smoobu/#connect).

### How do I connect Smoobu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smoobu by UsefulAPI** and the URL `https://smoobu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Smoobu API key** and **Smoobu API secret**. Then install **Smoobu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smoobu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Smoobu API key** and **Smoobu API secret**. See [Before you connect](https://usefulapi.io/smoobu/#setup) for where to find them.

### Do I put my Smoobu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smoobu API key** and **Smoobu API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smoobu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smoobu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smoobu.

### Can the AI change my Smoobu data?

Yes, if you approve it. 5 of the 23 Smoobu tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smoobu_usage_status` is free). They do not change the limits of the Smoobu API, which still apply. Each subscription covers this Smoobu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smoobu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smoobu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smoobu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smoobu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smoobu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smoobu MCP server page](https://usefulapi.io/smoobu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
