# Hostfully MCP server

> Check properties, calendars, leads, quotes, guests and messages in Hostfully, and send replies. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hostfully).

- Server URL: https://hostfully.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hostfully/

## Connect Hostfully to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hostfully by UsefulAPI, URL https://hostfully.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hostfully%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhostfully.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hostfully https://hostfully.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hostfully@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hostfully by UsefulAPI' https://hostfully.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hostfully --url https://hostfully.usefulapi.io/mcp`, then `codex mcp login hostfully`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hostfully by UsefulAPI, URL https://hostfully.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hostfully by UsefulAPI, URL https://hostfully.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hostfully.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostfully agency API key** and **Key type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key in Hostfully → **Agency Settings** (API access requires a plan that includes it). New keys work on the **sandbox** first; Hostfully enables **production** access on request. The agency UID is optional — `hostfully_list_agencies` lists the agencies your key can access. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which guest bookings arrive over the next two weeks?
- What would a 4-night stay for 2 guests at my downtown loft cost starting July 10?
- Which cleanings and other jobs are scheduled this week?
- Show me the latest guest reviews and their ratings for my properties.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hostfully server only.

## Tools (24)

### Read only (16)

- `hostfully_list_agencies`: List agencies. List the agencies this API key can access, with their UIDs, currency and default check-in/out times. Start here to find the agency\_uid other tools need.
- `hostfully_list_properties`: List properties. List an agency's properties (rentals) with name, address, type, bedrooms, active flag and pricing/availability settings. Cursor-paginated.
- `hostfully_get_property`: Get one property. Fetch one property's full details — address, time zone, rooms, pricing and availability settings, channel data, booking notes and cancellation policy.
- `hostfully_get_property_calendar`: Get a property's calendar. Day-by-day availability and pricing for one property over a date range — the direct answer to 'is it free, and at what price?'.
- `hostfully_get_pricing_periods`: Get pricing periods. The nightly price, minimum stay and check-in/check-out availability set for each date of one property over a range.
- `hostfully_search_leads`: Search leads and bookings. Search leads — Hostfully's word for bookings, inquiries, booking requests and calendar blocks — by agency, property or UIDs, and by check-in/check-out date. Returns status, type, channel, dates and guest info. Give at least one of agency\_uid (or the default), property\_uid, or lead\_uids. Cursor-paginated.
- `hostfully_get_lead`: Get one lead or booking. Fetch one lead (booking, inquiry, booking request or block) by UID — status, channel, dates, guest information, notes and assignee.
- `hostfully_calculate_quote`: Calculate a stay quote. Price a prospective stay at one property: rent, fees, taxes, security deposit and total for the given dates and party. Computes only — creates nothing.
- `hostfully_list_orders`: List orders. List orders — the money side of a booking: rent, fees, services, adjustments, taxes, channel commission and total. Filter by lead, property, guest or update time (at least one is required).
- `hostfully_list_threads`: List message threads. List guest-messaging threads for an agency or one lead, with participants and read status. Give lead\_uid, or agency\_uid (or the default). Cursor-paginated.
- `hostfully_list_messages`: List messages. Read guest messages (Airbnb, VRBO, Booking.com, email, SMS, WhatsApp, in-app) for a lead, a thread or a whole agency, with sender type, status and content. Give lead\_uid, thread\_uid, or agency\_uid (or the default). Cursor-paginated.
- `hostfully_list_guests`: List guests. List the agency's guest records — names, email, phone, address and profile notes.
- `hostfully_list_jobs`: List jobs. List operational jobs (cleanings, greetings, maintenance and other services) scheduled in a date window, optionally for given properties and statuses, sorted by start date.
- `hostfully_list_services`: List services. List the services an agency offers or schedules (cleaning, transportation, greeting, cooking, tours ...), with provider, price and duration. A service UID is what hostfully\_create\_job needs.
- `hostfully_list_reviews`: List guest reviews. List guest reviews for a property or a lead — rating, title, content, source, private feedback and the host response. Cursor-paginated.
- `hostfully_list_owners`: List property owners. List the agency's property owners — contact details, business name, commission rate and permissions — optionally filtered by a search string.

### Changes data (4)

- `hostfully_create_lead`: Create a calendar block or inquiry. Create a lead at one property: status BLOCKED puts an owner/maintenance block on the calendar; status NEW records a guest inquiry (which does not confirm a booking or take payment). Blocks can later be removed in Hostfully; inquiries go through the normal pipeline. Dates are local to the property.
- `hostfully_update_lead`: Update a lead's notes or guest details. Partially update a lead's notes, extra notes and guest details (name, contact, address, arrival/departure times). Does NOT change dates, party size, property or status. Hostfully may ignore personal-data fields the key is not allowed to edit.
- `hostfully_send_message`: Send a message to a guest. Send a message to the guest of a lead, by EMAIL or as a DIRECT\_MESSAGE on the booking channel (Airbnb, VRBO or Booking.com leads only). This reaches a real guest and cannot be unsent — confirm the text first.
- `hostfully_create_job`: Schedule a job. Schedule a job (e.g. a cleaning or a guest greeting) for a service at a property, optionally tied to a lead. Times are property-local. hostfully\_list\_services gives the service UID.

### Your UsefulAPI plan (4)

- `hostfully_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hostfully_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hostfully tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hostfully_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hostfully (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hostfully_cancel_subscription`: Cancel the paid plan. Cancel every paid Hostfully subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hostfully\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hostfully in Claude or ChatGPT?

Check which bookings arrive soon. Price a stay and check if a property is open. Read guest messages and reviews. See scheduled cleanings and other jobs. Reply to a guest or schedule a job. See [what you can do](https://usefulapi.io/hostfully/#uses) for the details.

### Is this an official Hostfully product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hostfully. The server calls the Hostfully API with your own Hostfully access, so it sees only the data that your account can see.

### How do I connect Hostfully to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hostfully by UsefulAPI** and the URL `https://hostfully.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hostfully agency API key** and **Key type**. Then turn on **Hostfully by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hostfully https://hostfully.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hostfully/#connect).

### How do I connect Hostfully to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hostfully by UsefulAPI** and the URL `https://hostfully.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hostfully agency API key** and **Key type**. Then install **Hostfully by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hostfully MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hostfully agency API key** and **Key type**. See [Before you connect](https://usefulapi.io/hostfully/#setup) for where to find them.

### Do I put my Hostfully key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostfully agency API key** and **Key type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hostfully credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hostfully API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hostfully.

### Can the AI change my Hostfully data?

Yes, if you approve it. 4 of the 20 Hostfully tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hostfully_usage_status` is free). They do not change the limits of the Hostfully API, which still apply. Each subscription covers this Hostfully server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hostfully_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hostfully_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hostfully_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hostfully tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hostfully_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hostfully MCP server page](https://usefulapi.io/hostfully/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
