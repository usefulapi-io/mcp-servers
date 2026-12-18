# Universe MCP server

> Read events, ticket types, orders, attendees and daily ticket sales in Universe. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Universe).

- Server URL: https://universe.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/universe/

## Connect Universe to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Universe by UsefulAPI, URL https://universe.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Universe%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Funiverse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http universe https://universe.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install universe@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Universe by UsefulAPI' https://universe.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add universe --url https://universe.usefulapi.io/mcp`, then `codex mcp login universe`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Universe by UsefulAPI, URL https://universe.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Universe by UsefulAPI, URL https://universe.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://universe.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Universe account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your events, ticket types, orders, attendees and sales. It does not change anything. You can revoke access any time in your Universe account settings.

## Example requests

- List my live Universe events and how many tickets each one sold.
- Who bought tickets for my next event?
- Show ticket sales per day for the last two weeks for my event.
- Which ticket types of my event are almost sold out?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Universe server only.

## Tools (13)

### Read only (9)

- `universe_get_viewer`: Who am I. Return the signed-in Universe user and the host accounts they can manage (team memberships). Use a host id with universe\_list\_events. Read-only.
- `universe_list_events`: List events. List events (id, title, url, state, first date, venue, tickets sold). Without hostId it lists the signed-in user's own events; with hostId it lists that host account's events (ids come from universe\_get\_viewer). Read-only.
- `universe_get_event`: Get one event. Fetch one event by id: description, address, dates, capacity, tickets sold, sales amount, category and host. For ticket types use universe\_list\_ticket\_types. Read-only.
- `universe_list_ticket_types`: List ticket types. List the ticket types (rates) of an event: name, price, capacity, sold count, state and sales window. Read-only.
- `universe_list_time_slots`: List time slots. List the dates and time slots of an event (start, end, capacity, tickets sold, state). Optionally filter by start date range (YYYY-MM-DD). Read-only.
- `universe_list_orders`: List orders. List the orders of an event: buyer name and email, state, price breakdown, created and updated time. Filter by order state, text match or updated-since time. Contains buyer personal data. Read-only.
- `universe_get_order`: Get one order. Fetch one order by id: buyer, state, cost breakdown, time slot, checkout answers and the first 50 ticket items with their check-in state (totalCount gives the full number). Read-only.
- `universe_list_attendees`: List attendees. List the attendees (ticket holders) of an event: name, email, ticket type, time slot, ticket state and checkout answers. Filter by ticket state, text match or time slot. Contains personal data. Read-only.
- `universe_event_sales_by_day`: Event sales by day. Return ticket sales per day for an event between two dates (YYYY-MM-DD, inclusive). Read-only.

### Your UsefulAPI plan (4)

- `universe_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `universe_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Universe tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `universe_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Universe (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `universe_cancel_subscription`: Cancel the paid plan. Cancel every paid Universe subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run universe\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Universe in Claude or ChatGPT?

See how many tickets each live event sold. Check which ticket types are almost sold out. Track ticket sales per day. Find who bought tickets for your next event. Review the dates and time slots of an event. See [what you can do](https://usefulapi.io/universe/#uses) for the details.

### Is this an official Universe product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Universe. The server calls the Universe API with your own Universe access, so it sees only the data that your account can see.

### How do I connect Universe to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Universe by UsefulAPI** and the URL `https://universe.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Universe** login page: sign in and approve the access. Then turn on **Universe by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http universe https://universe.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/universe/#connect).

### How do I connect Universe to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Universe by UsefulAPI** and the URL `https://universe.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Universe** login page: sign in and approve the access. Then install **Universe by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Universe MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Universe account. You sign in to Universe and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Universe account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Universe credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Universe API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Universe at any time.

### Can the AI change my Universe data?

All 9 Universe tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`universe_usage_status` is free). They do not change the limits of the Universe API, which still apply. Each subscription covers this Universe server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `universe_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `universe_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `universe_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Universe tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `universe_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Universe MCP server page](https://usefulapi.io/universe/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
