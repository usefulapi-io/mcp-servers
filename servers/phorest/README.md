# Phorest MCP server

> Read clients, appointments and products; book, cancel and create clients or vouchers in Phorest. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Phorest).

- Server URL: https://phorest.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/phorest/

## Connect Phorest to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Phorest by UsefulAPI, URL https://phorest.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Phorest%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fphorest.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http phorest https://phorest.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install phorest@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Phorest by UsefulAPI' https://phorest.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add phorest --url https://phorest.usefulapi.io/mcp`, then `codex mcp login phorest`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Phorest by UsefulAPI, URL https://phorest.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Phorest by UsefulAPI, URL https://phorest.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://phorest.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username**, **API password**, **Business id** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Phorest does not show these in the app: request API access from [Phorest Support](https://support.phorest.com/hc/en-us/requests/new?ticket_form_id=360000928660) (include your Phorest account number, from an email address that belongs to your business) and they send you an API **username** (like global/you@example.com), a **password** and your **business id**. Pick the region your salon is in. The connection acts with that API user's access to your live salon data, so bookings, client changes and vouchers it makes are real. Your credentials are used only to call the Phorest API on your behalf; they are never shown to anyone.

## Example requests

- What appointments does the salon have tomorrow, and with which stylist?
- Find the next free slot this week for a cut and blow-dry with Sam.
- Look up the client with mobile number 087 123 4567 and show her last visits.
- Which retail products are low on stock at our main branch?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Phorest server only.

## Tools (26)

### Read only (15)

- `phorest_list_branches`: List branches. List the salon locations (branches) of the connected Phorest business: branchId, name, time zone, address, currency. Most other tools need a branch\_id from here. Optionally only the branches that offer one service.
- `phorest_list_staff`: List staff. List the staff members of one branch: staffId, name, role (staff category), contact details, whether hidden from online booking, and the services they are not qualified for. Tax and payroll numbers are never returned.
- `phorest_list_services`: List services. List the services a branch offers (haircut, colour, massage...): serviceId, name, price, duration in minutes, category, online-booking flags and staff/room restrictions. Use the serviceId for availability and booking.
- `phorest_list_service_categories`: List service categories. List a branch's service categories (Hair, Nails, Beauty...).
- `phorest_list_clients`: List or search clients. Search the business's clients (business-wide, not per branch). Filter by email, mobile number, first name, last name, external id or update time. Names match exactly; end with \* for a prefix match (Jo\* finds John and Joe). Returns contact details, consent flags, visit dates, loyalty and credit balance.
- `phorest_get_client`: Get client. One client by id: contact details, notes, consent flags, first/last visit, loyalty card, credit account.
- `phorest_get_client_service_history`: Get client service history. A client's past visits: date, branch, booking id, notes and the services done (staff, duration, fees, cancellation / check-in flags).
- `phorest_list_appointments`: List appointments. List one branch's appointments in a date range (at most about one month per call, both dates required): client, staff, service, start/end time (UTC), price, state and booking id. Filter by staff, client, room or machine; canceled appointments are left out unless asked for.
- `phorest_get_appointment`: Get appointment. One appointment by id: client, staff, service, times (UTC), price, state, confirmation, deposit and notes.
- `phorest_check_availability`: Find available appointment times. Find free appointment slots at one branch for the chosen services within a time window (ISO 8601 UTC). Optionally pin a staff member per service. Each slot lists the staff, room and times to use; pass them to phorest\_create\_booking. Read-only: nothing is booked.
- `phorest_list_products`: List products. List a branch's retail and professional products: name, brand, category, price, barcode, stock quantity and reorder levels. Search by name or barcode, or only low-stock / out-of-stock items.
- `phorest_list_vouchers`: List vouchers. List gift vouchers (business-wide): serial number, issue and expiry date, original and remaining balance, owner client. Filter by client or serial number; used-up vouchers are left out unless asked for.
- `phorest_get_voucher`: Get voucher. One voucher by id, with its remaining balance.
- `phorest_list_reviews`: List reviews. List client reviews of one branch: rating, text, review and visit date, client and staff names. Filter by client id, client name, staff name or review date.
- `phorest_list_leads`: List leads. List a branch's leads (enquiries not yet clients): name, contact details, status (NEW\_LEAD, CONTACT\_MADE, INTERESTED, CONVERTED, LOST...), source and last activity.

