# Bookingmood MCP server

> Read Bookingmood bookings, availability, guests, payments and invoices; update bookings, contacts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bookingmood).

- Server URL: https://bookingmood.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bookingmood/

## Connect Bookingmood to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bookingmood by UsefulAPI, URL https://bookingmood.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bookingmood%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbookingmood.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bookingmood https://bookingmood.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bookingmood@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bookingmood by UsefulAPI' https://bookingmood.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bookingmood --url https://bookingmood.usefulapi.io/mcp`, then `codex mcp login bookingmood`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bookingmood by UsefulAPI, URL https://bookingmood.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bookingmood by UsefulAPI, URL https://bookingmood.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bookingmood.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookingmood API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your Bookingmood admin dashboard: **Settings** of your organization, **API keys** at the bottom of the page. The key belongs to your organization. Your key is used only to call the Bookingmood API on your behalf; it is never shown to anyone.

## Example requests

- Who arrives at my properties this weekend?
- Which payments are still open and past their due date?
- Is the beach house free from 12 to 19 July for 4 guests, and at what price?
- Add a note to this booking: guests arrive late, key in the lockbox.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Bookingmood server only.

## Tools (25)

### Read only (17)

- `bookingmood_get_organization`: Get organization. The Bookingmood organization this API key belongs to: name, company, plan (tier, subscription type, expiry), languages, country, VAT number, custom domain and contact details. Payment-provider ids and secrets are not returned.
- `bookingmood_list_products`: List products (rentals). List the rentable products (apartments, rooms, boats, bikes...) with name, currency, timezone, rent period (daily/nightly), booking interaction, fee and deposit. Names and descriptions are objects keyed by language ('default', 'nl-NL', ...). Images are not returned.
- `bookingmood_get_product`: Get product. One product by id with its capacities (guest-group min/max limits) embedded. GET /products?id=eq.{id}&select=\*,capacities(\*).
- `bookingmood_list_bookings`: List bookings. List bookings, newest first: reference, method (request or book), currency, confirmed\_at (null = not confirmed yet), created\_at. A booking's dates and guests are on its calendar events (bookingmood\_list\_calendar\_events) and contacts. Filter by creation date, confirmation state or reference text. The guest access secret is never returned.
- `bookingmood_get_booking`: Get booking with details. One booking with everything attached: its calendar events (dates, product, status, occupancy, notes), line items, payments, invoices and the guest contacts linked to it. Five or six read requests. The guest contacts come from the booking-contact link table; if that lookup fails the reply says so instead of failing.
- `bookingmood_list_calendar_events`: List calendar events. List calendar events: bookings (type 'booking'), blocked periods and notes, with product\_id, booking\_id, start\_date, end\_date, status (TENTATIVE, CONFIRMED, CANCELLED), occupancy, title and notes. Use the date filters for arrivals/departures (e.g. start\_date\_from = start\_date\_to = today lists today's arrivals) or active\_on for who is in the property on a day. Ordered by start date.
- `bookingmood_check_availability`: Check availability. Availability calendar of up to 5 products: per product a list of intervals {start, end, status} with status available, tentative, unavailable, booked or reserved. One request per product.
- `bookingmood_search_products`: Search available products. Which products can be booked for a stay: for each product whether it matches the dates, guest numbers and options, its availability and a price range {min, max}. Read-only (a search; nothing is booked). occupancy maps a capacity-group id (from bookingmood\_get\_product capacities) to a number of guests.
- `bookingmood_list_contacts`: List contacts (guests). List contacts (guests and customers): name, email, phone, company, address, language, notes. Search by name, email or company (case-insensitive, contains). Newest first.
- `bookingmood_get_contact`: Get contact. One contact by id.
- `bookingmood_list_payments`: List payments. List payments (deposits, balances, offline payments): booking\_id, invoice\_id, amount and paid (integers; the API reference does not state the unit, normally the smallest currency unit), currency, due\_at, completed\_at (null = not paid), status, offline. Filter to unpaid payments, a booking or a due date. Ordered by due date, latest first.
- `bookingmood_list_invoices`: List invoices. List invoices: reference, booking\_id, attachment (a custom uploaded file URL, if any), created\_at. Filter by booking or creation date. Newest first.
- `bookingmood_list_line_items`: List line items. List invoice/booking line items: name (per language), amount and quantity (integers; the API reference does not state the unit), item\_type (rent, fee...), fee\_type (fee or deposit), booking\_id, event\_id, invoice\_id.
- `bookingmood_list_coupons`: List coupons. List discount coupons: code, description, definition, quota, scope (global, product, service, rent), stackable. Deleted coupons are left out.
- `bookingmood_list_services`: List services (extras and fees). List services: the extras, fees and form fields guests can add to a booking, with label, type, fee, deposit and description.
- `bookingmood_list_tasks`: List tasks. List housekeeping/operations tasks attached to calendar events: label, due\_at, completed\_at (null = open), schedule (manual, arrival, departure), calendar\_event\_id. Filter to open tasks or a due-date window. Earliest due first.
- `bookingmood_list_messages`: List guest messages. List the e-mails and SMS Bookingmood sent or scheduled to guests: subject, body, type (email or sms), status (sent, manually-scheduled, scheduled-around-arrival, scheduled-around-departure), send\_at, booking\_id. The rendered HTML is not returned. Latest first.

### Changes data (4)

- `bookingmood_update_event_notes`: Set calendar event notes. WRITE: replace the internal notes of ONE calendar event (the whole notes text is overwritten, so include the existing text if you want to keep it - read it first with bookingmood\_list\_calendar\_events). Notes are internal; no guest is notified.
- `bookingmood_set_event_status`: Set calendar event status (confirm / cancel). WRITE: change the status of ONE calendar event to CONFIRMED, TENTATIVE or CANCELLED. This changes what the calendar shows as available and can trigger Bookingmood's own automations for the booking (guest e-mails, tasks, payment reminders), so confirm with the user before cancelling or confirming.
- `bookingmood_create_contact`: Create contact. WRITE: create ONE new contact (guest/customer) in Bookingmood. Not idempotent: calling it twice creates two contacts, so search with bookingmood\_list\_contacts first. No message is sent to the contact.
- `bookingmood_update_contact`: Update contact. WRITE: change fields of ONE existing contact (only the fields you pass are changed; others stay). No message is sent to the contact.

### Your UsefulAPI plan (4)

- `bookingmood_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bookingmood_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bookingmood tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bookingmood_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bookingmood (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bookingmood_cancel_subscription`: Cancel the paid plan. Cancel every paid Bookingmood subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bookingmood\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bookingmood in Claude or ChatGPT?

See who arrives and who is staying. Check if a property is available and its price. Find open payments that are past due. Review open housekeeping tasks. Set a calendar event's status or replace its notes. Look up, add or update a guest contact. See [what you can do](https://usefulapi.io/bookingmood/#uses) for the details.

### Is this an official Bookingmood product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bookingmood. The server calls the Bookingmood API with your own Bookingmood access, so it sees only the data that your account can see.

### How do I connect Bookingmood to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bookingmood by UsefulAPI** and the URL `https://bookingmood.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bookingmood API key**. Then turn on **Bookingmood by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bookingmood https://bookingmood.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bookingmood/#connect).

### How do I connect Bookingmood to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bookingmood by UsefulAPI** and the URL `https://bookingmood.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bookingmood API key**. Then install **Bookingmood by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bookingmood MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bookingmood API key**. See [Before you connect](https://usefulapi.io/bookingmood/#setup) for where to find it.

### Do I put my Bookingmood key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bookingmood API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bookingmood credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bookingmood API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bookingmood.

### Can the AI change my Bookingmood data?

Yes, if you approve it. 4 of the 21 Bookingmood tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bookingmood_usage_status` is free). They do not change the limits of the Bookingmood API, which still apply. Each subscription covers this Bookingmood server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bookingmood_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bookingmood_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bookingmood_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bookingmood tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bookingmood_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bookingmood MCP server page](https://usefulapi.io/bookingmood/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
