# BKG MCP server

> Read services, staff, bookings and clients; create and cancel bookings in BKG. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BKG).

- Server URL: https://bkg.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bkg/

## Connect BKG to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BKG by UsefulAPI, URL https://bkg.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BKG%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbkg.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bkg https://bkg.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bkg@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BKG by UsefulAPI' https://bkg.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bkg --url https://bkg.usefulapi.io/mcp`, then `codex mcp login bkg`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BKG by UsefulAPI, URL https://bkg.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BKG by UsefulAPI, URL https://bkg.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bkg.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BKG API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in BKG under **Integrations → API & webhooks**. The API needs the **Pro plan or the API add-on**. The key is used only to call the BKG API on your behalf; it is never shown to anyone.

## Example requests

- Which bookings does the salon have tomorrow, and who is working?
- Find the first free 60-minute slot for a haircut with Maria next Tuesday.
- Show the client record for this phone number and their last three bookings.
- Cancel the 15:00 booking on Friday for Anna and tell me if she had paid.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BKG server only.

## Tools (19)

### Read only (12)

- `bkg_me`: Show the salon for this key. Show which salon the API key belongs to, its scopes and its rate limit. Use it first to confirm the connection.
- `bkg_list_services`: List services. List the services the salon sells (name, duration, price, category).
- `bkg_get_service`: Get a service. Get one service by id, with its duration, price and rules.
- `bkg_list_staff`: List staff. List the staff members (employees) of the salon.
- `bkg_list_locations`: List locations. List the salon's locations (branches).
- `bkg_get_staff_schedule`: Get staff working hours. Get the planned working hours per day for staff, with days off and special days applied. Range: at most 62 days.
- `bkg_search_availability`: Search free times. Find free booking times for a service on a day or a range of up to 14 days. Use it before bkg\_create\_booking.
- `bkg_list_bookings`: List bookings. List bookings, filtered by time range, status, client, staff or service.
- `bkg_get_booking`: Get a booking. Get one booking by id: service, staff, location, time, status and price.
- `bkg_list_clients`: List or search clients. Search clients by name, email or phone, or list them.
- `bkg_get_client`: Get a client. Get one client by id: contact details and notes.
- `bkg_list_payments`: List payments. List payments, optionally for one booking or status.

### Changes data (3)

- `bkg_create_booking`: Create a booking. Create a booking at a free time from bkg\_search\_availability. Writes to the salon's calendar.
- `bkg_cancel_booking`: Cancel a booking. Cancel one booking. The salon's cancellation terms apply.
- `bkg_create_client`: Create a client. Create a client record with contact details and notes.

### Your UsefulAPI plan (4)

- `bkg_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bkg_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BKG tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bkg_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BKG (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bkg_cancel_subscription`: Cancel the paid plan. Cancel every paid BKG subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bkg\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BKG in Claude or ChatGPT?

See tomorrow's bookings. Find an open time for a service. Look up a client's history. Book or cancel an appointment. See [what you can do](https://usefulapi.io/bkg/#uses) for the details.

### Is this an official BKG product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BKG. The server calls the BKG API with your own BKG access, so it sees only the data that your account can see.

### How do I connect BKG to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BKG by UsefulAPI** and the URL `https://bkg.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BKG API key**. Then turn on **BKG by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bkg https://bkg.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bkg/#connect).

### How do I connect BKG to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BKG by UsefulAPI** and the URL `https://bkg.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BKG API key**. Then install **BKG by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BKG MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BKG API key**. See [Before you connect](https://usefulapi.io/bkg/#setup) for where to find it.

### Do I put my BKG key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BKG API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BKG credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BKG API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BKG.

### Can the AI change my BKG data?

Yes, if you approve it. 3 of the 15 BKG tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bkg_usage_status` is free). They do not change the limits of the BKG API, which still apply. Each subscription covers this BKG server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bkg_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bkg_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bkg_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BKG tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bkg_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BKG MCP server page](https://usefulapi.io/bkg/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
