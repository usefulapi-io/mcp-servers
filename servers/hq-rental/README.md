# HQ Rental Software MCP server

> Read bookings, fleet, rates and invoices; comment on or assign reservations in HQ Rental Software. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HQ Rental Software).

- Server URL: https://hq-rental.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hq-rental/

## Connect HQ Rental Software to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HQ Rental Software by UsefulAPI, URL https://hq-rental.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HQ%20Rental%20Software%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhq-rental.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hq-rental https://hq-rental.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hq-rental@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HQ Rental Software by UsefulAPI' https://hq-rental.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hq-rental --url https://hq-rental.usefulapi.io/mcp`, then `codex mcp login hq-rental`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HQ Rental Software by UsefulAPI, URL https://hq-rental.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HQ Rental Software by UsefulAPI, URL https://hq-rental.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hq-rental.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tenant token**, **User token** and **Region (API host)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

API access needs a **Professional or Enterprise** plan. An administrator enables it in HQ under **Settings → Car Rental → Integrations → Custom Integration → Enable**; HQ then emails the base API URL (pick the matching region here) and a token for the new “Custom Integration” user. The **tenant token** is in **Settings → Integrations → Api Token**; a **user token** is made in **Settings → Users** (open the user, “Generate new token”). The tokens are used only to call the HQ API on your behalf; they are never shown to anyone.

## Example requests

- Which reservations have an outstanding balance?
- What vehicle classes are free from Friday 10:00 to Monday 10:00 at my main location, and at what price?
- Show today's pick-ups and returns from the daily manifest.
- Add a comment to reservation 1042: customer will arrive one hour late.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HQ Rental Software server only.

## Tools (32)

### Read only (25)

- `hqrental_list_reservations`: List reservations. List rental reservations with customer, vehicle class, dates, locations, status and totals. Narrow with `filters` (for example outstanding\_balance greater\_than 0 finds unpaid reservations).
- `hqrental_get_reservation`: Get reservation. One reservation by id with its customer, vehicle, charges and balance.
- `hqrental_list_reservation_payments`: List reservation payments. The payments recorded on one reservation.
- `hqrental_list_reservation_comments`: List reservation comments. The internal comments on one reservation.
- `hqrental_list_available_vehicles`: List vehicles available for a reservation. The vehicles that can be assigned to an existing reservation for its dates.
- `hqrental_check_availability`: Check availability and prices. For a pick-up and return date, time and location, list the vehicle classes that are available with their price for the period. Read-only: nothing is booked. brand\_id is the company brand of the booking (1 for a single-brand account; see hqrental\_list\_locations).
- `hqrental_list_quotes`: List quotes. List reservation quotes, optionally by brand, customer email or creation date.
- `hqrental_list_booking_attempts`: List abandoned booking attempts. Booking attempts that started on the website but were not completed (leads to follow up).
- `hqrental_get_daily_manifest`: Get daily manifest. The 'mine' dashboard (daily manifest): today's pick-ups, returns and what needs attention.
- `hqrental_list_fines`: List fines. Traffic and other fines recorded against reservations or vehicles.
- `hqrental_list_contact_categories`: List contact categories. The contact categories (for example Customers) with their ids; list\_contacts needs a category id.
- `hqrental_list_contacts`: List contacts (customers). List the contacts of one category (customers, drivers, companies), with name, email, phone, address and driver licence. Search with global\_search or filters (columns first\_name, last\_name, email, phone\_number, city, country, driver\_license).
- `hqrental_get_contact`: Get contact. One contact by id: name, email, phone, address, driver licence.
- `hqrental_list_vehicles`: List vehicles. List fleet vehicles with plate, VIN, model, class, location and status. Optionally by plate/VIN/key, or by vehicle class (with its active rates).
- `hqrental_get_vehicle`: Get vehicle. One vehicle by id with its details.
- `hqrental_list_vehicle_damages`: List vehicle damages. Recorded damages of one vehicle.
- `hqrental_list_vehicle_types`: List vehicle types. The vehicle types (classes) of the fleet.
- `hqrental_list_locations`: List locations. Pick-up and return locations, optionally of one company brand.
- `hqrental_list_additional_charges`: List additional charges. The extras and additional charges (child seat, GPS, insurance...) that can be added to a reservation.
- `hqrental_list_repair_orders`: List repair orders. Maintenance repair orders of the fleet. Narrow with `filters`.
- `hqrental_list_rates`: List rates. Rental rates, optionally for one season, vehicle class, rate type or rate code.
- `hqrental_list_rate_types`: List rate types. The rate types (daily, weekly...).
- `hqrental_list_invoices`: List invoices. List invoices with contact and line items. Filter with `filters`, for example issued\_on between '2026-01-01,2026-01-31' (type date).
- `hqrental_get_invoice`: Get invoice. One invoice by id with its contact and line items.
- `hqrental_list_invoice_payments`: List invoice payments. The payments and refunds of one invoice, most recent first. Filter with `filters` (columns type, method, contact\_id; date column paid\_on).

### Changes data (3)

- `hqrental_add_reservation_comment`: Add reservation comment. WRITE: add an internal comment to a reservation (not sent to the customer). It is added each time you call it.
- `hqrental_assign_vehicle`: Assign vehicle to reservation. WRITE: assign a vehicle to a reservation (see hqrental\_list\_available\_vehicles). Changes the booking and may notify the customer according to the account's settings.
- `hqrental_set_reservation_status`: Set reservation status. WRITE: change a reservation's status to open (confirmed), pending, quote, cancelled or no\_show. Cancelling or marking a no-show affects the booking, its availability and possibly its charges and customer emails, according to the account's settings; confirm with the user first.

### Your UsefulAPI plan (4)

- `hqrental_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hqrental_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HQ Rental Software tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hqrental_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HQ Rental Software (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hqrental_cancel_subscription`: Cancel the paid plan. Cancel every paid HQ Rental Software subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hqrental\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HQ Rental Software in Claude or ChatGPT?

Find reservations with an outstanding balance. Check vehicle classes and prices for a period. Review today's pick-ups and returns. Follow up on vehicle damages and repairs. Assign a vehicle or add a comment to a booking. See [what you can do](https://usefulapi.io/hq-rental/#uses) for the details.

### Is this an official HQ Rental Software product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HQ Rental Software. The server calls the HQ Rental Software API with your own HQ Rental Software access, so it sees only the data that your account can see.

### How do I connect HQ Rental Software to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HQ Rental Software by UsefulAPI** and the URL `https://hq-rental.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tenant token**, **User token** and **Region (API host)**. Then turn on **HQ Rental Software by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hq-rental https://hq-rental.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hq-rental/#connect).

### How do I connect HQ Rental Software to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HQ Rental Software by UsefulAPI** and the URL `https://hq-rental.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tenant token**, **User token** and **Region (API host)**. Then install **HQ Rental Software by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HQ Rental Software MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tenant token**, **User token** and **Region (API host)**. See [Before you connect](https://usefulapi.io/hq-rental/#setup) for where to find them.

### Do I put my HQ Rental Software key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tenant token**, **User token** and **Region (API host)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HQ Rental Software credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HQ Rental Software API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HQ Rental Software.

### Can the AI change my HQ Rental Software data?

Yes, if you approve it. 3 of the 28 HQ Rental Software tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hqrental_usage_status` is free). They do not change the limits of the HQ Rental Software API, which still apply. Each subscription covers this HQ Rental Software server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hqrental_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hqrental_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hqrental_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HQ Rental Software tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hqrental_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HQ Rental Software MCP server page](https://usefulapi.io/hq-rental/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
