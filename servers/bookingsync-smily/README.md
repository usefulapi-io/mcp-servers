# BookingSync Smily MCP server

> Read rentals, bookings, clients and reviews; create or update bookings in BookingSync Smily. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BookingSync Smily).

- Server URL: https://bookingsync-smily.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bookingsync-smily/

## Connect BookingSync Smily to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BookingSync Smily by UsefulAPI, URL https://bookingsync-smily.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BookingSync%20Smily%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbookingsync-smily.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bookingsync-smily https://bookingsync-smily.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bookingsync-smily@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BookingSync Smily by UsefulAPI' https://bookingsync-smily.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bookingsync-smily --url https://bookingsync-smily.usefulapi.io/mcp`, then `codex mcp login bookingsync-smily`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BookingSync Smily by UsefulAPI, URL https://bookingsync-smily.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BookingSync Smily by UsefulAPI, URL https://bookingsync-smily.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bookingsync-smily.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your BookingSync Smily account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Connections are limited for now.** The BookingSync app is private, so only a limited number of accounts can connect. This server reads your rentals, bookings, clients, reviews, rates, payments and inquiries, and creates or changes bookings and clients when you ask it to. You can revoke access any time in your BookingSync account.

## Example requests

- Which rentals have a check-in this weekend?
- Show me the latest guest reviews and their ratings.
- Create a booking for client 37 in rental 16 from 15 June to 22 June 2026.
- Which rentals are free from 1 to 5 August for four adults?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BookingSync Smily server only.

## Tools (23)

### Read only (15)

- `bookingsync_get_installation`: Get the installed account. Get the BookingSync account that this connection is installed on (its account id and invoice recipient). Good first call.
- `bookingsync_list_accounts`: List accounts. List the BookingSync accounts visible to this connection.
- `bookingsync_list_rentals`: List rentals. List the rentals (properties) of the connected account, with their links to rates, photos, reviews and bookings. Use the ids in other tools.
- `bookingsync_get_rental`: Get a rental. Get one rental by id, with its attributes and related ids.
- `bookingsync_search_rentals`: Search rentals by availability. Search rentals that are free for a stay (start\_at to end\_at), with a price for the given guests when the vendor can compute one.
- `bookingsync_list_bookings`: List bookings. List bookings that end after a time (default now). Filter by status, rental, client or last update. Canceled bookings appear only with include\_canceled.
- `bookingsync_get_booking`: Get a booking. Get one booking by id: its dates, status, client, rental, prices and payments links.
- `bookingsync_list_clients`: List clients. List the clients (guests) of the connected account.
- `bookingsync_get_client`: Get a client. Get one client by id, with name, company, addresses and locale.
- `bookingsync_list_reviews`: List reviews. List guest reviews of the connected account's rentals.
- `bookingsync_get_review`: Get a review. Get one guest review by id, with rating, comment and the rental and booking it belongs to.
- `bookingsync_list_rates`: List rates. List the nightly or period rates set for rentals. Filter by rental.
- `bookingsync_list_payments`: List payments. List payments, optionally filtered by order id (for example BS-abc-123).
- `bookingsync_list_inquiries`: List inquiries. List booking inquiries (requests that are not booked yet).
- `bookingsync_get_inquiry`: Get an inquiry. Get one booking inquiry by id.

### Changes data (4)

- `bookingsync_create_booking`: Create a booking. Create one booking in a rental for one client and dates. This blocks the dates in the calendar. Pass the rental id and the booking fields.
- `bookingsync_update_booking`: Update a booking. Change the fields of one booking (dates, client, guests, prices). Only the fields you pass are sent.
- `bookingsync_create_client`: Create a client. Create one client (guest) in the connected account.
- `bookingsync_update_client`: Update a client. Change the fields of one client. Only the fields you pass are sent.

### Your UsefulAPI plan (4)

- `bookingsync_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bookingsync_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BookingSync Smily tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bookingsync_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BookingSync Smily (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bookingsync_cancel_subscription`: Cancel the paid plan. Cancel every paid BookingSync Smily subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bookingsync\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BookingSync Smily in Claude or ChatGPT?

Find rentals available for a stay. Review bookings that end after a date. Read guest reviews and their ratings. Check rates and payments of a rental. Follow up on booking inquiries. Create a client and book a rental for them. See [what you can do](https://usefulapi.io/bookingsync-smily/#uses) for the details.

### Is this an official BookingSync Smily product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BookingSync Smily. The server calls the BookingSync Smily API with your own BookingSync Smily access, so it sees only the data that your account can see.

### How do I connect BookingSync Smily to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BookingSync Smily by UsefulAPI** and the URL `https://bookingsync-smily.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **BookingSync Smily** login page: sign in and approve the access. Then turn on **BookingSync Smily by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bookingsync-smily https://bookingsync-smily.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bookingsync-smily/#connect).

### How do I connect BookingSync Smily to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BookingSync Smily by UsefulAPI** and the URL `https://bookingsync-smily.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **BookingSync Smily** login page: sign in and approve the access. Then install **BookingSync Smily by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BookingSync Smily MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A BookingSync Smily account. You sign in to BookingSync Smily and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your BookingSync Smily account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BookingSync Smily credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BookingSync Smily API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in BookingSync Smily at any time.

### Can the AI change my BookingSync Smily data?

Yes, if you approve it. 4 of the 19 BookingSync Smily tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bookingsync_usage_status` is free). They do not change the limits of the BookingSync Smily API, which still apply. Each subscription covers this BookingSync Smily server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bookingsync_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bookingsync_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bookingsync_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BookingSync Smily tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bookingsync_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BookingSync Smily MCP server page](https://usefulapi.io/bookingsync-smily/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
