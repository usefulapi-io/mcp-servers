# Channel Talk MCP server

> Read customer chats and messages; send replies, assign and close chats in Channel Talk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Channel Talk).

- Server URL: https://channel-talk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/channel-talk/

## Connect Channel Talk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Channel Talk by UsefulAPI, URL https://channel-talk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Channel%20Talk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchannel-talk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http channel-talk https://channel-talk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install channel-talk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Channel Talk by UsefulAPI' https://channel-talk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add channel-talk --url https://channel-talk.usefulapi.io/mcp`, then `codex mcp login channel-talk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Channel Talk by UsefulAPI, URL https://channel-talk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Channel Talk by UsefulAPI, URL https://channel-talk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://channel-talk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Channel Talk access key** and **Channel Talk access secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the pair in Channel Talk under **Settings → API key management**. The secret is shown only once, when you create it. The keys are used only to call the Open API on your behalf and to derive a private account id.

## Example requests

- Which customer chats are still open in our channel?
- Show me the messages in the chat with the customer who asked about billing.
- Assign this chat to the support manager and reply that we are looking into it.
- List our managers and groups so I can route the open chats.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Channel Talk server only.

## Tools (20)

### Read only (12)

- `channeltalk_get_channel`: Get the channel. Get the Channel Talk channel this key belongs to (name, id, plan details). Good first call to check the connection.
- `channeltalk_list_user_chats`: List user chats. List customer chats (user chats), optionally filtered by state (opened, closed, snoozed, queued, initial, missed) and by a time range.
- `channeltalk_get_user_chat`: Get a user chat. Get one customer chat by id. Optionally include the read bookmark or the participant sessions.
- `channeltalk_list_user_chat_messages`: List messages in a user chat. List the messages of one customer chat, with paging by cursor or by a time range.
- `channeltalk_get_message_file_url`: Get a message file download URL. Get a download URL for a file attached to a message in a user chat. Pass the file key from the message.
- `channeltalk_list_managers`: List managers. List the managers (operators, agents) of the channel. Use the manager id to assign chats.
- `channeltalk_get_manager`: Get a manager. Get one manager by id.
- `channeltalk_list_groups`: List groups. List the groups (team inboxes) of the channel.
- `channeltalk_get_group`: Get a group. Get one group by id.
- `channeltalk_get_user`: Get a user. Get one customer (user) by user id.
- `channeltalk_get_user_by_member_id`: Get a user by member id. Get one customer by your own member id (the id you use in your system, set when the user was created).
- `channeltalk_list_chat_tags`: List chat tags. List the chat tags defined for the channel.

### Changes data (4)

- `channeltalk_send_message`: Send a message in a user chat. Send a plain-text message to the customer in one chat. The customer sees it at once; this cannot be undone. Use only when the user asked for this reply.
- `channeltalk_assign_user_chat`: Assign a user chat to a manager. Assign one customer chat to a manager. Repeating the same assignment has no further effect.
- `channeltalk_unassign_user_chat`: Unassign a user chat. Remove the manager from one customer chat. Repeating the call has no further effect.
- `channeltalk_close_user_chat`: Close a user chat. Close one customer chat. Closing a chat that is already closed has no further effect.

### Your UsefulAPI plan (4)

- `channeltalk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `channeltalk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Channel Talk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `channeltalk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Channel Talk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `channeltalk_cancel_subscription`: Cancel the paid plan. Cancel every paid Channel Talk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run channeltalk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Channel Talk in Claude or ChatGPT?

Review open customer chats. Look up a customer by member id. Route a chat to a manager. Send a reply to a customer. Close a resolved chat. See [what you can do](https://usefulapi.io/channel-talk/#uses) for the details.

### Is this an official Channel Talk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Channel Talk. The server calls the Channel Talk API with your own Channel Talk access, so it sees only the data that your account can see.

### How do I connect Channel Talk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Channel Talk by UsefulAPI** and the URL `https://channel-talk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Channel Talk access key** and **Channel Talk access secret**. Then turn on **Channel Talk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http channel-talk https://channel-talk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/channel-talk/#connect).

### How do I connect Channel Talk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Channel Talk by UsefulAPI** and the URL `https://channel-talk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Channel Talk access key** and **Channel Talk access secret**. Then install **Channel Talk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Channel Talk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Channel Talk access key** and **Channel Talk access secret**. See [Before you connect](https://usefulapi.io/channel-talk/#setup) for where to find them.

### Do I put my Channel Talk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Channel Talk access key** and **Channel Talk access secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Channel Talk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Channel Talk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Channel Talk.

### Can the AI change my Channel Talk data?

Yes, if you approve it. 4 of the 16 Channel Talk tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`channeltalk_usage_status` is free). They do not change the limits of the Channel Talk API, which still apply. Each subscription covers this Channel Talk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `channeltalk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `channeltalk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `channeltalk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Channel Talk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `channeltalk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Channel Talk MCP server page](https://usefulapi.io/channel-talk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
