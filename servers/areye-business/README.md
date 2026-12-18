# Areye MCP server

> Estimate fares, book and cancel rides and deliveries, and list trips and batches in Areye. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Areye).

- Server URL: https://areye-business.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/areye-business/

## Connect Areye to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Areye by UsefulAPI, URL https://areye-business.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Areye%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fareye-business.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http areye-business https://areye-business.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install areye-business@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Areye by UsefulAPI' https://areye-business.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add areye-business --url https://areye-business.usefulapi.io/mcp`, then `codex mcp login areye-business`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Areye by UsefulAPI, URL https://areye-business.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Areye by UsefulAPI, URL https://areye-business.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://areye-business.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Areye Business API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a live key for real bookings, or a sandbox key (starts with `sk_sandbox_`) to test. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How much would a ride from our Gaborone office to the airport cost right now?
- Show me all trips from last month that were cancelled, with their reasons.
- Which of our delivery batches still have stops that have not been collected?
- Book a parcel delivery for order SHOP-1001 and tell me the reference.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Areye server only.

## Tools (18)

### Read only (12)

- `areye_profile`: Get business profile. Show the business account this key belongs to: company name, billing contact, webhook URL and portal role.
- `areye_dashboard`: Get account dashboard. Show aggregate account metrics: trips, spend and active employees.
- `areye_list_billing_statements`: List billing statements. List the monthly billing statements for the account.
- `areye_list_zones`: List service zones. List the active Areye service zones (the cities and areas where bookings are possible). Pickup must fall inside a zone.
- `areye_list_vehicle_types`: List vehicle types. List vehicle types with live pricing and availability. Prefer declaring parcel\_size or parcel\_weight\_kg when booking.
- `areye_list_parcel_sizes`: List parcel sizes. List the live parcel size tiers with weight ranges, eligible vehicle types and rates. Read this before choosing parcel\_size.
- `areye_fare_estimate`: Estimate a fare. Price a trip before booking it. Uses the same calculator as areye\_book\_trip. This tool does not book anything.
- `areye_list_trips`: List trips. List trips, newest first. Filter by month, reference, or a search over reference, passenger, address and your external\_reference. Use test=0 to hide sandbox trips from live results.
- `areye_active_trips`: List active trips. List trips that are in progress now.
- `areye_get_trip`: Get a trip. Get one trip with its receipt, route details and status.
- `areye_list_batches`: List batches. List bulk delivery batches with the status of each stop.
- `areye_get_batch`: Get a batch. Get one bulk delivery batch with all of its stops.

### Changes data (2)

- `areye_book_trip`: Book a ride or parcel delivery. Book a ride or a parcel delivery. This charges the account wallet or credit limit and dispatches a driver. Call areye\_fare\_estimate first. Every booking needs your own external\_reference; a retry with the same reference and body returns the first booking, not a second one.
- `areye_cancel_trip`: Cancel a trip. Cancel a trip before pickup. The business pays no cancellation charge and the wallet charge is refunded. After pickup the API refuses with not\_cancellable.

### Your UsefulAPI plan (4)

- `areye_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `areye_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Areye tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `areye_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Areye (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `areye_cancel_subscription`: Cancel the paid plan. Cancel every paid Areye subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run areye\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Areye in Claude or ChatGPT?

Estimate a fare before booking. Book a ride or parcel delivery. Track trips and cancel one before pickup. Review bulk delivery batches. Check account spend and billing. See [what you can do](https://usefulapi.io/areye-business/#uses) for the details.

### Is this an official Areye product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Areye. The server calls the Areye API with your own Areye access, so it sees only the data that your account can see.

### How do I connect Areye to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Areye by UsefulAPI** and the URL `https://areye-business.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Areye Business API key**. Then turn on **Areye by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http areye-business https://areye-business.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/areye-business/#connect).

### How do I connect Areye to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Areye by UsefulAPI** and the URL `https://areye-business.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Areye Business API key**. Then install **Areye by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Areye MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Areye Business API key**. See [Before you connect](https://usefulapi.io/areye-business/#setup) for where to find it.

### Do I put my Areye key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Areye Business API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Areye credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Areye API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Areye.

### Can the AI change my Areye data?

Yes, if you approve it. 2 of the 14 Areye tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`areye_usage_status` is free). They do not change the limits of the Areye API, which still apply. Each subscription covers this Areye server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `areye_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `areye_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `areye_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Areye tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `areye_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Areye MCP server page](https://usefulapi.io/areye-business/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
