# Svix MCP server

> Send and debug webhooks — applications, endpoints, messages, delivery attempts and replays. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Svix).

- Server URL: https://svix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/svix/

## Connect Svix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Svix by UsefulAPI, URL https://svix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Svix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsvix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http svix https://svix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install svix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Svix by UsefulAPI' https://svix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add svix --url https://svix.usefulapi.io/mcp`, then `codex mcp login svix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Svix by UsefulAPI, URL https://svix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Svix by UsefulAPI, URL https://svix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://svix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Svix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in the Svix dashboard → **API Access**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which webhook deliveries failed for our customer Acme Ltd recently?
- What are the delivery success and failure counts for Acme Ltd's endpoint?
- Which event types can customers subscribe to?
- Show the latest failed delivery and its response for our first customer endpoint.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Svix server only.

## Tools (23)

### Read only (14)

- `svix_list_applications`: List applications. List the applications (your tenants/customers) in the Svix environment.
- `svix_get_application`: Get one application. Fetch a single application by its Svix id or your own uid.
- `svix_list_endpoints`: List endpoints. List the webhook endpoints registered for one application.
- `svix_get_endpoint`: Get one endpoint. Fetch a single webhook endpoint, including its URL, subscribed event types and channels.
- `svix_get_endpoint_stats`: Get endpoint delivery stats. Read delivery statistics for one endpoint — counts of success, pending, sending and fail. The fastest way to see whether an endpoint is healthy.
- `svix_list_messages`: List messages. List the webhook messages sent for one application, newest first. Filter by event type, channel, tag or time window.
- `svix_get_message`: Get one message. Fetch a single message, including its event type and payload.
- `svix_list_attempts_by_message`: List delivery attempts for a message. List every delivery attempt Svix made for one message, across endpoints — status, response code and body. This is the tool for answering 'why did this webhook not arrive?'.
- `svix_list_attempts_by_endpoint`: List delivery attempts for an endpoint. List delivery attempts against one endpoint, newest first. Filter by status to find the failures.
- `svix_list_endpoint_messages`: List messages for an endpoint. List the messages destined for one endpoint, with each message's delivery status.
- `svix_list_event_types`: List event types. List the event types defined in the environment — the catalogue endpoints can subscribe to.
- `svix_get_event_type`: Get one event type. Fetch a single event type by name, including its description and JSON schema.
- `svix_list_background_tasks`: List background tasks. List Svix background tasks (bulk replays, expunges, imports) with their status. Use it to follow up a recover or replay.
- `svix_health`: Check API health. Check that the Svix API is reachable and the API key works. Returns 200 with an empty body when healthy.

### Changes data (5)

- `svix_create_application`: Create an application. Create a new application (one tenant/customer of yours) in the Svix environment.
- `svix_create_endpoint`: Create an endpoint. Register a webhook endpoint URL for one application, optionally scoped to specific event types and channels.
- `svix_send_message`: Send a message. Send a webhook message to every endpoint of an application subscribed to the event type. This delivers real traffic to your customers' URLs.
- `svix_resend_message`: Resend a message to one endpoint. Queue one message for redelivery to one endpoint. The usual fix after a customer's endpoint was down.
- `svix_recover_endpoint`: Recover an endpoint's failed messages. Replay every failed message for one endpoint since a timestamp. Runs as a background task — follow it with svix\_list\_background\_tasks.

### Your UsefulAPI plan (4)

- `svix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `svix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Svix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `svix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Svix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `svix_cancel_subscription`: Cancel the paid plan. Cancel every paid Svix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run svix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Svix in Claude or ChatGPT?

Find out why a webhook did not arrive. Check if a customer endpoint is healthy. See which event types customers can subscribe to. Resend a message or replay failed ones. Add a customer application and a webhook endpoint. Send a webhook message to a customer. See [what you can do](https://usefulapi.io/svix/#uses) for the details.

### Is this an official Svix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Svix. The server calls the Svix API with your own Svix access, so it sees only the data that your account can see.

### How do I connect Svix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Svix by UsefulAPI** and the URL `https://svix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Svix API key**. Then turn on **Svix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http svix https://svix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/svix/#connect).

### How do I connect Svix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Svix by UsefulAPI** and the URL `https://svix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Svix API key**. Then install **Svix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Svix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Svix API key**. See [Before you connect](https://usefulapi.io/svix/#setup) for where to find it.

### Do I put my Svix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Svix API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Svix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Svix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Svix.

### Can the AI change my Svix data?

Yes, if you approve it. 5 of the 19 Svix tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`svix_usage_status` is free). They do not change the limits of the Svix API, which still apply. Each subscription covers this Svix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `svix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `svix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `svix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Svix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `svix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Svix MCP server page](https://usefulapi.io/svix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