### Changes data (7)

- `phorest_create_client`: Create client. WRITE: add a new client card to the salon's live Phorest client list. Needs first and last name. Marketing and reminder consent flags stay off unless you set them: only set them true when the client has agreed. Search first (phorest\_list\_clients) to avoid duplicates.
- `phorest_update_client`: Update client. WRITE: change fields of an existing client. Only the fields you pass change: the current record is read first and everything else is sent back unchanged (Phorest's update replaces the whole card). Changing a consent flag changes whether the salon may message the client: only do it on the client's instruction.
- `phorest_create_booking`: Create booking. WRITE: book appointments for a client in the salon's LIVE calendar. Use slots from phorest\_check\_availability (staff, room, times in UTC). status ACTIVE confirms the booking; RESERVED holds it without confirming. The salon's normal appointment confirmation and reminder messages to the client may be sent. A clash (staff double-booked, not working, unqualified) is refused with a Phorest error code.
- `phorest_cancel_appointments`: Cancel appointments. WRITE: cancel one or more appointments by id in the salon's live calendar. The slot is released and the salon's normal cancellation handling applies (the client may be notified). Confirm the appointment with the user first (phorest\_get\_appointment).
- `phorest_cancel_booking`: Cancel booking. WRITE: cancel a whole activated booking (all its appointments) by booking id. The salon's normal cancellation handling applies (the client may be notified). Confirm with the user first.
- `phorest_add_booking_note`: Add booking note. WRITE: add a note to a booking (visible to the salon team on the booking). Adds, does not replace.
- `phorest_create_voucher`: Create voucher. WRITE, ISSUES SPENDABLE CREDIT: create a gift voucher worth original\_balance that the holder can redeem at the salon till. The amount is real money value in the salon's books. Only create one when the user explicitly asks for it and names the amount, branch and expiry.

### Your UsefulAPI plan (4)

- `phorest_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `phorest_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Phorest tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `phorest_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Phorest (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `phorest_cancel_subscription`: Cancel the paid plan. Cancel every paid Phorest subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run phorest\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Phorest in Claude or ChatGPT?

Review the appointment book for a day. Find the next open time for a service. Book a client into an open slot. Look up one client and past visits. Check which products are low on stock. Cancel an appointment after the user confirms. See [what you can do](https://usefulapi.io/phorest/#uses) for the details.

### Is this an official Phorest product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Phorest. The server calls the Phorest API with your own Phorest access, so it sees only the data that your account can see.

### How do I connect Phorest to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Phorest by UsefulAPI** and the URL `https://phorest.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API username**, **API password**, **Business id** and **Region**. Then turn on **Phorest by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http phorest https://phorest.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/phorest/#connect).

### How do I connect Phorest to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Phorest by UsefulAPI** and the URL `https://phorest.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API username**, **API password**, **Business id** and **Region**. Then install **Phorest by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Phorest MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API username**, **API password**, **Business id** and **Region**. See [Before you connect](https://usefulapi.io/phorest/#setup) for where to find them.

### Do I put my Phorest key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API username**, **API password**, **Business id** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Phorest credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Phorest API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Phorest.

### Can the AI change my Phorest data?

Yes, if you approve it. 7 of the 22 Phorest tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`phorest_usage_status` is free). They do not change the limits of the Phorest API, which still apply. Each subscription covers this Phorest server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `phorest_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `phorest_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `phorest_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Phorest tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `phorest_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Phorest MCP server page](https://usefulapi.io/phorest/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
