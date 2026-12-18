# Peek Pro MCP server

> Read products, availability and bookings; reserve, confirm, change or cancel bookings in Peek Pro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Peek Pro).

- Server URL: https://peek-pro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/peek-pro/

## Connect Peek Pro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Peek Pro by UsefulAPI, URL https://peek-pro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Peek%20Pro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpeek-pro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http peek-pro https://peek-pro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install peek-pro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Peek Pro by UsefulAPI' https://peek-pro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add peek-pro --url https://peek-pro.usefulapi.io/mcp`, then `codex mcp login peek-pro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Peek Pro by UsefulAPI, URL https://peek-pro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Peek Pro by UsefulAPI, URL https://peek-pro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://peek-pro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Peek Pro OCTO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Peek Pro, open **Configuration → OCTO**, create an **Open API** connection and copy its key. You need the Admin role in that Peek Pro account. Your key is used only to call the OCTO API on your behalf; it is never shown to anyone.

## Example requests

- Which Peek Pro products can I sell, and which options do they have?
- Show me the availability calendar for the kayak tour for next month.
- Reserve two adult tickets for the 14:00 departure on 12 December, then confirm it for Jane Doe.
- List today's bookings and their status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Peek Pro server only.

## Tools (16)

### Read only (7)

- `peekpro_get_supplier`: Get supplier. Get the operator (supplier) that owns the OCTO key: name, id, contact details and the endpoint. Good first call to confirm which Peek Pro account is connected.
- `peekpro_list_products`: List products. List the products (activities or rentals) the operator enabled for this connection, with their options, units, capabilities and delivery formats.
- `peekpro_get_product`: Get a product. Get one product by id, with its options, units, restrictions, cancellation cutoff and required contact fields.
- `peekpro_get_availability_calendar`: Get availability calendar. Get one status per day (AVAILABLE, LIMITED, SOLD\_OUT or CLOSED) for a product option over a date range. Fast; use it to draw a calendar.
- `peekpro_get_availability`: Get availability slots. Get the exact departure slots for a product option over a date range. Each slot's id is the availability\_id that peekpro\_create\_booking needs. Use it before booking.
- `peekpro_list_bookings`: List bookings. List bookings, filtered by your reseller reference, the operator's reference, a single date, a date range, product or option.
- `peekpro_get_booking`: Get a booking. Get one booking by uuid: status (ON\_HOLD, CONFIRMED, CANCELLED and others), expiry, cancellation details, contact, units, vouchers and delivery options.

### Changes data (5)

- `peekpro_create_booking`: Create a booking (reserve). Reserve availability for a booking. It holds seats until expirationMinutes passes, unless confirmed first with peekpro\_confirm\_booking. Use the same uuid to retry safely.
- `peekpro_update_booking`: Update a booking. Change an existing booking. Send the full reservation fields (product, option, availability and units), as the OCTO reservation needs them.
- `peekpro_confirm_booking`: Confirm a booking. Confirm a held booking so it is sold and the voucher is issued. Needs the lead traveller's full name and email. Fails after the hold expires.
- `peekpro_cancel_booking`: Cancel a booking. Cancel a confirmed booking, or release a held one. Only works before the operator's cancellation cutoff (see the booking's cancellable flag).
- `peekpro_extend_booking`: Extend a hold. Extend the hold on an ON\_HOLD booking for more minutes from now. Does not sell or cancel anything.

### Your UsefulAPI plan (4)

- `peekpro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `peekpro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Peek Pro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `peekpro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Peek Pro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `peekpro_cancel_subscription`: Cancel the paid plan. Cancel every paid Peek Pro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run peekpro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Peek Pro in Claude or ChatGPT?

Check which days are open for one product. Find the departure slots for a group. Reserve a departure and confirm the booking. Extend a hold or move a booking. Review today's bookings and cancel one. See [what you can do](https://usefulapi.io/peek-pro/#uses) for the details.

### Is this an official Peek Pro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Peek Pro. The server calls the Peek Pro API with your own Peek Pro access, so it sees only the data that your account can see.

### How do I connect Peek Pro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Peek Pro by UsefulAPI** and the URL `https://peek-pro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Peek Pro OCTO API key**. Then turn on **Peek Pro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http peek-pro https://peek-pro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/peek-pro/#connect).

### How do I connect Peek Pro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Peek Pro by UsefulAPI** and the URL `https://peek-pro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Peek Pro OCTO API key**. Then install **Peek Pro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Peek Pro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Peek Pro OCTO API key**. See [Before you connect](https://usefulapi.io/peek-pro/#setup) for where to find it.

### Do I put my Peek Pro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Peek Pro OCTO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Peek Pro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Peek Pro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Peek Pro.

### Can the AI change my Peek Pro data?

Yes, if you approve it. 5 of the 12 Peek Pro tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`peekpro_usage_status` is free). They do not change the limits of the Peek Pro API, which still apply. Each subscription covers this Peek Pro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `peekpro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `peekpro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `peekpro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Peek Pro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `peekpro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Peek Pro MCP server page](https://usefulapi.io/peek-pro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
