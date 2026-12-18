# Hookdeck MCP server

> Inspect events, attempts and connections; retry events and pause connections in Hookdeck. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hookdeck).

- Server URL: https://hookdeck.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hookdeck/

## Connect Hookdeck to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hookdeck by UsefulAPI, URL https://hookdeck.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hookdeck%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhookdeck.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hookdeck https://hookdeck.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hookdeck@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hookdeck by UsefulAPI' https://hookdeck.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hookdeck --url https://hookdeck.usefulapi.io/mcp`, then `codex mcp login hookdeck`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hookdeck by UsefulAPI, URL https://hookdeck.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hookdeck by UsefulAPI, URL https://hookdeck.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hookdeck.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hookdeck project API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Hookdeck → **project settings** → API keys. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which events failed to deliver in the last day, and to which destination?
- Show me the open issues in our Hookdeck project.
- Why did the last attempt for this event fail? Show its response status.
- Pause the connection to our staging destination while we fix it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hookdeck server only.

## Tools (23)

### Read only (16)

- `hookdeck_list_connections`: List connections. List connections that link a source to a destination, with their rules and pause/disable state. Good first call to see what the project routes.
- `hookdeck_get_connection`: Get a connection. Get one connection by id: its source, destination, rules, and paused\_at or disabled\_at state.
- `hookdeck_list_sources`: List sources. List inbound sources: the URLs that receive webhooks from other services, with type and disabled state.
- `hookdeck_get_source`: Get a source. Get one source by id: its URL, type, and disabled state.
- `hookdeck_list_destinations`: List destinations. List outbound destinations: the URLs or services that Hookdeck delivers events to, with type and disabled state.
- `hookdeck_get_destination`: Get a destination. Get one destination by id: its type, config and disabled state. This tool does not request the auth config.
- `hookdeck_list_events`: List events. List events (one per delivery to one destination) with status, attempts, response status and next attempt time. Use status=FAILED to find deliveries that need attention.
- `hookdeck_get_event`: Get an event. Get one event by id: its status, destination, attempt count, last and next attempt times, and last response status.
- `hookdeck_list_requests`: List requests. List inbound requests: each webhook call Hookdeck received at a source, with accepted or rejected status and the event count it created.
- `hookdeck_get_request`: Get a request. Get one inbound request by id: its source, verification result, rejection cause and event count.
- `hookdeck_list_attempts`: List attempts. List delivery attempts: each HTTP call Hookdeck made to a destination, with method, URL, response status and latency. Filter by event\_id to see one event's history.
- `hookdeck_get_attempt`: Get an attempt. Get one delivery attempt by id: requested URL, method, response status, error code and timing.
- `hookdeck_list_issues`: List issues. List issues: grouped failures (delivery, transformation, backpressure or request) that need a person to look. Filter by status=OPENED for the open ones.
- `hookdeck_get_issue`: Get an issue. Get one issue by id with its type, status and details.
- `hookdeck_list_transformations`: List transformations. List transformations: the small JavaScript functions that reshape or filter events in flight.
- `hookdeck_get_transformation`: Get a transformation. Get one transformation by id with its code and environment variable names.

### Changes data (3)

- `hookdeck_retry_event`: Retry an event. Retry delivery of one event to its destination now. This sends the payload again to the customer's endpoint, so use it only for an event the user chose to resend.
- `hookdeck_pause_connection`: Pause a connection. Pause a connection: Hookdeck stops delivering new events on it and queues them until it is unpaused. Reversible with hookdeck\_unpause\_connection.
- `hookdeck_unpause_connection`: Unpause a connection. Resume a paused connection so Hookdeck delivers its queued events again.

### Your UsefulAPI plan (4)

- `hookdeck_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hookdeck_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hookdeck tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hookdeck_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hookdeck (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hookdeck_cancel_subscription`: Cancel the paid plan. Cancel every paid Hookdeck subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hookdeck\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hookdeck in Claude or ChatGPT?

Find failed deliveries and their response status. Check how the project routes its events. Review open issues that need a person. Investigate a rejected inbound webhook. Retry an event or pause a connection. See [what you can do](https://usefulapi.io/hookdeck/#uses) for the details.

### Is this an official Hookdeck product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hookdeck. The server calls the Hookdeck API with your own Hookdeck access, so it sees only the data that your account can see.

### How do I connect Hookdeck to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hookdeck by UsefulAPI** and the URL `https://hookdeck.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hookdeck project API key**. Then turn on **Hookdeck by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hookdeck https://hookdeck.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hookdeck/#connect).

### How do I connect Hookdeck to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hookdeck by UsefulAPI** and the URL `https://hookdeck.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hookdeck project API key**. Then install **Hookdeck by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hookdeck MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hookdeck project API key**. See [Before you connect](https://usefulapi.io/hookdeck/#setup) for where to find it.

### Do I put my Hookdeck key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hookdeck project API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hookdeck credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hookdeck API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hookdeck.

### Can the AI change my Hookdeck data?

Yes, if you approve it. 3 of the 19 Hookdeck tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hookdeck_usage_status` is free). They do not change the limits of the Hookdeck API, which still apply. Each subscription covers this Hookdeck server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hookdeck_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hookdeck_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hookdeck_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hookdeck tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hookdeck_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hookdeck MCP server page](https://usefulapi.io/hookdeck/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
