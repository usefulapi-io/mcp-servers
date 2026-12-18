# Quendoo MCP server

> Read rooms, rates and bookings; set availability, rates, restrictions; book and cancel in Quendoo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Quendoo).

- Server URL: https://quendoo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quendoo/

## Connect Quendoo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Quendoo by UsefulAPI, URL https://quendoo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quendoo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquendoo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quendoo https://quendoo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quendoo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Quendoo by UsefulAPI' https://quendoo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quendoo --url https://quendoo.usefulapi.io/mcp`, then `codex mcp login quendoo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Quendoo by UsefulAPI, URL https://quendoo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Quendoo by UsefulAPI, URL https://quendoo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quendoo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quendoo Connect API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Quendoo → **PEM systems → Quendoo Connect → API tokens**. It starts with **qc_** and is shown once. Writes take effect only when the hotel sets the property to live; until then they are checked but not stored.

## Example requests

- Which rooms are still free in our hotel from 1 to 5 December?
- Show me all bookings checking in this weekend and their payment status.
- What does cancelling booking 4821 cost today?
- Close the suite for 20 to 23 January and set a minimum stay of 2 nights on the flexible rate.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Quendoo server only.

## Tools (22)

### Read only (12)

- `quendoo_list_properties`: List properties. List the hotel properties this token reaches, with name, type, currency, star rating and mode (shadow or live). Good first call to get a property\_id.
- `quendoo_get_property`: Get a property. Read one property: address, contact details, check-in and check-out times, currency and mode.
- `quendoo_get_structure`: Get property structure. Read the whole structure of one property: room types, rate plans and their links. One call instead of several.
- `quendoo_list_room_types`: List room types. List the room types of one property, with capacity, quantity and partner code.
- `quendoo_list_rate_plans`: List rate plans. List the rate plans of one property: room type, meal plan, cancellation and payment policy, and occupancy rates.
- `quendoo_get_availability`: Get availability. Read the calendar per day and room type: rooms open, booked and free to sell. Use a date range of a few weeks.
- `quendoo_get_rates`: Get rates. Read the prices and restrictions of one rate plan over a date range.
- `quendoo_search_offers`: Search booking offers. Search the offers a property sells for dates and a party. Returns each offer with a search\_token (valid 30 minutes) to book with quendoo\_book\_from\_search.
- `quendoo_list_bookings`: List bookings. List bookings of one property, filtered by check-in or check-out window, status or guest name.
- `quendoo_get_booking`: Get a booking. Read one booking: status, payment status, dates, total amount and payment plan.
- `quendoo_get_cancellation_quote`: Get a cancellation quote. Read what cancelling a booking costs today, under its cancellation policy. Makes no change.
- `quendoo_list_booking_revisions`: List booking changes. Read the booking change feed: created, changed and cancelled bookings not yet acknowledged. Pass next\_cursor as since to continue. Reading does not acknowledge.

### Changes data (6)

- `quendoo_update_availability`: Update availability. Set the rooms to sell, and open or close room types, for date ranges. Send up to 1000 rows per call; a row covers a date range. Connect API: POST /properties/{property\_id}/inventory/availability. Writes take effect only when the property is live. In shadow mode the answer has dry: true and nothing is stored.
- `quendoo_update_rates`: Update rates. Set the price of a rate plan on a room type for date ranges. Send up to 1000 rows per call. Connect API: POST /properties/{property\_id}/inventory/rates. Writes take effect only when the property is live. In shadow mode the answer has dry: true and nothing is stored.
- `quendoo_update_restrictions`: Update restrictions. Set stay restrictions (minimum or maximum nights, stop sell, closed to arrival or departure) for date ranges. Send up to 900 rows per call. Connect API: POST /properties/{property\_id}/inventory/restrictions. Writes take effect only when the property is live. In shadow mode the answer has dry: true and nothing is stored.
- `quendoo_book_from_search`: Book from a search. Create a real booking from a search\_token and the offers the guest chose. Confirm the guest, dates and price first. Returns the payment\_url to send to the guest. Connect API: POST /properties/{property\_id}/bookings/from\_search. Writes take effect only when the property is live. In shadow mode the answer has dry: true and nothing is stored.
- `quendoo_cancel_booking`: Cancel a booking. Cancel a whole booking. Read quendoo\_get\_cancellation\_quote first and confirm the cost with the user.
- `quendoo_ack_booking_revision`: Acknowledge a booking change. Acknowledge one booking change from quendoo\_list\_booking\_revisions after you saved it. Acknowledging the same change again is safe.

### Your UsefulAPI plan (4)

- `quendoo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quendoo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Quendoo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quendoo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Quendoo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quendoo_cancel_subscription`: Cancel the paid plan. Cancel every paid Quendoo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quendoo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Quendoo in Claude or ChatGPT?

Check which rooms are open for a date range. Review bookings and their payment status. Quote a cancellation before it is confirmed. Compare rate plans and prices for a room type. Close a room type or set a minimum stay. Book a stay from a search. See [what you can do](https://usefulapi.io/quendoo/#uses) for the details.

### Is this an official Quendoo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Quendoo. The server calls the Quendoo API with your own Quendoo access, so it sees only the data that your account can see.

### How do I connect Quendoo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Quendoo by UsefulAPI** and the URL `https://quendoo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Quendoo Connect API token**. Then turn on **Quendoo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quendoo https://quendoo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quendoo/#connect).

### How do I connect Quendoo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Quendoo by UsefulAPI** and the URL `https://quendoo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Quendoo Connect API token**. Then install **Quendoo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Quendoo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Quendoo Connect API token**. See [Before you connect](https://usefulapi.io/quendoo/#setup) for where to find it.

### Do I put my Quendoo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quendoo Connect API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Quendoo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Quendoo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Quendoo.

### Can the AI change my Quendoo data?

Yes, if you approve it. 6 of the 18 Quendoo tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quendoo_usage_status` is free). They do not change the limits of the Quendoo API, which still apply. Each subscription covers this Quendoo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quendoo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quendoo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quendoo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Quendoo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quendoo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Quendoo MCP server page](https://usefulapi.io/quendoo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
