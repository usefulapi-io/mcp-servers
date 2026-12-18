# Hostex MCP server

> Read reservations, guests and conversations; send messages and manage tasks in Hostex. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hostex).

- Server URL: https://hostex.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hostex/

## Connect Hostex to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hostex by UsefulAPI, URL https://hostex.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hostex%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhostex.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hostex https://hostex.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hostex@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hostex by UsefulAPI' https://hostex.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hostex --url https://hostex.usefulapi.io/mcp`, then `codex mcp login hostex`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hostex by UsefulAPI, URL https://hostex.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hostex by UsefulAPI, URL https://hostex.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hostex.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostex access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Hostex Host Portal → **OpenAPI Settings** → **+ Add new**. Choose read-only, or writable to let the server send messages and create or change tasks. Your token is used only to call the Hostex API on your behalf; it is never shown to anyone.

## Example requests

- Which reservations check in this weekend, and which properties are they in?
- Show the guests of the reservation with stay code ABC123.
- Create a cleaning task for property 101 on 2026-12-20 and note the late check-out.
- List the open guest conversations that have no reply yet.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hostex server only.

## Tools (20)

### Read only (13)

- `hostex_get_account`: Get the account. Return the stable Hostex account id for the connected token. Use it to check the connection.
- `hostex_list_properties`: List properties. List the operator's properties (rooms) with ids, names, addresses, status and connected channels. Start here to find property\_id values.
- `hostex_list_room_types`: List room types. List room types (the sellable unit types of a property) with their ids and names.
- `hostex_list_channel_accounts`: List channel accounts. List the connected sales-channel accounts (for example Airbnb or Booking.com accounts) with their ids and types.
- `hostex_list_listings`: List channel listings. List the listings on the connected channels, with their ids and status.
- `hostex_get_availabilities`: Get availability. Return whether each property is open for booking on each date in a range. Use it before a booking or a block.
- `hostex_list_reservations`: List reservations. Search reservations by code, property, status, channel or check-in and check-out dates. Each record has the guest, dates, status and amounts.
- `hostex_list_reservation_guests`: List reservation guests. List the guests of one reservation (stay). Use the stay\_code from hostex\_list\_reservations.
- `hostex_list_conversations`: List conversations. List guest conversations (message threads), newest first, with ids, guests and last activity.
- `hostex_get_conversation`: Get a conversation. Return one conversation with its guest, messages and activities.
- `hostex_list_reviews`: List reviews. List guest and host reviews, filterable by reservation, property, review status and check-out dates.
- `hostex_list_tasks`: List tasks. List operational tasks (cleaning, maintenance, reception, room service) with their dates, assignee and status.
- `hostex_list_transactions`: List income and expenses. List income and expense transactions, filterable by date, property, reservation, direction, item, payment method, currency or keyword.

### Changes data (3)

- `hostex_send_message`: Send a message to a guest. Send one text message to the guest of one conversation, through the booking channel. It cannot be unsent. Hostex returns no delivery status, so a success reply shows only that Hostex accepted the message.
- `hostex_create_task`: Create a task. Create one operational task, optionally linked to a reservation (stay\_code) or a property.
- `hostex_update_task`: Update a task. Change one task: its date, assignee, fee, note, status or type. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `hostex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hostex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hostex tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hostex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hostex (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hostex_cancel_subscription`: Cancel the paid plan. Cancel every paid Hostex subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hostex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hostex in Claude or ChatGPT?

Review check-ins and guests for the coming days. Read the newest guest conversations. Check open dates and room types before a booking. Send a message to a guest. Create or update a cleaning task. Review income, expenses and guest reviews. See [what you can do](https://usefulapi.io/hostex/#uses) for the details.

### Is this an official Hostex product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hostex. The server calls the Hostex API with your own Hostex access, so it sees only the data that your account can see.

### How do I connect Hostex to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hostex by UsefulAPI** and the URL `https://hostex.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hostex access token**. Then turn on **Hostex by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hostex https://hostex.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hostex/#connect).

### How do I connect Hostex to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hostex by UsefulAPI** and the URL `https://hostex.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hostex access token**. Then install **Hostex by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hostex MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hostex access token**. See [Before you connect](https://usefulapi.io/hostex/#setup) for where to find it.

### Do I put my Hostex key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hostex access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hostex credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hostex API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hostex.

### Can the AI change my Hostex data?

Yes, if you approve it. 3 of the 16 Hostex tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hostex_usage_status` is free). They do not change the limits of the Hostex API, which still apply. Each subscription covers this Hostex server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hostex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hostex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hostex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hostex tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hostex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hostex MCP server page](https://usefulapi.io/hostex/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
