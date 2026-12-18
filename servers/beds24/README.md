# Beds24 MCP server

> Check bookings, quote stays, read guest messages and reviews, and update calendars in Beds24. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Beds24).

- Server URL: https://beds24.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/beds24/

## Connect Beds24 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Beds24 by UsefulAPI, URL https://beds24.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Beds24%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbeds24.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http beds24 https://beds24.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install beds24@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Beds24 by UsefulAPI' https://beds24.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add beds24 --url https://beds24.usefulapi.io/mcp`, then `codex mcp login beds24`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Beds24 by UsefulAPI, URL https://beds24.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Beds24 by UsefulAPI, URL https://beds24.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://beds24.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **What are you pasting?** and **Invite code or token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Beds24 → **Settings → Account → API** ([open](https://beds24.com/control3.php?pagetype=apiv2)): **Generate invite code**, tick the scopes you want (e.g. `bookings`, `bookings-personal`, `bookings-financial`, `inventory`, `properties`, `channels`, with write access where you want changes), and paste the code here straight away — invite codes are single-use and expire quickly. Leave the IP whitelist off: calls come from Cloudflare's network. Your credential is used only to call the Beds24 API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which bookings arrive this weekend, and which rooms are they in?
- Which rooms are free from July 5 to July 12 for two guests, and at what price?
- Show the latest unread guest messages from the past seven days.
- Show the properties and room types listed in my account.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Beds24 server only.

## Tools (23)

### Read only (14)

- `beds24_get_token_details`: Get token details. Check the configured Beds24 token: whether it is valid, its scopes, owner id, expiry, and whether it is restricted to one property. A cheap way to confirm setup and see which scopes are granted. Note Beds24 answers HTTP 200 with validToken=false for a bad token.
- `beds24_list_properties`: List properties. List the properties in the account with their address, currency, check-in times and room types (roomTypes). Optional flags include texts, pictures, offers, unit details and all rooms. Requires the properties scope.
- `beds24_list_bookings`: List bookings. Search bookings by arrival/departure date range, booking or modified time, property, room, channel, status, or a free-text search over guest name, email, booking id and API reference. With NO filters Beds24 returns only upcoming bookings. `filter` shortcuts: arrivals (arriving today), departures (departing today), new (created in the last 24h), current (in-house). Guest data needs the bookings-personal scope, invoice items bookings-financial.
- `beds24_get_booking`: Get a booking. Fetch one booking by id with its invoice items, info items and additional guests. Works for any status, including cancelled.
- `beds24_list_booking_messages`: List booking messages. Read the guest conversation on bookings — messages from guests, host replies, internal notes and system messages — across channels (Airbnb, Booking.com, Vrbo, direct). Filter by booking, property, room, read/unread, source and age.
- `beds24_list_booking_invoices`: List booking invoices. List invoices and their line items (charges and payments) for bookings. Requires the bookings-financial scope. Beds24 marks this endpoint Alpha.
- `beds24_get_room_offers`: Get room offers (quote). Quote a stay: bookable offers with total price and units available per room for given dates and guests. Use before creating a booking.
- `beds24_get_room_availability`: Get room availability. Per-date availability (true/false) for rooms over a range of nights. endDate is the LAST NIGHT (the day before check-out).
- `beds24_get_unit_bookings`: Get unit bookings (occupancy grid). Which units of each room type are booked on each date — an occupancy grid keyed by date. endDate is the last night. Beds24 marks this endpoint Beta.
- `beds24_get_room_calendar`: Get room calendar. Per-day calendar values for rooms: units available, min/max stay, multiplier, override (blackout, no check-in, ...) and the price slots price1..price16, as date ranges. Choose fields with the include flags; if none are set this tool asks for numAvail, minStay, maxStay, override and prices.
- `beds24_list_fixed_prices`: List fixed prices. List fixed price rules (seasonal rates): date span, min/max nights, per-room and per-person prices, discounts, allowed arrival days and channel export.
- `beds24_list_booking_com_reviews`: List Booking.com reviews. Guest reviews from Booking.com for one property, made on or after a date: scores, content, reviewer and any reply. At most 100 per call. Beds24 marks this endpoint Alpha.
- `beds24_list_airbnb_reviews`: List Airbnb reviews. Guest reviews from Airbnb for one room: overall and category ratings, public review, private feedback and the host response. At most 100 per call. Beds24 marks this endpoint Beta.
- `beds24_get_channel_settings`: Get channel settings. Read the channel settings of one property: Airbnb, Vrbo and iCal import/export options, such as price multipliers. Filter by room or channel. Requires the channels scope. Beds24 marks this endpoint Alpha.

