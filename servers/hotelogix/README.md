# Hotelogix MCP server

> Read arrivals, departures, bookings, availability, guests, invoices and payments in Hotelogix. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hotelogix).

- Server URL: https://hotelogix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hotelogix/

## Connect Hotelogix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hotelogix by UsefulAPI, URL https://hotelogix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hotelogix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhotelogix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hotelogix https://hotelogix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hotelogix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hotelogix by UsefulAPI' https://hotelogix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hotelogix --url https://hotelogix.usefulapi.io/mcp`, then `codex mcp login hotelogix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hotelogix by UsefulAPI, URL https://hotelogix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hotelogix by UsefulAPI, URL https://hotelogix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hotelogix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Consumer key**, **Consumer secret**, **Hotel ID**, **Counter ID**, **Hotelogix user email** and **If the counter is closed**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The **consumer key and secret** are issued by Hotelogix: ask support@hotelogix.com for Frontdesk API access for your hotel (name and Hotel ID). Use a **dedicated Hotelogix user** for this connection: every tool call logs that user in (a session of the same user elsewhere is replaced), logs out again, and only opens the counter if you choose that below. Your credentials are used only to call the Hotelogix API on your behalf; they are never shown to anyone.

## Example requests

- Who is arriving at the hotel tomorrow, and which rooms are they in?
- How many rooms of each type are still available next weekend?
- Find the booking for guest Mueller in October and show its balance.
- List the payments received last week by payment type.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hotelogix server only.

## Tools (19)

### Read only (15)

- `hotelogix_get_hotel_data`: Get hotel data. The property's master data: name, currency, current night-audit date, and (on request) room types, rates/packages, seasons, guest salutations and ID document types. Use the room type and rate ids with the other tools. Frontdesk API gethoteldata.
- `hotelogix_get_house_status`: Get house status (availability by room type). Per day and room type: total rooms, bookings, out-of-order rooms (DNR), house use, rooms still available, and the unassigned and DNR rooms. A day-by-day availability and occupancy view. Frontdesk API gethousestatus.
- `hotelogix_list_bookings`: List bookings. Bookings in a date range, with guests, room stays, rates and status. search\_by picks what the range applies to: STAYDATE (check-in or check-out in the range), CREATIONDATE, MODIFICATIONDATE or CANCELATIONDATE. For the last two, pass from\_date and to\_date as 'yyyy-mm-dd HH:MM:SS'. Paged. Frontdesk API getbookings.
- `hotelogix_list_checkins`: List check-ins for a date. Bookings whose guests check in on a date (already checked in or due to arrive): arrivals list with rooms and guests. Paged. Frontdesk API getcheckins.
- `hotelogix_list_checkouts`: List check-outs for a date. Bookings whose guests check out on a date (already checked out or due to leave): departures list with rooms and guests. Paged. Frontdesk API getcheckouts.
- `hotelogix_get_booking`: Get booking by code. One booking (or the group it belongs to) by its reservation code, for example '20152564': dates, guests, room stays, rates, status, balance. Frontdesk API getbooking.
- `hotelogix_get_group`: Get group booking by code. A group booking and all its room bookings by group code, for example 'G 070571'. Frontdesk API getgroup.
- `hotelogix_search_bookings`: Search bookings. Find bookings in a date range by free text: guest name, phone, mobile, email, booking code or group code. Paged. Frontdesk API getbookingsearch.
- `hotelogix_get_guest`: Get guest profile. One guest profile by guest id (from a booking's guestStays/owner): name, contact data, nationality, ID document number, VIP/blacklist flags, addresses. Contains personal data. Uploaded files are not returned. Frontdesk API getguestdetail.
- `hotelogix_list_dnrs`: List out-of-order rooms (DNR) and house use. Rooms blocked as Do-Not-Rent (out of order) or for house use in a date range, with comments. Paged. Frontdesk API getdnrs.
- `hotelogix_list_invoices`: List invoices by date. Invoices (tax invoices, proforma, credit and debit notes) dated in a range, optionally filtered by open/closed status and type. Paged. Frontdesk API getinvoicesbydate.
- `hotelogix_get_booking_invoices`: List invoices of a booking. All invoices of one main booking (single or group) with their line items, by the booking's main id (the 'mainId' field of a booking). Frontdesk API getinvoices.
- `hotelogix_get_invoice`: Get invoice. One invoice by invoice id (the 'invoiceId' field, for example 'np1BSXOz4Q||'): owner, dates, line items, taxes, amount and paid. Frontdesk API getinvoice.
- `hotelogix_get_account_statement`: Get account statement of a booking. The folio transactions (room rent, POS purchases, charges, payments, taxes) of one main booking, by the booking's main id. Frontdesk API getaccountstatement.
- `hotelogix_list_payments`: List payments. Payments received in a date range, with amount, date, booking/group id and payment type (cash, card, ...). Paged. Frontdesk API getpayments.

### Your UsefulAPI plan (4)

- `hotelogix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hotelogix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hotelogix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hotelogix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hotelogix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hotelogix_cancel_subscription`: Cancel the paid plan. Cancel every paid Hotelogix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hotelogix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hotelogix in Claude or ChatGPT?

See today's arrivals and departures. Check availability by room type. Find a booking by guest name. Review a booking's folio. Review payments by type. Check out-of-order rooms. See [what you can do](https://usefulapi.io/hotelogix/#uses) for the details.

### Is this an official Hotelogix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hotelogix. The server calls the Hotelogix API with your own Hotelogix access, so it sees only the data that your account can see.

### How do I connect Hotelogix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hotelogix by UsefulAPI** and the URL `https://hotelogix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Consumer key**, **Consumer secret**, **Hotel ID**, **Counter ID**, **Hotelogix user email** and **If the counter is closed**. Then turn on **Hotelogix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hotelogix https://hotelogix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hotelogix/#connect).

### How do I connect Hotelogix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hotelogix by UsefulAPI** and the URL `https://hotelogix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Consumer key**, **Consumer secret**, **Hotel ID**, **Counter ID**, **Hotelogix user email** and **If the counter is closed**. Then install **Hotelogix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hotelogix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Consumer key**, **Consumer secret**, **Hotel ID**, **Counter ID**, **Hotelogix user email** and **If the counter is closed**. See [Before you connect](https://usefulapi.io/hotelogix/#setup) for where to find them.

### Do I put my Hotelogix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Consumer key**, **Consumer secret**, **Hotel ID**, **Counter ID**, **Hotelogix user email** and **If the counter is closed**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hotelogix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hotelogix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hotelogix.

### Can the AI change my Hotelogix data?

All 15 Hotelogix tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hotelogix_usage_status` is free). They do not change the limits of the Hotelogix API, which still apply. Each subscription covers this Hotelogix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hotelogix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hotelogix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hotelogix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hotelogix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hotelogix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hotelogix MCP server page](https://usefulapi.io/hotelogix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
