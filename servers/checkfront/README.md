# Checkfront MCP server

> Check Checkfront availability and rates, and manage booking sessions, bookings, customers and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Checkfront).

- Server URL: https://checkfront.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/checkfront/

## Connect Checkfront to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Checkfront by UsefulAPI, URL https://checkfront.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Checkfront%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcheckfront.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http checkfront https://checkfront.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install checkfront@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Checkfront by UsefulAPI' https://checkfront.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add checkfront --url https://checkfront.usefulapi.io/mcp`, then `codex mcp login checkfront`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Checkfront by UsefulAPI, URL https://checkfront.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Checkfront by UsefulAPI, URL https://checkfront.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://checkfront.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Checkfront host**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Host:** the address you sign in to Checkfront at — `your-company`, `your-company.checkfront.com`, or a migrated `…bookingplatform.app` host. **API key + secret:** in Checkfront go to **Manage → Developer → API**, create a new application with the **Token** authentication type, and copy its API key and API secret. API access needs a paid Checkfront plan. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which tours have availability next Saturday?
- List the bookings for this weekend and who made them.
- Look up the customer with the email jane.smith@example.com and her bookings.
- Check in the guest on booking ABC-1234 as arrived.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Checkfront server only.

## Tools (24)

### Read only (14)

- `checkfront_get_company`: Get company settings. Fetch the connected Checkfront account's company configuration — name, URL, plan, currency, timezone, locale and date/time formats. A cheap way to confirm the host and credentials work.
- `checkfront_list_categories`: List item categories. List the inventory categories (e.g. Tours, Rentals, Accommodations) with their ids, names, display order and item counts.
- `checkfront_list_items`: List inventory items (optionally with availability and rates). List the enabled inventory items (tours, activities, rentals, rooms). With NO dates this is the plain catalogue. Pass start\_date (and end\_date / param quantities) to get a RATED response: per-item availability, pricing and a SLIP token — the SLIP is what checkfront\_add\_to\_booking\_session needs to book the item.
- `checkfront_get_item`: Get an item (optionally with availability and rates). Fetch one inventory item's details. Pass start\_date / end\_date and param quantities (e.g. {"adults": 2}) for a RATED response with availability (rate.status, rate.available), the price breakdown and the SLIP used to book it. For parent/child grouped items, rate the CHILD item.
- `checkfront_get_availability_calendar`: Get an availability calendar. Day-by-day available inventory over a date range — for one item (item\_ids with a single id), several items, or a whole category. Use it to answer 'which days next month still have space?'.
- `checkfront_list_bookings`: List bookings. List bookings, newest filters first — by status, customer, dates, item or partner. Each row has the booking code, status, totals (total, tax\_total, paid\_total), customer name/email, summary and date\_desc. Paged (default 100/page); the response's request.pages tells you how many pages exist.
- `checkfront_get_booking`: Get a booking. Fetch extended information on one booking — status, dates, customer, form fields, line items and totals.
- `checkfront_list_booking_notes`: List booking notes. List the notes left on bookings across the account (default: the past 30 days), each with its booking code, author account id (0 = customer), date, body and whether it is private.
- `checkfront_get_booking_form`: Get the booking form fields. Fetch the customer-details form for a booking (booking\_form\_ui): every field id (customer\_name, customer\_email, …), its label, type and whether it is required. Call this before checkfront\_create\_booking to know which `form` fields to send.
- `checkfront_get_booking_session`: Get a booking session (cart). Read a booking session — the in-progress 'cart' — with its line items (keyed by line\_id), dates, sub\_total, tax, total and amount due.
- `checkfront_search_customers`: Search customers. Look up customers by exact email, full name or phone number (exact matches; non-unique fields such as name can return several). Results are in the `customers` object.
- `checkfront_get_customer`: Get a customer. Fetch one customer's contact details and their bookings (codes with created dates).
- `checkfront_list_events`: List events (seasons, specials, closures, discounts). List the date-based events that change price or availability — seasonal rates (SE), specials (SP), discounts (DC), closures (status U) — with their dates, recurrence, pricing rule and the items/categories they apply to.
- `checkfront_list_staff_accounts`: List staff accounts. List the staff (and partner) accounts on the Checkfront account — ids, names, emails, login ids and whether enabled. The account\_id is what CHECKFRONT\_ON\_BEHALF takes.

### Changes data (6)

- `checkfront_add_to_booking_session`: Add items to a booking session (cart). Start or modify a booking session: add one or more SLIPs (from a rated checkfront\_get\_item / checkfront\_list\_items call), replace a line with a new SLIP (line\_id + slip), or alter lines (quantity, 'remove', 'optin'/'optout' for package add-ons). Holds the inventory while the session is open; NOTHING is booked until checkfront\_create\_booking. Returns the session\_id to reuse.
- `checkfront_end_booking_session`: End or clear a booking session. Abandon a booking session: 'clear' empties its items, 'end' closes it. Releases the inventory it was holding; no booking is affected.
- `checkfront_create_booking`: Create a booking. Commit a booking: from a session\_id (built with checkfront\_add\_to\_booking\_session) or directly from SLIPs, plus the customer form fields (see checkfront\_get\_booking\_form for which are required — typically customer\_name and customer\_email). Creates a real reservation that consumes inventory and may notify the customer; change it later with checkfront\_update\_booking\_status. Returns the new booking's ids and any invoice/payment URL.
- `checkfront_update_booking_status`: Change a booking's status. Set a booking's status — e.g. confirm a pending booking (PAID/PART), put it on HOLD or WAIT(list), or cancel it (VOID/STOP). Reversible: set it back to the previous status the same way. Does NOT record a payment. Optionally triggers the account's customer notifications.
- `checkfront_add_booking_note`: Add a note to a booking. Add a note to a booking, logged under the staff account the API acts on behalf of.
- `checkfront_check_in_booking`: Check a booking in or out. Mark a guest as arrived (check in) or departed (check out). Checkfront adds a note under the acting account. VOID and cancelled bookings cannot be checked in or out.

### Your UsefulAPI plan (4)

- `checkfront_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `checkfront_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Checkfront tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `checkfront_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Checkfront (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `checkfront_cancel_subscription`: Cancel the paid plan. Cancel every paid Checkfront subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run checkfront\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Checkfront in Claude or ChatGPT?

Check availability and rates for a date. List the bookings for a period. Look up a customer and their bookings. Create a booking for a customer. Check in a guest or change a booking status. Read booking notes or add one. See [what you can do](https://usefulapi.io/checkfront/#uses) for the details.

### Is this an official Checkfront product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Checkfront. The server calls the Checkfront API with your own Checkfront access, so it sees only the data that your account can see.

### How do I connect Checkfront to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Checkfront by UsefulAPI** and the URL `https://checkfront.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Checkfront host**, **API key** and **API secret**. Then turn on **Checkfront by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http checkfront https://checkfront.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/checkfront/#connect).

### How do I connect Checkfront to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Checkfront by UsefulAPI** and the URL `https://checkfront.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Checkfront host**, **API key** and **API secret**. Then install **Checkfront by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Checkfront MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Checkfront host**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/checkfront/#setup) for where to find them.

### Do I put my Checkfront key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Checkfront host**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Checkfront credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Checkfront API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Checkfront.

### Can the AI change my Checkfront data?

Yes, if you approve it. 6 of the 20 Checkfront tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`checkfront_usage_status` is free). They do not change the limits of the Checkfront API, which still apply. Each subscription covers this Checkfront server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `checkfront_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `checkfront_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `checkfront_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Checkfront tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `checkfront_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Checkfront MCP server page](https://usefulapi.io/checkfront/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
