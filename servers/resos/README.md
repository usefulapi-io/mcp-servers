# resOS MCP server

> Read bookings, guests and availability; create, update or cancel bookings in resOS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by resOS).

- Server URL: https://resos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/resos/

## Connect resOS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name resOS by UsefulAPI, URL https://resos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=resOS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fresos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http resos https://resos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install resos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'resOS by UsefulAPI' https://resos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add resos --url https://resos.usefulapi.io/mcp`, then `codex mcp login resos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name resOS by UsefulAPI, URL https://resos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name resOS by UsefulAPI, URL https://resos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://resos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **resOS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in resOS → **Settings → API integration** (the API is a paid add-on). The key gives access to all your bookings and your guests' contact details. This server uses it only to call the resOS API on your behalf and never shows it. To disconnect, delete the key in resOS: it stops working at once.

## Example requests

- Which bookings do we have tonight, and for how many guests?
- Are there free tables for 4 people on Friday at 19:30?
- Book a table for 2 on Saturday at 20:00 for Jan de Vries.
- Show the latest guest feedback with a low rating.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this resOS server only.

## Tools (23)

### Read only (14)

- `resos_list_bookings`: List bookings. List bookings, newest or oldest first as you sort, with date, time, party size, status, the guest's name, e-mail and phone, assigned tables and custom-field answers. Filter by date range, status, party size or guest name. The comment thread and sent-message log are not included (use resos\_get\_booking for the thread). Pages of at most 100; pass next\_skip to read on.
- `resos_get_booking`: Get booking. One booking by id, with the guest's contact data, tables, custom fields, payment, the comment thread (guest and restaurant messages) and the internal restaurant notes.
- `resos_list_customers`: List customers. List the restaurant's customers (guest profiles): name, e-mails, phones, city and country, tags, notes, flags, booking count and newsletter consent. The street address is not returned. Filter by name. Pages of at most 100.
- `resos_get_customer`: Get customer. One customer (guest profile) by id: contact data, tags, notes, flags, booking count and latest booking.
- `resos_list_guest_feedback`: List guest feedback. List guest feedback (ratings for food, service, value and atmosphere, whether they recommend, and the message). Filter by date range, or only submitted feedback. Pages of at most 100.
- `resos_get_guest_feedback`: Get guest feedback. One guest feedback entry by id.
- `resos_list_seating_areas`: List seating areas and tables. List the seating areas with their tables (id, name, minimum and maximum seats) and table combinations. Use the ids for bookings and availability.
- `resos_list_opening_hours`: List opening hours. List the opening hours: regular weekly hours (day 1 Monday to 7 Sunday) and special date-specific hours, each with id, name, open and close times and whether the restaurant is open.
- `resos_get_opening_hour`: Get opening hour. One opening-hour entry by id.
- `resos_list_custom_fields`: List custom fields. List the custom booking fields (name, label, type, required, choices). Use the ids to read or set custom-field answers.
- `resos_get_custom_field`: Get custom field. One custom booking field by id.
- `resos_get_available_dates`: Get available dates. Dates in a range on which the restaurant is open for bookings (default: the next 30 days).
- `resos_get_available_times`: Get available times. Booking times that are free on a date for a party size, optionally for one seating area.
- `resos_get_available_tables`: Get available tables. The tables and table combinations that are free for a party size in a time window (UTC). Use it before assigning tables to a booking.

### Changes data (5)

- `resos_create_booking`: Create booking. WRITE: create a booking for a guest. It is a real booking in the restaurant's book. If notify\_email or notify\_sms is true, resOS e-mails or texts the GUEST (a confirmation); both default to false. Date and time are in the restaurant's local timezone. Check resos\_get\_available\_times first: resOS may refuse a slot that is full or closed. It is not retried: if the call times out, read the bookings before you try again, or you may book twice. resOS may silently throttle the same e-mail, phone or IP creating more than 10 bookings in 24 hours.
- `resos_update_booking`: Update booking. WRITE: change fields of an existing booking: date, time, party size, tables, duration, status, or the guest's name, e-mail or phone. Only the fields you pass change. A status change or a new time can make resOS e-mail or text the GUEST (for example on approved or declined). To cancel use resos\_cancel\_booking. It is not retried: after a timeout read the booking again before you try again.
- `resos_cancel_booking`: Cancel booking. WRITE: cancel a booking (status canceled, with a canceled-at time). resOS may e-mail or text the GUEST a cancellation notice. The booking stays in resOS and can be read afterwards. Not retried: after a timeout read the booking first.
- `resos_add_booking_note`: Add internal booking note. WRITE: add an internal restaurant note to a booking (for example `Birthday, bring a candle`). The guest does not see it and nothing is sent. At most 50 notes per booking; notes cannot be deleted through the API. Not retried: after a timeout read the booking first, or the note may be added twice.
- `resos_send_booking_comment`: Post booking comment to guest. WRITE: post a comment from the restaurant on a booking's guest thread. The guest can see it. If send\_notification is true, resOS e-mails or texts the GUEST the message now: you must choose true or false. At most 25 comments per booking and 5 per minute. Cannot be deleted through the API. Not retried: after a timeout read the booking first, or the guest may get it twice.

### Your UsefulAPI plan (4)

- `resos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `resos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the resOS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `resos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for resOS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `resos_cancel_subscription`: Cancel the paid plan. Cancel every paid resOS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run resos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with resOS in Claude or ChatGPT?

Check tonight's bookings and party sizes. Check open dates, times and tables for a party. Look up a guest and their booking history. Read the latest guest feedback. Create a booking for a guest. Change, cancel or annotate a booking. See [what you can do](https://usefulapi.io/resos/#uses) for the details.

### Is this an official resOS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by resOS. The server calls the resOS API with your own resOS access, so it sees only the data that your account can see.

### How do I connect resOS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **resOS by UsefulAPI** and the URL `https://resos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **resOS API key**. Then turn on **resOS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http resos https://resos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/resos/#connect).

### How do I connect resOS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **resOS by UsefulAPI** and the URL `https://resos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **resOS API key**. Then install **resOS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted resOS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **resOS API key**. See [Before you connect](https://usefulapi.io/resos/#setup) for where to find it.

### Do I put my resOS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **resOS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my resOS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the resOS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in resOS.

### Can the AI change my resOS data?

Yes, if you approve it. 5 of the 19 resOS tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`resos_usage_status` is free). They do not change the limits of the resOS API, which still apply. Each subscription covers this resOS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `resos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `resos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `resos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a resOS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `resos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [resOS MCP server page](https://usefulapi.io/resos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
