# Spectora MCP server

> Read inspections, clients, agents and availability; create and update clients in Spectora. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spectora).

- Server URL: https://spectora.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spectora/

## Connect Spectora to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spectora by UsefulAPI, URL https://spectora.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spectora%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspectora.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spectora https://spectora.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spectora@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spectora by UsefulAPI' https://spectora.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spectora --url https://spectora.usefulapi.io/mcp`, then `codex mcp login spectora`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spectora by UsefulAPI, URL https://spectora.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spectora by UsefulAPI, URL https://spectora.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spectora.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spectora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key on the API keys page of your Spectora account. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which inspections do we have booked for this week?
- Show me the agents who referred the most inspections this year.
- Find the inspections in Austin, TX from the last 30 days that are still unpaid.
- Which inspectors have open slots next Thursday for a standard inspection?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Spectora server only.

## Tools (19)

### Read only (13)

- `spectora_list_inspections`: List inspections. List inspections for your company, with filters for date range, status, inspector, service and location. Canceled, deleted and archived inspections are excluded unless you ask for them.
- `spectora_get_inspection`: Get an inspection. Get one inspection by id, optionally with related records (buyer, property, custom fields).
- `spectora_list_inspection_attachments`: List inspection attachments. List files attached to inspections (for example, reports). Filter by inspection id.
- `spectora_list_availabilities`: List inspector availability. Find open inspector time slots for a date range of up to one month, for the services you want to book. Use it before creating an inspection to offer a real time. Slots ignore service areas and lead time.
- `spectora_list_contacts`: List clients. List clients (Spectora calls them contacts) for your company. Filter by full-text search, tag or buyer id.
- `spectora_get_contact`: Get a client. Get one client (contact) by id.
- `spectora_list_agents`: List agents. List real estate agents (Spectora calls them connections) that refer your inspections. Filter by full-text search, email, agency or tag.
- `spectora_get_agent`: Get an agent. Get one agent (connection) by connection id.
- `spectora_get_agent_stats`: Get agent statistics. Get aggregated referral and inspection statistics per agent, for scorecards and referral tracking.
- `spectora_list_inspectors`: List inspectors. List the inspectors on your staff, with an active filter.
- `spectora_get_inspector`: Get an inspector. Get one inspector by id.
- `spectora_list_services`: List services. List the services your company offers for inspections.
- `spectora_list_events`: List calendar events. List calendar events for your company. Filter by inspection, inspector, event type or start date range.

### Changes data (2)

- `spectora_create_contact`: Create a client. Create a client (contact) in your company. Creates a new record each time, so check spectora\_list\_contacts first.
- `spectora_update_contact`: Update a client. Update fields of one client (contact). Only the fields you send change. The email cannot be changed here.

### Your UsefulAPI plan (4)

- `spectora_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spectora_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spectora tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spectora_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spectora (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spectora_cancel_subscription`: Cancel the paid plan. Cancel every paid Spectora subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spectora\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spectora in Claude or ChatGPT?

See this week's bookings and open slots. Rank agents by referrals. Find inspections by location. Add a new client without duplicates. Correct a client's details. See [what you can do](https://usefulapi.io/spectora/#uses) for the details.

### Is this an official Spectora product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spectora. The server calls the Spectora API with your own Spectora access, so it sees only the data that your account can see.

### How do I connect Spectora to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spectora by UsefulAPI** and the URL `https://spectora.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Spectora API key**. Then turn on **Spectora by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spectora https://spectora.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spectora/#connect).

### How do I connect Spectora to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spectora by UsefulAPI** and the URL `https://spectora.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Spectora API key**. Then install **Spectora by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spectora MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Spectora API key**. See [Before you connect](https://usefulapi.io/spectora/#setup) for where to find it.

### Do I put my Spectora key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Spectora API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spectora credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spectora API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spectora.

### Can the AI change my Spectora data?

Yes, if you approve it. 2 of the 15 Spectora tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spectora_usage_status` is free). They do not change the limits of the Spectora API, which still apply. Each subscription covers this Spectora server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spectora_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spectora_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spectora_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spectora tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spectora_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spectora MCP server page](https://usefulapi.io/spectora/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
