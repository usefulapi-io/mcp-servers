# Ably MCP server

> Channel history, presence, occupancy, stats, publish, and app management. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ably).

- Server URL: https://ably.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ably/

## Connect Ably to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ably by UsefulAPI, URL https://ably.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ably%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fably.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ably https://ably.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ably@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ably by UsefulAPI' https://ably.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ably --url https://ably.usefulapi.io/mcp`, then `codex mcp login ably`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ably by UsefulAPI, URL https://ably.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ably by UsefulAPI, URL https://ably.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ably.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ably API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your **API key** in Ably → **your app → API Keys** (full `appId.keyId:keySecret`). The optional **Control API token** lives under **Account → Access tokens** and powers the management tools (apps, keys, namespaces, queues, rules, account stats). Your credentials are used only to call Ably on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which of our live channels have people connected right now?
- Show the last 20 messages sent on our orders channel today.
- How many messages did our app handle each day this past week?
- Show the last 20 messages sent on our test channel today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Ably server only.

## Tools (20)

### Read only (14)

- `ably_get_channel_history`: Get channel message history. Retrieve historical messages published to a channel, newest-first by default.
- `ably_get_presence`: Get channel presence set. List the members currently present on a channel (who is online now).
- `ably_get_presence_history`: Get channel presence history. Retrieve historical presence events (enter/leave/update) for a channel.
- `ably_get_channel_details`: Get channel details / occupancy. Get status and occupancy metrics for a single channel (connections, publishers, subscribers, presence members).
- `ably_list_channels`: List active channels. Enumerate channels that are currently active in the app. Requires the API key to have the 'channel-metadata' capability.
- `ably_get_stats`: Get app statistics. Retrieve message/connection/channel usage statistics for the app tied to the API key, bucketed by time.
- `ably_get_service_time`: Get Ably service time. Return the current Ably service time in ms since epoch. Useful for aligning start/end windows to the server clock.
- `ably_whoami`: Get control token / account info. Return details about the configured control token: the account and user it belongs to and its capabilities. Good first call to confirm control-plane access.
- `ably_list_apps`: List Ably apps. List all apps in the account (id, name, status, tls-only). Account id is resolved automatically from the control token when ABLY\_ACCOUNT\_ID is unset.
- `ably_list_keys`: List an app's API keys. List the API keys for an app, including their capabilities (but not the full secret).
- `ably_list_namespaces`: List an app's channel namespaces. List the channel namespaces (channel-rule prefixes) configured for an app, e.g. persistence and push settings.
- `ably_list_queues`: List an app's queues. List the Ably Queues (AMQP/STOMP message queues) provisioned for an app, with their state and messaging stats.
- `ably_list_rules`: List an app's integration rules. List the integration rules (reactor rules: webhooks, AWS Lambda/SQS/Kinesis, Kafka, Pulsar, etc.) configured for an app.
- `ably_get_account_stats`: Get account-level statistics. Retrieve aggregated usage statistics across the whole account, bucketed by time. Account id is resolved from the control token when ABLY\_ACCOUNT\_ID is unset.

### Changes data (2)

- `ably_publish_message`: Publish a message to a channel. WRITE: publish a message to a channel. Every connected subscriber receives it in real time. This is a real, outward-facing side effect — confirm the channel and payload before calling.
- `ably_revoke_tokens`: Revoke client tokens. WRITE: revoke Ably tokens issued by this app's API key, matched by clientId or revocationKey. Clients holding those tokens must get a new token. Only keys with revocable tokens enabled can revoke. Call with confirm false to preview; ask the user before calling with confirm true.

### Your UsefulAPI plan (4)

- `ably_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ably_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ably tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ably_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ably (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ably_cancel_subscription`: Cancel the paid plan. Cancel every paid Ably subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ably\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ably in Claude or ChatGPT?

Check which channels have people connected. See who is present on a channel. Read recent messages sent on a channel. Review app and account usage over time. Audit app setup: keys, namespaces and rules. Publish a test message to a channel. See [what you can do](https://usefulapi.io/ably/#uses) for the details.

### Is this an official Ably product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ably. The server calls the Ably API with your own Ably access, so it sees only the data that your account can see.

### How do I connect Ably to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ably by UsefulAPI** and the URL `https://ably.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ably API key**. Then turn on **Ably by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ably https://ably.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ably/#connect).

### How do I connect Ably to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ably by UsefulAPI** and the URL `https://ably.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ably API key**. Then install **Ably by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ably MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ably API key**. See [Before you connect](https://usefulapi.io/ably/#setup) for where to find it.

### Do I put my Ably key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ably API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ably credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ably API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ably.

### Can the AI change my Ably data?

Yes, if you approve it. 2 of the 16 Ably tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ably_usage_status` is free). They do not change the limits of the Ably API, which still apply. Each subscription covers this Ably server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ably_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ably_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ably_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ably tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ably_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ably MCP server page](https://usefulapi.io/ably/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
