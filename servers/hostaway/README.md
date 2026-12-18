# Hostaway MCP server

> Manage Hostaway listings, reservations, calendar, guest messages, reviews and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hostaway).

- Server URL: https://hostaway.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hostaway/

## Connect Hostaway to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hostaway by UsefulAPI, URL https://hostaway.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hostaway%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhostaway.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hostaway https://hostaway.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hostaway@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hostaway by UsefulAPI' https://hostaway.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hostaway --url https://hostaway.usefulapi.io/mcp`, then `codex mcp login hostaway`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hostaway by UsefulAPI, URL https://hostaway.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hostaway by UsefulAPI, URL https://hostaway.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hostaway.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostaway Account ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Hostaway dashboard → **Settings → Hostaway API**: your numeric Account ID is shown there, and you can create an API key. Connecting takes a couple of seconds while we check the pair with Hostaway. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which guests check in over the next 7 days, and at which properties?
- Show me the latest guest reviews and their ratings across my listings.
- What would a 5-night stay for 2 guests at my beach house cost starting June 12?
- Create a cleaning task for the lake cabin on the day after checkout.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hostaway server only.

## Tools (32)

### Read only (19)

- `hostaway_list_users`: List account team members. List the connected Hostaway account's users/team members with their ids, names, user-group names (roles) and job titles (positions), when supplied by Hostaway. Set includeEmails=true only when email addresses are needed; emails are omitted by default. Use an API key authorized to view the account's staff directory: Hostaway enforces the key's resource access, and an access denial is returned as an error. Read-only: does not change users, roles or permissions. Verification codes and unrelated user fields are never returned. Hostaway: GET /v1/users (no documented pagination filters).
- `hostaway_list_custom_fields`: List custom fields. List the account's custom field definitions: id, name, varName, type (text, textarea, number, dropdown), objectType and possibleValues for dropdowns. Use the id as customFieldId in hostaway\_update\_reservation (reservation fields only). Omit objectType for all three types. A field must exist in the Hostaway dashboard first. Returns 100 per page by default (limit, offset). Read-only.
- `hostaway_list_listings`: List listings. List the account's properties (listings) with name, address, capacity, rooms, base price, fees and check-in times (summary rows by default; view "full" returns Hostaway's whole records, 20-50k characters each, so use a small limit with it). Filter by name, city, country, property type, availability for a date range and guest count, or active/archived status. Returns 10 listings per page by default; use limit (max 500) and offset to get more. includeResources (amenities, bed types, images) needs view "full". For one listing's descriptions, access info, amenities and images use hostaway\_get\_listing with includeResources true.
- `hostaway_get_listing`: Get one listing. Fetch a single listing by id — full details including description, house rules, amenities, fees, taxes, cancellation policy and access info (door code, wifi). Hostaway sends photos only with includeResources; this tool then leaves them out (listingImagesCount and a note) unless images is true.
- `hostaway_list_reservations`: List reservations. List reservations across all channels (Airbnb, Vrbo, Booking.com, direct…) with guest, dates, status, price and channel. Filter by listing, channel, arrival/departure window, guest name or email, unread messages, and more. Default order is newest first; for large accounts page with afterId (the id of the last reservation on the previous page). Returns at most 10 reservations per page (limit 1-10, default 10): reservation records are large. Channel ids: 2000 direct, 2018 airbnbOfficial, 2002 homeaway/Vrbo, 2005 bookingcom, 2007 expedia, 2013 bookingengine, 2019 marriott, 2020 partner, 2022 google.
- `hostaway_get_reservation`: Get one reservation. Fetch a single reservation by its Hostaway id — guest contact details, dates, guest counts, price breakdown, payment state, door code, notes, channel and cancellation policy.
- `hostaway_get_reservation_logs`: Get reservation change history. The audit trail for one reservation: every field change with previous and new value, when, and by which user (most recent first). Useful for 'who changed these dates / this price?'.
- `hostaway_get_calendar`: Get listing calendar. Day-by-day availability and pricing for one listing over a date range: status (available, blocked, reserved, pending), nightly price, min/max stay, closed-to-arrival/departure and notes. Set includeResources to see the reservations occupying each day. Hostaway returns the whole range at once, so this tool pages the days: 25 per page by default (limit max 100, offset). The response adds total, returned and next\_offset (null on the last page).
- `hostaway_occupancy_report`: Occupancy and revenue report. Occupancy, ADR and RevPAR per listing, month or listing and month, computed here in ONE call from the reservations and listing calendars for \[from, to\]: nights in the period, blocked (owner stays and host-blocked calendar days), available, booked, occupancy %, stays, revenue, ADR (revenue per booked night) and RevPAR (revenue per available night), plus revenue per channel. Stays are reservations with status new or modified; a stay that crosses the period counts only its nights inside it, with its share of the price. Revenue basis room (default: totalPrice minus cleaningFee and taxAmount) or total. One currency per report: a stay in another currency books its nights but adds no money. Only active listings count (or the given listing\_ids, archived ones too). Listings with the most revenue first; months in date order. Reads at most 5,000 reservations, 1,000 listings and 100 calendars; complete is false when there were more. Hostaway: GET /v1/listings, GET /v1/reservations, GET /v1/listings/{id}/calendar. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `hostaway_calculate_price`: Quote a stay. Calculate what a stay at a listing would cost — total price plus the component breakdown (base rate, cleaning fee, taxes, discounts). A calculation only: nothing is booked or held. Hostaway: POST /v1/listings/{listingId}/calendar/priceDetails (version 2).
- `hostaway_list_conversations`: List guest conversations. List guest conversations (the unified inbox across channels), each with its latest message and linked reservation. Filter to one reservation. Returns 10 conversations per page by default (limit, offset).
- `hostaway_list_conversation_messages`: Read a conversation. The messages in one guest conversation — body, direction (isIncoming), channel/email/SMS type, send status and timestamps. By default only sent messages; set includeScheduledMessages to also see scheduled, paused or failed ones. Returns 10 messages per page by default (limit, offset).
- `hostaway_list_message_templates`: List message templates. List the saved guest-message templates: name, description, message text with {{placeholders}}, and the listing, channel and template group each one belongs to. Use it to audit template wording, for example to find the templates that hold check-in instructions or door codes. With reservationId, Hostaway fills the placeholders with that reservation's data (the result then holds guest data). Read-only. The Hostaway Public API has no endpoint for message automations: their triggers, conditions (such as payment status) and schedules cannot be read or changed here, only in the Hostaway dashboard. To see the messages already scheduled for a guest, use hostaway\_list\_conversation\_messages with includeScheduledMessages. Channel ids: 2000 direct, 2018 airbnbOfficial, 2002 homeaway/Vrbo, 2005 bookingcom, 2007 expedia, 2013 bookingengine, 2019 marriott, 2020 partner, 2022 google.
- `hostaway_get_message_template`: Get one message template. One saved guest-message template by id. Without reservationId the message text keeps its {{placeholders}}; with reservationId Hostaway returns the text as that guest would get it (the result then holds guest data). Read-only; message automations are not in the Hostaway Public API.
- `hostaway_list_reviews`: List reviews. List guest-to-host and host-to-guest reviews with rating (0-10), public review, private feedback and the host's reply. Filter by listings, reservation, type, status, rating range, dates, guest name, or whether the host has replied. Returns 25 reviews per page by default (limit, offset).
- `hostaway_list_tasks`: List tasks. List operational tasks (cleaning, maintenance, check-in/out) with assignee, status, time window and cost. Filter by reservation, status, text match, channel, or start/deadline windows.
- `hostaway_list_expenses`: List expenses and extras. List expenses (negative amounts) and extras (positive amounts) recorded against listings and reservations, with date, concept, categories and the owner statements they appear on.
- `hostaway_list_owner_statements`: List owner statements. List the account's owner statements (id and name).
- `hostaway_get_owner_statement`: Get one owner statement. Fetch one owner statement — the filter it was generated with (listings, date range), summary and per-reservation financial data, grand totals, expenses, and owner / property-manager details.

