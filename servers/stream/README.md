# Stream MCP server

> Query channels, search messages, and read threads, users and reactions in your Stream Chat app. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Stream).

- Server URL: https://stream.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stream/

## Connect Stream to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Stream by UsefulAPI, URL https://stream.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Stream%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstream.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stream https://stream.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stream@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Stream by UsefulAPI' https://stream.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stream --url https://stream.usefulapi.io/mcp`, then `codex mcp login stream`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Stream by UsefulAPI, URL https://stream.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Stream by UsefulAPI, URL https://stream.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stream.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stream API key** and **Stream API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Stream dashboard → **App → API keys**. Your key and secret are used only to call the API on your behalf (the secret signs a server-side token) and to derive a private account id; they are never shown to anyone.

## Example requests

- Find chat messages that mention 'refund' across our channels.
- How many unread messages does user jane\_smith have?
- Which channels exist in our app right now?
- Show me the replies in the thread under our latest announcement.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Stream server only.

## Tools (17)

### Read only (11)

- `stream_get_app`: Get app settings. Fetch the Stream app's settings and configured channel types. Good first call to confirm credentials and discover available channel types.
- `stream_query_channels`: Query channels. List/filter channels by a Stream query filter. e.g. filter {"type":"messaging"} or {"members":{"$in":\["user-1"\]}}. Returns channels with recent state.
- `stream_get_channel`: Get channel state + recent messages. Fetch a single channel's state (config, members) and its most recent messages. Note: uses Stream's get-or-create endpoint — for an existing channel it reads; if the type/id does not exist it may be created empty.
- `stream_search_messages`: Search messages. Search messages across channels. Scope with a channel filter (filter, e.g. {"type":"messaging"}) plus EITHER a full-text `query` OR a `message_filter` object (e.g. {"text":{"$q":"refund"}}).
- `stream_get_message`: Get a message. Fetch a single message by its id.
- `stream_get_replies`: Get thread replies. Fetch the reply messages in a thread, given the parent message id.
- `stream_get_reactions`: Get message reactions. List the reactions on a message.
- `stream_query_members`: Query channel members. List/filter the members of one channel. Requires the channel type + id. Optional member filter, e.g. {"name":{"$autocomplete":"jo"}}.
- `stream_query_users`: Query users. List/filter users in the app. e.g. filter {"role":{"$eq":"admin"}} or {"id":{"$in":\["u1"\]}}.
- `stream_query_threads`: Query threads. List threads (messages with replies). Server-side calls should pass a user\_id to scope thread read-state to that user.
- `stream_get_unread_counts`: Get unread counts for a user. Fetch total and per-channel unread message/mention counts for one user.

### Changes data (2)

- `stream_send_message`: Send a message (WRITE — posts to Stream). ⚠️ WRITE: post a new message to a channel, attributed to user\_id (must be an existing user in the app).
- `stream_send_reaction`: Send a reaction (WRITE — posts to Stream). ⚠️ WRITE: add a reaction (e.g. "like", "love") to a message, attributed to user\_id (must be an existing user).

### Your UsefulAPI plan (4)

- `stream_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stream_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Stream tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stream_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Stream (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stream_cancel_subscription`: Cancel the paid plan. Cancel every paid Stream subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stream\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Stream in Claude or ChatGPT?

Find messages that mention a topic. Read a channel and its latest messages. Follow a thread and its reactions. Check a user and their unread messages. Post a message or a reaction as a user. See [what you can do](https://usefulapi.io/stream/#uses) for the details.

### Is this an official Stream product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Stream. The server calls the Stream API with your own Stream access, so it sees only the data that your account can see.

### How do I connect Stream to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Stream by UsefulAPI** and the URL `https://stream.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Stream API key** and **Stream API secret**. Then turn on **Stream by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stream https://stream.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stream/#connect).

### How do I connect Stream to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Stream by UsefulAPI** and the URL `https://stream.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Stream API key** and **Stream API secret**. Then install **Stream by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Stream MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Stream API key** and **Stream API secret**. See [Before you connect](https://usefulapi.io/stream/#setup) for where to find them.

### Do I put my Stream key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Stream API key** and **Stream API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Stream credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Stream API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Stream.

### Can the AI change my Stream data?

Yes, if you approve it. 2 of the 13 Stream tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stream_usage_status` is free). They do not change the limits of the Stream API, which still apply. Each subscription covers this Stream server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stream_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stream_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stream_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Stream tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stream_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Stream MCP server page](https://usefulapi.io/stream/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
