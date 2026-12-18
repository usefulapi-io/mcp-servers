# HotelRunner MCP server

> Read HotelRunner reservations, rooms, channels; update availability and prices; confirm or cancel. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HotelRunner).

- Server URL: https://hotelrunner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hotelrunner/

## Connect HotelRunner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HotelRunner by UsefulAPI, URL https://hotelrunner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HotelRunner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhotelrunner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hotelrunner https://hotelrunner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hotelrunner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HotelRunner by UsefulAPI' https://hotelrunner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hotelrunner --url https://hotelrunner.usefulapi.io/mcp`, then `codex mcp login hotelrunner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HotelRunner by UsefulAPI, URL https://hotelrunner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HotelRunner by UsefulAPI, URL https://hotelrunner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hotelrunner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HR_ID (property id)** and **TOKEN**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the HotelRunner property panel open **My Property** and create an app key (HotelRunner Apps); the page shows the **HR_ID** (your property id) and the **TOKEN**. HotelRunner limits each property to 250 API requests a day and 5 a minute, so ask for what you need rather than browsing. Your credentials are used only to call the HotelRunner API on your behalf; they are never shown to anyone.

## Example requests

- Which reservations came in over the last 7 days, and from which channels?
- Show reservation R377873409 with its payments and guest note.
- Close the Standard Room for sale on 24-26 December.
- Set the price of Family Room to 140 for every weekend in November.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HotelRunner server only.

## Tools (12)

### Read only (6)

- `hotelrunner_list_rooms`: List rooms and rates. List the property's room types and rates with their inv\_code and rate\_code, capacity, pricing type, sales currency, connected channel codes and whether availability, restrictions and prices can be updated through the API. Use the inv\_code with hotelrunner\_update\_room\_calendar. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_list_reservations`: List reservations. List reservations of the property (new, modified, canceled), newest data first as HotelRunner returns them, 1-50 per page. By default ALL reservations created in the window are returned (this tool sets undelivered=false, so reading does not depend on a PMS having fetched them). from\_date is the creation date (HotelRunner keeps at most 30 days back; default 10 days); from\_last\_update\_date finds reservations changed since a date. detail 'summary' (default) gives guest, dates, rooms, totals, payment state and contact; 'full' returns the whole vendor record including billing address, national id, daily prices and extras. Reply: items, count, page, pages, next\_page. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_get_reservation`: Get reservation. One reservation by its HotelRunner code (hr\_number, e.g. R377873409) or the sales channel's own reservation code, with the full vendor record (rooms, daily prices, extras, payments, guest and billing details, next\_states). If the reservation is older than HotelRunner's lookup window, pass from\_date. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_list_channels`: List sales channels. All sales channels HotelRunner supports (name and code, e.g. bookingcom, expedia, hrs, online). The code is what hotelrunner\_update\_room\_calendar takes in channel\_codes. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_list_connected_channels`: List connected channels. The channels this property is connected to, each with counts of calendar update processes in progress, succeeded and failed. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_get_transaction_details`: Get calendar update status. Per-channel status of a calendar update: pass the transaction\_id returned by hotelrunner\_update\_room\_calendar. Shows succeeded / failed / in-progress counts and each channel's state and error message. Counts as one of the property's 250 requests per day (5 per minute).

### Changes data (2)

- `hotelrunner_update_room_calendar`: Update room availability, prices and restrictions. WRITE: change availability, price, minimum/maximum stay, stop-sale, closed-to-arrival (cta) or closed-to-departure (ctd) for ONE room type (inv\_code) over a date range of at most 90 days, optionally only on some weekdays and only on some channels. Only the fields you pass are changed. This is LIVE inventory: HotelRunner pushes it to every connected channel (Booking.com, Expedia, your own booking engine, ...) and it changes what guests can book and pay. The price is the base-rate price in the property's sales currency; guest-based prices derive from it. Only rooms whose availability\_update / restrictions\_update / price\_update flag is true (hotelrunner\_list\_rooms) accept that kind of change. HotelRunner answers asynchronously: the reply has a transaction\_id; check per-channel results with hotelrunner\_get\_transaction\_details. Send one change per call, not a full refresh. Counts as one of the property's 250 requests per day (5 per minute).
- `hotelrunner_update_reservation_state`: Confirm or cancel a reservation. WRITE: move ONE reservation to the next state: event 'confirm' (hotelier accepts it) or 'cancel' (cancels it; cancel\_reason is required: customer, no\_room, no\_show or invalid\_price). Cancel is not reversible through this API and releases the room; HotelRunner may notify the guest or the sales channel (Booking.com, Expedia, ...), so only cancel when the user clearly asked for it, and pass confirm=true for a cancel. Only possible when the reservation's requires\_response is true and the event is in its next\_states (see hotelrunner\_get\_reservation); otherwise HotelRunner answers state\_change\_is\_not\_available. Counts as one of the property's 250 requests per day (5 per minute).

### Your UsefulAPI plan (4)

- `hotelrunner_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hotelrunner_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HotelRunner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hotelrunner_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HotelRunner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hotelrunner_cancel_subscription`: Cancel the paid plan. Cancel every paid HotelRunner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hotelrunner\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HotelRunner in Claude or ChatGPT?

List recent reservations and their channels. Read one reservation in full. Review room types and rates. Change availability, prices or restrictions. Confirm or cancel a reservation. See [what you can do](https://usefulapi.io/hotelrunner/#uses) for the details.

### Is this an official HotelRunner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HotelRunner. The server calls the HotelRunner API with your own HotelRunner access, so it sees only the data that your account can see.

### How do I connect HotelRunner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HotelRunner by UsefulAPI** and the URL `https://hotelrunner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HR_ID (property id)** and **TOKEN**. Then turn on **HotelRunner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hotelrunner https://hotelrunner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hotelrunner/#connect).

### How do I connect HotelRunner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HotelRunner by UsefulAPI** and the URL `https://hotelrunner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HR_ID (property id)** and **TOKEN**. Then install **HotelRunner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HotelRunner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HR_ID (property id)** and **TOKEN**. See [Before you connect](https://usefulapi.io/hotelrunner/#setup) for where to find them.

### Do I put my HotelRunner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HR_ID (property id)** and **TOKEN**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HotelRunner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HotelRunner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HotelRunner.

### Can the AI change my HotelRunner data?

Yes, if you approve it. 2 of the 8 HotelRunner tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hotelrunner_usage_status` is free). They do not change the limits of the HotelRunner API, which still apply. Each subscription covers this HotelRunner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hotelrunner_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hotelrunner_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hotelrunner_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HotelRunner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hotelrunner_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HotelRunner MCP server page](https://usefulapi.io/hotelrunner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
