# Resly MCP server

> Read reservations, rooms and rates; set room status, send guest messages, change rates in Resly. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Resly).

- Server URL: https://resly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/resly/

## Connect Resly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Resly by UsefulAPI, URL https://resly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Resly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fresly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http resly https://resly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install resly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Resly by UsefulAPI' https://resly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add resly --url https://resly.usefulapi.io/mcp`, then `codex mcp login resly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Resly by UsefulAPI, URL https://resly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Resly by UsefulAPI, URL https://resly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://resly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resly Account ID** and **Resly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Resly under **Settings → Integrations → API Key**. Give it only the permissions you need (for example View Reservations). Revoke the key in Resly to end access. Booking and guest data pass through UsefulAPI to your selected AI assistant and its provider.

## Example requests

- Which guests check in tomorrow, and which rooms are they in?
- Who is staying in the property tonight?
- Show the availability of our double room for next weekend.
- Mark room 12 as clean.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Resly server only.

## Tools (21)

### Read only (14)

- `resly_get_property`: Get property details. Return the property (account) details: name, address, currency, booking link and status. Resly GET /property.
- `resly_list_agents`: List agents. List the staff agents (users) of the property account. Resly GET /agents.
- `resly_list_reservations`: List reservations. List reservations. dateType selects the filter: checkIn or checkOut (use startDate and endDate, max 365 days) or updated (use startTime and endTime in UTC, max 3 days). Needs View Reservations. Resly GET /reservations.
- `resly_get_reservation`: Get reservation. Return one reservation with its guest, dates, rooms and amounts. Needs View Reservations. Resly GET /reservations/{reservationId}.
- `resly_list_in_house_reservations`: List in-house guests. List the reservations that have guests in the property on a date (default: the API's current day). Resly GET /reservations-inhouse.
- `resly_list_room_types`: List room types. List room types (listings) with their names and bed setup. Resly GET /room-types.
- `resly_get_room_type`: Get room type. Return one room type. Resly GET /room-types/{roomTypeId}.
- `resly_get_room_type_inventory`: Get room type availability. Return the inventory (units available and booked) of one room type for a date range. Resly GET /room-types/{roomTypeId}/inventory.
- `resly_list_rooms`: List rooms. List rooms (units) with their housekeeping status. Resly GET /rooms.
- `resly_get_room`: Get room. Return one room with its housekeeping status. Resly GET /rooms/{roomId}.
- `resly_list_rate_plans`: List rate plans. List the rate plans of the property. Resly GET /rate-plans.
- `resly_get_rates`: Get rates and restrictions. Return the rates and restrictions (stop sell, minimum and maximum stay, closed to arrival or departure) of one rate plan for a date range. Resly GET /rate-plans/{ratePlanId}/rates-and-restrictions.
- `resly_list_conversations`: List conversations. List guest conversations (emails, SMS and channel messages) updated in a UTC time range. Needs View Messages. Resly GET /conversations.
- `resly_list_service_items`: List service items. List the service items (guest charges and experiences) on one reservation. Needs View Services. Resly GET /services.

### Changes data (3)

- `resly_update_room_housekeeping`: Set room housekeeping status. Set the housekeeping status of ONE room to clean, dirty or ready. Needs Manage Reservations. Resly PUT /rooms/{roomId}.
- `resly_send_message`: Send guest message. Send ONE message to a guest: an email (needs reservationId and subject), an SMS (needs reservationId) or a channel message (needs reservationId or threadId). The message is sent at once and cannot be recalled. Needs Manage Messages. Resly POST /messages.
- `resly_update_rate`: Update one day's rate. Change the rate or restrictions of ONE rate plan on ONE date (set at least one of rate, stopSell, cta, ctd, minStay, maxStay). Needs Manage Rates. Resly PATCH /rate-plans/{ratePlanId}/rates-and-restrictions.

### Your UsefulAPI plan (4)

- `resly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `resly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Resly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `resly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Resly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `resly_cancel_subscription`: Cancel the paid plan. Cancel every paid Resly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run resly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Resly in Claude or ChatGPT?

See arrivals and the guests in the house on a date. Read one reservation and its service charges. Compare room type availability with the rates. Check and set the housekeeping status of a room. Read guest conversations and send one message. Change the rate of one day. See [what you can do](https://usefulapi.io/resly/#uses) for the details.

### Is this an official Resly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Resly. The server calls the Resly API with your own Resly access, so it sees only the data that your account can see.

### How do I connect Resly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Resly by UsefulAPI** and the URL `https://resly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Resly Account ID** and **Resly API key**. Then turn on **Resly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http resly https://resly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/resly/#connect).

### How do I connect Resly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Resly by UsefulAPI** and the URL `https://resly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Resly Account ID** and **Resly API key**. Then install **Resly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Resly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Resly Account ID** and **Resly API key**. See [Before you connect](https://usefulapi.io/resly/#setup) for where to find them.

### Do I put my Resly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resly Account ID** and **Resly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Resly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Resly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Resly.

### Can the AI change my Resly data?

Yes, if you approve it. 3 of the 17 Resly tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`resly_usage_status` is free). They do not change the limits of the Resly API, which still apply. Each subscription covers this Resly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `resly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `resly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `resly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Resly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `resly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Resly MCP server page](https://usefulapi.io/resly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
