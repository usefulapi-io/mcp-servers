# Humanitix MCP server

> Read Humanitix events, orders, tickets and live check-in counts, and check tickets in or out. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Humanitix).

- Server URL: https://humanitix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/humanitix/

## Connect Humanitix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Humanitix by UsefulAPI, URL https://humanitix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Humanitix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhumanitix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http humanitix https://humanitix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install humanitix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Humanitix by UsefulAPI' https://humanitix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add humanitix --url https://humanitix.usefulapi.io/mcp`, then `codex mcp login humanitix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Humanitix by UsefulAPI, URL https://humanitix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Humanitix by UsefulAPI, URL https://humanitix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://humanitix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Humanitix Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Humanitix console → **Account → Advanced → Public API key** (generate one if none exists; regenerating revokes the old key). The key is used only to call the Humanitix API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many tickets have we sold for my next event?
- How many attendees have already checked in at tonight's event?
- Show me the orders for my workshop with buyer names and emails.
- Show tonight's event tickets with attendee names and check-in status.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Humanitix server only.

## Tools (19)

### Read only (11)

- `humanitix_list_events`: List events. List your events, newest first, with dates, ticket types, pricing and capacity. Filter to upcoming events or events changed since a date. Paged (total/page/pageSize in the response).
- `humanitix_get_event`: Get one event. Fetch one event: name, description, URL, dates (each date's \_id is the event\_date\_id other tools take), ticket types, packaged tickets, pricing, location, capacity and publish state.
- `humanitix_get_check_in_count`: Get check-in count. How many attendees have checked in for one date of an event, in total and per ticket type (ticket types with sales only, most check-ins first). BETA endpoint.
- `humanitix_list_orders`: List an event's orders. List the orders for an event (optionally one date of it): buyer name/email, financial status, totals, discounts, payment type and sales channel. Paged.
- `humanitix_get_order`: Get one order. Fetch one order of an event, with its totals breakdown, answers to checkout questions and buyer details.
- `humanitix_list_tickets`: List an event's tickets. List the tickets (attendees) for an event, optionally one date of it and complete or cancelled only: attendee name, ticket type, price, check-in state and seating. Paged.
- `humanitix_get_ticket`: Get one ticket. Fetch one ticket of an event, including its check-in history and any swap history.
- `humanitix_list_tags`: List tags. List the tags you use to group events (events carry them in tagIds). Paged.
- `humanitix_get_tag`: Get one tag. Fetch one tag by id.
- `humanitix_list_global_events`: List platform-wide events. List public events from across the whole Humanitix platform, filterable by type, category and subcategory. Requires a special permission Humanitix activates on your account (403 otherwise). Paged.
- `humanitix_list_global_event_dates`: List platform-wide event dates. List individual event dates from across the platform — one row per date — with the public on-sale status of every ticket type. Requires a special permission Humanitix activates on your account (403 otherwise). Paged.

### Changes data (4)

- `humanitix_check_in_ticket`: Check in a ticket. Mark a ticket as checked in at the door. Returns any scanning messages configured for that ticket. Undo with humanitix\_check\_out\_ticket.
- `humanitix_check_out_ticket`: Check out a ticket. Mark a checked-in ticket as checked out (e.g. to undo a mistaken check-in or track re-entry).
- `humanitix_create_event`: Create an event. Create a base event (name, description, timezone, one or more date ranges, location, keywords, classification). Ticket types are then set up in the Humanitix console. Requires a special permission Humanitix activates on your account (403 otherwise).
- `humanitix_update_event`: Update an event. Update an event's name, description, timezone, location, keywords or classification, and add or reschedule dates (date operations CREATE and UPDATE; deleting dates is not exposed). Only fields you pass are sent. Requires a special permission Humanitix activates on your account (403 otherwise).

### Your UsefulAPI plan (4)

- `humanitix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `humanitix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Humanitix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `humanitix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Humanitix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `humanitix_cancel_subscription`: Cancel the paid plan. Cancel every paid Humanitix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run humanitix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Humanitix in Claude or ChatGPT?

Check our events, ticket types and capacity. Count how many attendees have checked in. List the orders of an event with buyers. Show attendees with ticket type and check-in status. Check a ticket in or out at the door. Create an event or change its details. See [what you can do](https://usefulapi.io/humanitix/#uses) for the details.

### Is this an official Humanitix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Humanitix. The server calls the Humanitix API with your own Humanitix access, so it sees only the data that your account can see.

### How do I connect Humanitix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Humanitix by UsefulAPI** and the URL `https://humanitix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Humanitix Public API key**. Then turn on **Humanitix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http humanitix https://humanitix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/humanitix/#connect).

### How do I connect Humanitix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Humanitix by UsefulAPI** and the URL `https://humanitix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Humanitix Public API key**. Then install **Humanitix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Humanitix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Humanitix Public API key**. See [Before you connect](https://usefulapi.io/humanitix/#setup) for where to find it.

### Do I put my Humanitix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Humanitix Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Humanitix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Humanitix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Humanitix.

### Can the AI change my Humanitix data?

Yes, if you approve it. 4 of the 15 Humanitix tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`humanitix_usage_status` is free). They do not change the limits of the Humanitix API, which still apply. Each subscription covers this Humanitix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `humanitix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `humanitix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `humanitix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Humanitix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `humanitix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Humanitix MCP server page](https://usefulapi.io/humanitix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