### Changes data (9)

- `hostaway_create_reservation`: Create a reservation. Create a new reservation on a listing (it blocks the calendar and syncs to connected channels). Only channelId 2000 (direct, the default), 2002 (homeaway) or 2020 (partner) are accepted. To price it correctly, call hostaway\_calculate\_price first and pass its total as totalPrice. Overbooking protection is always left on.
- `hostaway_update_reservation`: Update a reservation. Change fields on an existing reservation — guest details and counts, dates, check-in/out hours, door code, host note or comment, or custom field values (customFieldValues: customFieldId and value; ids from hostaway\_list\_custom\_fields). Other custom fields keep their values. Send only the fields to change. The listing cannot be changed, and this tool never cancels or reprices a booking. Date changes on channel bookings may be overwritten by the channel. Hostaway: PUT /v1/reservations/{reservationId} (preceded by a GET when customFieldValues is sent).
- `hostaway_update_calendar`: Update listing calendar. Change availability and/or pricing for a date range on one listing, pushed to every connected channel: block (isAvailable=false) or open days, set the nightly price, min/max stay, closed-to-arrival/departure, or a note. For multi-unit listings set desiredUnitsToSell instead of isAvailable (0 blocks).
- `hostaway_bulk_update_calendar`: Update many listing calendars. Apply the same calendar change to 2-20 listings for one date range in one call (a Pro+ action): block or open days, set the nightly price, min/max stay, closed-to-arrival/departure, or a note. Hostaway pushes it to every connected channel. For one listing use hostaway\_update\_calendar. The reply lists the listings changed, refused and not attempted. Hostaway: PUT /v1/listings/{listingId}/calendar per listing. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).
- `hostaway_update_listing`: Update listing details. Preview then change text and settings fields of one listing: house rules, max pets, the Airbnb pet fee, property license number/type/dates, the main description and the channel descriptions (Airbnb summary/space/access/interaction/neighborhood/transit/notes, Vrbo headline/description, Booking.com description). The first call (no confirm) only reads and returns current vs new values, the channel export status and a fingerprint; call again with confirm: true and that fingerprint to save. Sends only the changed fields (never amenities, bed types or photos), then reads the listing back and reports per field whether Hostaway stored it, plus each channel's export status. Saved channel fields sync to connected channels. A field cannot be cleared (Hostaway keeps the value for null). For the general listing pet fee, use hostaway\_update\_listing\_pet\_fee.
- `hostaway_update_listing_pet_fee`: Update general listing pet fee. Preview and update the amount of an existing general pet fee in one listing's Hostaway fee settings. Preview shows the current amount, flat or percent type, other fee settings and the fee ID. If there are multiple pet fees, specify which fee ID to change. Call again with the fee ID, confirm: true and the preview fingerprint to save, then check the read-back result. Use hostaway\_update\_listing for the Airbnb-specific pet fee.
- `hostaway_send_message`: Send a guest message. Send a message to the guest in a conversation — it is delivered immediately and cannot be recalled. Delivered by email by default, or via the booking channel, SMS or WhatsApp. Attachments are not supported. Rate-limited by Hostaway to 30 messages per minute.
- `hostaway_create_task`: Create a task. Create an operational task — e.g. a cleaning after a checkout or a maintenance job — optionally tied to a listing and reservation, assigned to a user, with a time window, category and cost.
- `hostaway_update_task`: Update a task. Update a task — change its status (e.g. completed), reassign it, move its window, or add a resolution note. Send only the fields to change.

