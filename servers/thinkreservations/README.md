# ThinkReservations MCP server

> Read rooms, rates, inventory, reservations and price quotes in ThinkReservations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ThinkReservations).

- Server URL: https://thinkreservations.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/thinkreservations/

## Connect ThinkReservations to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ThinkReservations by UsefulAPI, URL https://thinkreservations.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ThinkReservations%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fthinkreservations.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http thinkreservations https://thinkreservations.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install thinkreservations@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ThinkReservations by UsefulAPI' https://thinkreservations.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add thinkreservations --url https://thinkreservations.usefulapi.io/mcp`, then `codex mcp login thinkreservations`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ThinkReservations by UsefulAPI, URL https://thinkreservations.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ThinkReservations by UsefulAPI, URL https://thinkreservations.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://thinkreservations.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hotel ID** and **Restricted API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in ThinkReservations → **Settings → API Keys** (you need the “Can manage API keys” permission). The same page shows your hotel ID. Grant only the read scopes you need; add read:hotel so the key can be checked. Your key is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which reservations arrive at our property next week?
- How many units of each room type are still open in December?
- What would a 3-night stay for 2 adults cost next month, with fees and taxes?
- Show the reservations changed since yesterday so I can update my spreadsheet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ThinkReservations server only.

## Tools (15)

### Read only (11)

- `thinkreservations_get_hotel`: Get property details. Get the basic details of the property (hotel) the API key is bound to. Needs scope read:hotel.
- `thinkreservations_list_rooms`: List rooms. List the rooms of the property: name, description, room type and whether the room is active. Needs scope read:room.
- `thinkreservations_list_room_types`: List room types. List the room types (name and id). Use the ids to filter inventory and daily rates. Needs scope read:room.
- `thinkreservations_list_rate_types`: List rate types. List the rate types the property offers, with their policies. Needs scope read:rate.
- `thinkreservations_get_rate_type`: Get rate type. Get one rate type and its policies by id. Needs scope read:rate.
- `thinkreservations_get_daily_rates`: Get daily rates. Get the day-by-day price, minimum-stay rules and closed-to-arrival restrictions of one rate type for a date range. Needs scope read:rate.
- `thinkreservations_list_promotions`: List promotions. List the promotions configured for the property. Needs scope read:rate.
- `thinkreservations_list_reservations`: List reservations. List reservations (paged). Filter by stay dates, creation time or last-modified time (give at least one filter). Guest contact details appear only if the key has scope read:customer; otherwise customer is null. Needs scope read:reservation.
- `thinkreservations_get_inventory`: Get inventory. Get the daily inventory (units left) per room type for a date range. Needs scope read:availability.
- `thinkreservations_list_blackouts`: List blackouts. List the blackouts in a date range: room-specific blocked dates (room id and date pairs), not whole-property closures. Needs scope read:availability.
- `thinkreservations_get_availability`: Get availability and prices. Search what the property can sell for a stay: per bookable unit, the rate types with price for the whole stay, fees, taxes, deposit and total. Read-only quote, books nothing. Needs scope read:availability.

### Your UsefulAPI plan (4)

- `thinkreservations_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `thinkreservations_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ThinkReservations tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `thinkreservations_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ThinkReservations (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `thinkreservations_cancel_subscription`: Cancel the paid plan. Cancel every paid ThinkReservations subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run thinkreservations\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ThinkReservations in Claude or ChatGPT?

See which guests arrive next week. Check open units by room type for a month. Quote a stay with fees, taxes and deposit. Review rates, restrictions and promotions. Sync changed reservations to a spreadsheet. Find blocked dates for single rooms. See [what you can do](https://usefulapi.io/thinkreservations/#uses) for the details.

### Is this an official ThinkReservations product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ThinkReservations. The server calls the ThinkReservations API with your own ThinkReservations access, so it sees only the data that your account can see.

### How do I connect ThinkReservations to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ThinkReservations by UsefulAPI** and the URL `https://thinkreservations.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hotel ID** and **Restricted API key**. Then turn on **ThinkReservations by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http thinkreservations https://thinkreservations.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/thinkreservations/#connect).

### How do I connect ThinkReservations to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ThinkReservations by UsefulAPI** and the URL `https://thinkreservations.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hotel ID** and **Restricted API key**. Then install **ThinkReservations by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ThinkReservations MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hotel ID** and **Restricted API key**. See [Before you connect](https://usefulapi.io/thinkreservations/#setup) for where to find them.

### Do I put my ThinkReservations key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hotel ID** and **Restricted API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ThinkReservations credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ThinkReservations API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ThinkReservations.

### Can the AI change my ThinkReservations data?

All 11 ThinkReservations tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`thinkreservations_usage_status` is free). They do not change the limits of the ThinkReservations API, which still apply. Each subscription covers this ThinkReservations server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `thinkreservations_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `thinkreservations_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `thinkreservations_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ThinkReservations tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `thinkreservations_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ThinkReservations MCP server page](https://usefulapi.io/thinkreservations/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
