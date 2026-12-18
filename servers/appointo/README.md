# Appointo MCP server

> Read Appointo bookings, availability and subscriptions; create, reschedule and cancel bookings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Appointo).

- Server URL: https://appointo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/appointo/

## Connect Appointo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Appointo by UsefulAPI, URL https://appointo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Appointo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fappointo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http appointo https://appointo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install appointo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Appointo by UsefulAPI' https://appointo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add appointo --url https://appointo.usefulapi.io/mcp`, then `codex mcp login appointo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Appointo by UsefulAPI, URL https://appointo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Appointo by UsefulAPI, URL https://appointo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://appointo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Appointo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Appointo app under **Plans & Settings → API access** (API access is available on paid Appointo plans). Your token is used only to call the Appointo API on your behalf; it is never shown to anyone.

## Example requests

- Which bookings do I have tomorrow and who are the customers?
- Show the free slots for my 60-minute consultation next week.
- Move booking 969 to Thursday at 2 pm.
- Which bookings were cancelled this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Appointo server only.

## Tools (14)

### Read only (6)

- `appointo_list_products`: List bookable products. List the Shopify products that are set up as bookable in Appointo: name, appointment type, whether the widget is shown, and each product's appointments (the bookable variants/services with price, currency and id). Use an appointment id for availability and bookings.
- `appointo_list_appointments`: List appointments (bookable services). List appointments, i.e. the bookable services/variants, with name, price, currency and configuration. Filter by product or fetch one by id. These are the services customers book, not the bookings themselves (use appointo\_list\_bookings for those).
- `appointo_get_availability`: Get appointment availability. The free time slots of one appointment (bookable service) from start\_date, optionally to end\_date. Use it before creating or rescheduling a booking.
- `appointo_list_bookings`: List bookings. List bookings with time, product, duration, quantity, price and the customers (name, email, phone, address). Filter upcoming/past or search; pass booking\_id for one booking. The customers' cancel/reschedule link ids are never returned.
- `appointo_list_cancelled_bookings`: List cancelled bookings. List cancelled bookings, same shape as appointo\_list\_bookings.
- `appointo_list_subscription_contracts`: List subscription contracts. List the recurring booking subscription contracts (customers who subscribed to repeat appointments). Search by product, variant, order number or customer name. The API documents no paging for this list.

### Changes data (4)

- `appointo_create_booking`: Create booking. WRITE: create a booking for a customer on an appointment (bookable service) at a time slot. This is a real booking: Appointo may email the customer a confirmation and reserve the slot; the booking can later be cancelled with appointo\_cancel\_booking. Check appointo\_get\_availability first. Not idempotent: calling twice creates two bookings. The docs cap this at 100 requests per day.
- `appointo_reschedule_booking`: Reschedule booking. WRITE: move a booking (or only some of its customers) to a new time slot. Appointo may notify the customers of the change. override=true forces the booking into the slot even if it is unavailable or full, so leave it off unless the user explicitly asked for it. The docs cap this at 100 requests per day.
- `appointo_cancel_booking`: Cancel booking. WRITE: cancel a booking, or only some of its customers. The slot is freed and Appointo may notify the customers; whether a Shopify order is refunded is not controlled by this call. Cannot be undone through this server (create a new booking instead). The docs cap this at 100 requests per day.
- `appointo_update_booking_buffers`: Update booking buffer times. WRITE: set the start and/or end buffer time (minutes blocked before/after) of one booking. At least one value is required. The docs cap this at 100 requests per day.

### Your UsefulAPI plan (4)

- `appointo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `appointo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Appointo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `appointo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Appointo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `appointo_cancel_subscription`: Cancel the paid plan. Cancel every paid Appointo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run appointo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Appointo in Claude or ChatGPT?

See upcoming or past bookings. Find open time slots for a service. Review cancelled bookings. Review recurring booking subscriptions. Book a customer into an open slot. Reschedule or cancel a booking, or set its buffer times. See [what you can do](https://usefulapi.io/appointo/#uses) for the details.

### Is this an official Appointo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Appointo. The server calls the Appointo API with your own Appointo access, so it sees only the data that your account can see.

### How do I connect Appointo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Appointo by UsefulAPI** and the URL `https://appointo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Appointo API token**. Then turn on **Appointo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http appointo https://appointo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/appointo/#connect).

### How do I connect Appointo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Appointo by UsefulAPI** and the URL `https://appointo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Appointo API token**. Then install **Appointo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Appointo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Appointo API token**. See [Before you connect](https://usefulapi.io/appointo/#setup) for where to find it.

### Do I put my Appointo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Appointo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Appointo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Appointo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Appointo.

### Can the AI change my Appointo data?

Yes, if you approve it. 4 of the 10 Appointo tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`appointo_usage_status` is free). They do not change the limits of the Appointo API, which still apply. Each subscription covers this Appointo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `appointo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `appointo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `appointo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Appointo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `appointo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Appointo MCP server page](https://usefulapi.io/appointo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
