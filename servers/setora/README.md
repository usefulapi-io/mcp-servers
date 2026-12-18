# Setora MCP server

> Read locations, slots and bookings; create clients, book, move and cancel in Setora. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Setora).

- Server URL: https://setora.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/setora/

## Connect Setora to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Setora by UsefulAPI, URL https://setora.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Setora%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsetora.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http setora https://setora.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install setora@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Setora by UsefulAPI' https://setora.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add setora --url https://setora.usefulapi.io/mcp`, then `codex mcp login setora`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Setora by UsefulAPI, URL https://setora.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Setora by UsefulAPI, URL https://setora.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://setora.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Setora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Setora Hub: **Settings → Developer** (owners and admins). Use a read key to look things up, or a read_write key to also create and change bookings. The Setora REST API is in alpha: if you do not see the Developer page, ask Setora (hello@setora.co.uk) to enable API access. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which locations do we have in Setora, and what services does each offer?
- What are the free slots for a haircut at Soho next Friday?
- Find the client with phone +447700900123 and show the booking SET-A1B2C3.
- Book Alex Carter for a haircut with Kai tomorrow at 10:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Setora server only.

## Tools (14)

### Read only (6)

- `setora_list_locations`: List locations. List the active locations (shops) of the Setora organisation: slug, name, timezone, address, phone and the Booking Protection policy. Start here: the slug is needed by most other tools.
- `setora_list_services`: List services at a location. List the services bookable at a location with price and deposit (in minor units, for example pence), duration, category and the staff who can deliver each service.
- `setora_list_staff`: List staff at a location. List the active staff at a location. Each staff member shows the ids of the services they deliver.
- `setora_get_availability`: Get availability. Get bookable time slots for one or more services at a location, from a local date forward. Slots use the location's local time with a UTC offset. Use a slot's starts\_at as-is in setora\_create\_booking.
- `setora_lookup_client`: Look up a client. Find a client by phone (E.164, for example +447700900123) or by email. Give at least one. Returns 404 when no client matches.
- `setora_get_booking`: Get a booking. Get one booking by reference: status, services, staff, client, times and Booking Protection state.

### Changes data (4)

- `setora_create_client`: Create a client. WRITE: create a client (first and last name, and a phone or an email). If the phone or email already exists, Setora returns the existing client and creates no duplicate. Needs a read\_write key.
- `setora_create_booking`: Create a booking. WRITE: create a booking for a client. starts\_at must be a slot from setora\_get\_availability. If the service needs a deposit, the booking stays in pending\_payment and the result has a payment\_url. Locations with Booking Protection return 409 booking\_protection\_required: use the Setora booking page there. Needs a read\_write key. To retry after a network error, pass the same idempotency\_key.
- `setora_reschedule_booking`: Reschedule a booking. WRITE: move a booking to a new slot of the same service and location, and optionally to another eligible staff member. The shop's cancellation policy window applies (409 if it blocks the change). Needs a read\_write key.
- `setora_cancel_booking`: Cancel a booking. WRITE: cancel a booking. The shop's cancellation policy decides if a deposit is refunded (see deposit\_refunded in the result). This cannot be undone. Needs a read\_write key.

### Your UsefulAPI plan (4)

- `setora_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `setora_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Setora tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `setora_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Setora (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `setora_cancel_subscription`: Cancel the paid plan. Cancel every paid Setora subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run setora\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Setora in Claude or ChatGPT?

See the locations and services. Find open slots for a service. Find a client and a booking. Book a client for a service. Move a booking to a new slot. Cancel a booking. See [what you can do](https://usefulapi.io/setora/#uses) for the details.

### Is this an official Setora product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Setora. The server calls the Setora API with your own Setora access, so it sees only the data that your account can see.

### How do I connect Setora to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Setora by UsefulAPI** and the URL `https://setora.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Setora API key**. Then turn on **Setora by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http setora https://setora.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/setora/#connect).

### How do I connect Setora to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Setora by UsefulAPI** and the URL `https://setora.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Setora API key**. Then install **Setora by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Setora MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Setora API key**. See [Before you connect](https://usefulapi.io/setora/#setup) for where to find it.

### Do I put my Setora key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Setora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Setora credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Setora API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Setora.

### Can the AI change my Setora data?

Yes, if you approve it. 4 of the 10 Setora tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`setora_usage_status` is free). They do not change the limits of the Setora API, which still apply. Each subscription covers this Setora server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `setora_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `setora_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `setora_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Setora tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `setora_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Setora MCP server page](https://usefulapi.io/setora/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
