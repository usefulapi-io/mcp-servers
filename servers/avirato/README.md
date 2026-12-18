# Avirato MCP server

> Read reservations, availability, rates and prices; record cash payments in Avirato. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Avirato).

- Server URL: https://avirato.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/avirato/

## Connect Avirato to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Avirato by UsefulAPI, URL https://avirato.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Avirato%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Favirato.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http avirato https://avirato.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install avirato@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Avirato by UsefulAPI' https://avirato.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add avirato --url https://avirato.usefulapi.io/mcp`, then `codex mcp login avirato`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Avirato by UsefulAPI, URL https://avirato.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Avirato by UsefulAPI, URL https://avirato.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://avirato.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user email**, **API user password** and **Establishment code (webCode)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a **dedicated API user** in Avirato: Menú → Configuración → Mi cuenta → **Usuarios y seguridad**, new user with its own email, tick only **API**, save, confirm the verification email and set its password. The establishment code is the number at the end of the link from Configuración → Canales de venta → Motor de reservas → **Generador de enlaces**. Your login is stored encrypted and used only to call the Avirato API on your behalf; it is never shown to anyone. Avirato limits requests per source IP: after a wrong password wait a moment before retrying.

## Example requests

- Who checks in at my hotel tomorrow and who checks out?
- Which rooms are free from 12 to 15 November?
- How much is a double room on the standard rate for 3 nights from 20 December, 2 adults?
- Show the reservation 123456 with what is still outstanding.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Avirato server only.

## Tools (27)

### Read only (22)

- `avirato_list_reservations`: List reservations between dates. Reservations of the establishment between two dates (reservation id, channel booking id, room, rate, guest name and document, check-in/out, price, paid and outstanding, status, notes) plus a summary of counts by status. Dates are whole days (yyyy-mm-dd) or exact date-times.
- `avirato_get_reservation`: Get a reservation. One reservation by the hotel's own booking id, or by a channel's booking id together with the channel (operator) id. Returns the booking(s) with guest, room, rate, dates, price, paid and outstanding amounts and status. Card data is never returned.
- `avirato_get_reservation_details`: Get reservation details. Extended information of one reservation by its booking id (the reservationInfo view). Card data is never returned.
- `avirato_get_related_reservations`: Get related reservations. A reservation with the other reservations of the same group (master booking and its related rooms). Card data is never returned.
- `avirato_list_all_reservations`: List all reservations. Every reservation of the establishment in the PMS (can be a very large list for an old hotel; prefer avirato\_list\_reservations with a date range). Returns `limit` entries from `offset` (default the first 100), the total count and next\_offset. Card data is never returned.
- `avirato_list_booking_channels`: List booking channels. The sales channels (operators: OTAs, own website, ...) that book into the establishment, with their operator ids (used by avirato\_get\_reservation).
- `avirato_check_availability`: Check availability. Availability of rooms for a stay: which room types and rooms are free between check-in and check-out, optionally limited to a room category, rooms, room types or zones.
- `avirato_list_available_spaces`: List available rooms. The free rooms (spaces) of one room category between two dates.
- `avirato_get_unavailable_dates`: Get unavailable dates of a room. The dates a room (space) is not free from a start date on, ignoring the given booking (useful to check whether a booking can be extended or moved).
- `avirato_get_booking_engine_overview`: Get rooms, diets, extras and availability overview. The booking-engine start data between two dates: room types with descriptions and availability, meal plans (diets), taxes, extras and billing configuration. The quickest way to learn the room type, space type and rate ids of the establishment.
- `avirato_list_rates`: List rates. The rates of the establishment (name, minimum/maximum stay, refundable, linked rate and percentage, release days, room category), optionally only some rate ids and one rate mode.
- `avirato_list_rates_by_room_category`: List rates by room category. All rates of the establishment, optionally limited to some rate ids and room categories (space types).
- `avirato_get_rate`: Get a rate. One rate by id: name, stay limits, refundable, linked and master rate, release days and mode.
- `avirato_get_price`: Get the price of a stay. The final price of a stay for one room type and rate, with discounts and increments applied, for a number of adults, children, meal plan and rooms.
- `avirato_get_prices_map`: Get a price calendar. Prices per room type and rate for each day of a period, with the establishment's taxes.
- `avirato_get_discounts`: Get discounts. The discounts and increments that apply to room types and rates for a period and a number of rooms.
- `avirato_list_diets`: List meal plans. The meal plans (diets) of the establishment with their ids, as used by the price tools.
- `avirato_list_rate_releases`: List rate release days. The release (minimum advance booking) days of each rate.
- `avirato_get_minimum_stay`: Get minimum stay restrictions. The minimum-stay restrictions per day for room types and rates over a period.
- `avirato_get_daily_prices`: Get daily prices of a rate. The daily prices of one rate on one date (per room type and occupancy).
- `avirato_list_promotional_packages`: List promotional packages. The promotional packages of the establishment with their extras.
- `avirato_list_extras`: List extras. The extras (additional services) that can be charged on a booking.

### Changes data (1)

- `avirato_add_booking_cash_payment`: Record a cash payment on a booking. WRITE: records a cash payment on an existing booking in the hotel's PMS (it changes the booking's paid and outstanding amounts and cannot be undone through this server). Not idempotent: calling it twice records two payments. Confirm the booking id and the amount with the user first, then pass confirm: true. If the call fails with a network error or timeout the payment may still have been recorded: read the booking (avirato\_get\_reservation) and check its payments before trying again. Card payments are not supported.

### Your UsefulAPI plan (4)

- `avirato_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `avirato_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Avirato tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `avirato_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Avirato (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `avirato_cancel_subscription`: Cancel the paid plan. Cancel every paid Avirato subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run avirato\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Avirato in Claude or ChatGPT?

Check tomorrow's arrivals and departures. Find a room and quote the price of a stay. Review the price calendar and discounts. Trace a booking from a sales channel. Record a cash payment on a booking. See [what you can do](https://usefulapi.io/avirato/#uses) for the details.

### Is this an official Avirato product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Avirato. The server calls the Avirato API with your own Avirato access, so it sees only the data that your account can see.

### How do I connect Avirato to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Avirato by UsefulAPI** and the URL `https://avirato.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API user email**, **API user password** and **Establishment code (webCode)**. Then turn on **Avirato by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http avirato https://avirato.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/avirato/#connect).

### How do I connect Avirato to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Avirato by UsefulAPI** and the URL `https://avirato.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API user email**, **API user password** and **Establishment code (webCode)**. Then install **Avirato by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Avirato MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API user email**, **API user password** and **Establishment code (webCode)**. See [Before you connect](https://usefulapi.io/avirato/#setup) for where to find them.

### Do I put my Avirato key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user email**, **API user password** and **Establishment code (webCode)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Avirato credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Avirato API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Avirato.

### Can the AI change my Avirato data?

Yes, if you approve it. 1 of the 23 Avirato tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`avirato_usage_status` is free). They do not change the limits of the Avirato API, which still apply. Each subscription covers this Avirato server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `avirato_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `avirato_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `avirato_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Avirato tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `avirato_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Avirato MCP server page](https://usefulapi.io/avirato/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