### Your UsefulAPI plan (4)

- `hostaway_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hostaway_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hostaway tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hostaway_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hostaway (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hostaway_cancel_subscription`: Cancel the paid plan. Cancel every paid Hostaway subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hostaway\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hostaway in Claude or ChatGPT?

List upcoming check-ins and the properties they are at. Quote a stay and check calendar availability. Review guest reviews and read guest messages. Find out who changed a reservation. Create a reservation, or block or price calendar days. Create or update a task, or message a guest. See [what you can do](https://usefulapi.io/hostaway/#uses) for the details.

### Is this an official Hostaway product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hostaway. The server calls the Hostaway API with your own Hostaway access, so it sees only the data that your account can see.

### How do I connect Hostaway to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hostaway by UsefulAPI** and the URL `https://hostaway.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hostaway Account ID** and **API key**. Then turn on **Hostaway by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hostaway https://hostaway.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hostaway/#connect).

### How do I connect Hostaway to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hostaway by UsefulAPI** and the URL `https://hostaway.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hostaway Account ID** and **API key**. Then install **Hostaway by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hostaway MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hostaway Account ID** and **API key**. See [Before you connect](https://usefulapi.io/hostaway/#setup) for where to find them.

### Do I put my Hostaway key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostaway Account ID** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hostaway credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hostaway API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hostaway.

### Can the AI change my Hostaway data?

Yes, if you approve it. 9 of the 28 Hostaway tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hostaway_usage_status` is free). They do not change the limits of the Hostaway API, which still apply. Each subscription covers this Hostaway server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hostaway_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hostaway_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hostaway_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hostaway tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hostaway_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hostaway MCP server page](https://usefulapi.io/hostaway/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
