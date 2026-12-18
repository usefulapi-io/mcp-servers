# Lodgix MCP server

> Read properties, rates, availability, reservations and work orders in Lodgix. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lodgix).

- Server URL: https://lodgix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lodgix/

## Connect Lodgix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lodgix by UsefulAPI, URL https://lodgix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lodgix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flodgix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lodgix https://lodgix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lodgix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lodgix by UsefulAPI' https://lodgix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lodgix --url https://lodgix.usefulapi.io/mcp`, then `codex mcp login lodgix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lodgix by UsefulAPI, URL https://lodgix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lodgix by UsefulAPI, URL https://lodgix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lodgix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lodgix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Lodgix → **Account → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which properties are free from 12 to 15 December?
- List this week's reservations and their guest names.
- Show the daily rate overrides for my beach house in January.
- Which work orders are still open, and who is the vendor?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lodgix server only.

## Tools (22)

### Read only (18)

- `lodgix_get_account`: Get the current account. Get the Lodgix account that the API key belongs to: name, email, address, website and localization settings.
- `lodgix_list_properties`: List properties. List the vacation rental properties (listings) in the account, with names, types, capacity and location. Start here to get property ids for the other tools.
- `lodgix_get_property`: Get a property. Get one property by id, with its details, amenities and settings.
- `lodgix_list_property_rates`: List property rates. List the rate plans of one property (base price, seasonal and other rate rules).
- `lodgix_list_property_overrides`: List daily rate overrides. List the daily price and availability overrides of one property for a date range. Only dates with at least one override are returned.
- `lodgix_list_property_reviews`: List property reviews. List the guest reviews of one property, optionally in one language.
- `lodgix_list_property_icalendars`: List iCalendar links. List the iCalendar (ICS) links of properties, used to sync calendars with other booking sites.
- `lodgix_get_availability`: Get available properties. Get the ids of properties that are free for a date range, optionally for a minimum guest count.
- `lodgix_list_reservations`: List reservations. List reservations (bookings) with dates, guests, state and totals. Filter by stay dates, property, guest or state.
- `lodgix_get_reservation`: Get a reservation. Get one reservation by id: dates, guests, state, rental charges, fees, taxes, discounts and services.
- `lodgix_list_guests`: List guests. List guest profiles, optionally filtered by email or full name.
- `lodgix_get_guest`: Get a guest. Get one guest profile by id.
- `lodgix_list_owners`: List owners. List property owners of the account (for owner-managed properties).
- `lodgix_get_owner`: Get an owner. Get one owner by id.
- `lodgix_list_work_orders`: List work orders. List maintenance and cleaning work orders with status, priority and vendor.
- `lodgix_get_work_order`: Get a work order. Get one work order by id, with its status, job type, priority and vendor.
- `lodgix_list_team_members`: List team members. List the team members (staff accounts) of the Lodgix account, with their roles.
- `lodgix_list_rental_expenses`: List rental expenses. List the rental expenses recorded for the account (costs of running the rentals).

### Your UsefulAPI plan (4)

- `lodgix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lodgix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lodgix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lodgix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lodgix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lodgix_cancel_subscription`: Cancel the paid plan. Cancel every paid Lodgix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lodgix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lodgix in Claude or ChatGPT?

Find properties available for a stay. Review reservations for a period. Check rates and daily overrides. Read guest reviews and guest profiles. Track open work orders and their vendors. Review rental expenses and owners. See [what you can do](https://usefulapi.io/lodgix/#uses) for the details.

### Is this an official Lodgix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lodgix. The server calls the Lodgix API with your own Lodgix access, so it sees only the data that your account can see.

### How do I connect Lodgix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lodgix by UsefulAPI** and the URL `https://lodgix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lodgix API key**. Then turn on **Lodgix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lodgix https://lodgix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lodgix/#connect).

### How do I connect Lodgix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lodgix by UsefulAPI** and the URL `https://lodgix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lodgix API key**. Then install **Lodgix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lodgix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lodgix API key**. See [Before you connect](https://usefulapi.io/lodgix/#setup) for where to find it.

### Do I put my Lodgix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lodgix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lodgix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lodgix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lodgix.

### Can the AI change my Lodgix data?

All 18 Lodgix tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lodgix_usage_status` is free). They do not change the limits of the Lodgix API, which still apply. Each subscription covers this Lodgix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lodgix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lodgix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lodgix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lodgix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lodgix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lodgix MCP server page](https://usefulapi.io/lodgix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
