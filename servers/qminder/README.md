# Qminder MCP server

> Read locations, lines and tickets; add visitors, call and finish tickets in Qminder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qminder).

- Server URL: https://qminder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qminder/

## Connect Qminder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qminder by UsefulAPI, URL https://qminder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qminder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqminder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qminder https://qminder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qminder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qminder by UsefulAPI' https://qminder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qminder --url https://qminder.usefulapi.io/mcp`, then `codex mcp login qminder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qminder by UsefulAPI, URL https://qminder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qminder by UsefulAPI, URL https://qminder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qminder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qminder API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Qminder under **Organization Settings → Developer Tools**. The key is used only to call the Qminder API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many visitors are waiting in each line at our downtown branch right now?
- Show me the tickets that were no-shows today and which line they were in.
- Add a walk-in visitor named Jane Doe to the returns line.
- Which desks does our location have, and which staff member is serving each line?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qminder server only.

## Tools (23)

### Read only (12)

- `qminder_list_locations`: List locations. List the locations (buildings, service points, stores) in the Qminder account. Good first call to get location ids.
- `qminder_get_location`: Get location. Get one location: name, address, country, coordinates and timezone offset.
- `qminder_list_lines`: List lines. List the lines (virtual queues) of one location, with their names and disabled state.
- `qminder_get_line`: Get line. Get one line (queue): name, location, color and whether it is disabled.
- `qminder_list_desks`: List desks. List the desks (service counters) of one location.
- `qminder_list_location_users`: List users of a location. List the users (staff accounts) who can serve a location.
- `qminder_get_user`: Get user. Get one user: email, name, selected location and roles.
- `qminder_get_user_lines`: Get lines selected by a user. Get the lines a user has selected to serve.
- `qminder_search_tickets`: Search tickets. Search tickets (visits in a queue) by location, line, status, caller and time window. Returns up to `limit` tickets, ordered by `order` (e.g. "created DESC").
- `qminder_count_tickets`: Count tickets. Count the tickets that match the same filters as qminder\_search\_tickets. Use it for queue length or daily volume without fetching every ticket. POST /v1/tickets/count (filters in the query string; no data is changed).
- `qminder_get_ticket`: Get ticket. Get one ticket: status, line, visitor name, created and called times, and assigned user.
- `qminder_get_ticket_messages`: Get ticket messages. Get the SMS messages sent to or from a ticket's visitor.

### Changes data (7)

- `qminder_create_ticket`: Add a visitor to a queue. Add a visitor to a line (queue) as a new ticket. Creates a real queue entry for a real person.
- `qminder_call_ticket`: Call a ticket. Call a waiting ticket to a desk, so the visitor is summoned to be served. Changes the queue for real people.
- `qminder_mark_ticket_served`: Mark a ticket as served. Mark a called ticket as served (the visit is finished).
- `qminder_mark_ticket_no_show`: Mark a ticket as no-show. Mark a called ticket as no-show (the visitor did not come).
- `qminder_remove_ticket_from_queue`: Remove a ticket from the queue. Remove a ticket from the queue (the visitor leaves the line). The user id names who performs the removal.
- `qminder_enable_line`: Enable a line. Enable a line (queue) so visitors can join it again.
- `qminder_disable_line`: Disable a line. Disable a line (queue) so visitors cannot join it. Affects everyone who uses the line.

### Your UsefulAPI plan (4)

- `qminder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qminder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qminder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qminder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qminder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qminder_cancel_subscription`: Cancel the paid plan. Cancel every paid Qminder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qminder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qminder in Claude or ChatGPT?

Check how many visitors wait in each line. Review no-shows and served visits. See which staff serve each line. Read the SMS messages of a visitor. Add a walk-in visitor to a line. Call, finish or remove a visitor. See [what you can do](https://usefulapi.io/qminder/#uses) for the details.

### Is this an official Qminder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qminder. The server calls the Qminder API with your own Qminder access, so it sees only the data that your account can see.

### How do I connect Qminder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qminder by UsefulAPI** and the URL `https://qminder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qminder API key**. Then turn on **Qminder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qminder https://qminder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qminder/#connect).

### How do I connect Qminder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qminder by UsefulAPI** and the URL `https://qminder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qminder API key**. Then install **Qminder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qminder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qminder API key**. See [Before you connect](https://usefulapi.io/qminder/#setup) for where to find it.

### Do I put my Qminder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qminder API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qminder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qminder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qminder.

### Can the AI change my Qminder data?

Yes, if you approve it. 7 of the 19 Qminder tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qminder_usage_status` is free). They do not change the limits of the Qminder API, which still apply. Each subscription covers this Qminder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qminder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qminder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qminder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qminder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qminder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qminder MCP server page](https://usefulapi.io/qminder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