### Changes data (5)

- `beds24_create_booking`: Create a booking. Create a new booking in a room for given dates and guest details. It immediately blocks inventory and is synced to connected channels. Set checkAvailability=true to refuse the booking if the room is not free, and notifyGuest / notifyHost to send confirmation emails. Undo by setting status cancelled with beds24\_update\_booking. Requires a token with bookings write access.
- `beds24_update_booking`: Update a booking. Change an existing booking: dates, room/unit, guest counts, guest details, notes, flag, price, or status (e.g. confirmed, or cancelled to cancel — reversible by setting it back). Only the fields you pass change. Optionally add info items (code/text pairs). Changes sync to channels where allowed. Beds24: POST /bookings with the booking id.
- `beds24_send_booking_message`: Send a booking message. Send a message on a booking's conversation. With source host (default) it is delivered to the GUEST through their channel (Airbnb, Booking.com, Vrbo, email) and cannot be unsent; with source internalNote it is a private host note.
- `beds24_mark_messages_read`: Mark messages read. Mark one or more booking messages as read (or unread with read=false). Beds24: POST /bookings/messages with \[{ id, read }\].
- `beds24_update_room_calendar`: Update room calendar. Set per-day calendar values for ONE room over a date range: units available (numAvail), minStay, maxStay, multiplier, override (none, blackout, exception, noCheckIn, noCheckOut, noCheckInOrCheckOut) and price slots price1..price16. Set a price to null to remove it. These values sync to channels. Read the current values first with beds24\_get\_room\_calendar so you can restore them.

### Your UsefulAPI plan (4)

- `beds24_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `beds24_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Beds24 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `beds24_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Beds24 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `beds24_cancel_subscription`: Cancel the paid plan. Cancel every paid Beds24 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run beds24\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Beds24 in Claude or ChatGPT?

See which bookings arrive or leave today. Quote a stay for given dates and guests. Read guest messages and reviews. Create or change a booking. Send a guest message, add a note or mark messages read. See [what you can do](https://usefulapi.io/beds24/#uses) for the details.

### Is this an official Beds24 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Beds24. The server calls the Beds24 API with your own Beds24 access, so it sees only the data that your account can see.

### How do I connect Beds24 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Beds24 by UsefulAPI** and the URL `https://beds24.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **What are you pasting?** and **Invite code or token**. Then turn on **Beds24 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http beds24 https://beds24.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/beds24/#connect).

### How do I connect Beds24 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Beds24 by UsefulAPI** and the URL `https://beds24.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **What are you pasting?** and **Invite code or token**. Then install **Beds24 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Beds24 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **What are you pasting?** and **Invite code or token**. See [Before you connect](https://usefulapi.io/beds24/#setup) for where to find them.

### Do I put my Beds24 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **What are you pasting?** and **Invite code or token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Beds24 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Beds24 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Beds24.

### Can the AI change my Beds24 data?

Yes, if you approve it. 5 of the 19 Beds24 tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`beds24_usage_status` is free). They do not change the limits of the Beds24 API, which still apply. Each subscription covers this Beds24 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `beds24_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `beds24_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `beds24_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Beds24 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `beds24_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Beds24 MCP server page](https://usefulapi.io/beds24/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
