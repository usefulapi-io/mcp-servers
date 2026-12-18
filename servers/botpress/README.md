# Botpress MCP server

> Read bots, logs, analytics, conversations, messages, tables and files in Botpress. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Botpress).

- Server URL: https://botpress.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/botpress/

## Connect Botpress to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Botpress by UsefulAPI, URL https://botpress.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Botpress%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbotpress.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http botpress https://botpress.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install botpress@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Botpress by UsefulAPI' https://botpress.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add botpress --url https://botpress.usefulapi.io/mcp`, then `codex mcp login botpress`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Botpress by UsefulAPI, URL https://botpress.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Botpress by UsefulAPI, URL https://botpress.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://botpress.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Personal Access Token** and **Workspace id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Botpress → **Profile settings → Personal Access Tokens**. Find the workspace id in your workspace settings (or the URL of the workspace). The token has the same access as your user. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- List my Botpress bots and show which ones have runtime issues.
- How many conversations and LLM tokens did my support bot use last week?
- Show the last 20 conversations of my bot with their messages.
- Search my bot's knowledge base for our refund policy.
- Inspect my Studio bot's instructions and preview a text edit for my approval before publishing.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Botpress server only.

## Tools (27)

### Read only (22)

- `botpress_get_account`: Get account. Show the Botpress account that owns the token (id, email, display name).
- `botpress_list_workspaces`: List workspaces. List the workspaces the token's user can access, with plan, bot count and spending limit.
- `botpress_list_workspace_members`: List workspace members. List the members of the connected workspace with their role and email.
- `botpress_list_bots`: List bots. List the bots of the connected workspace (id, name, type, deploy time). Good first call: the other tools need a bot id.
- `botpress_get_bot`: Get bot. Get one bot: name, type, deploy time, tags and the enabled state of its integrations. The signing secret and integration configuration are left out on purpose.
- `botpress_get_bot_logs`: Get bot logs. Read bot logs with level, user, conversation and message filters. Use real ISO 8601 timestamps with a timezone; times are normalized to UTC and timeStart must not be later than timeEnd.
- `botpress_get_bot_analytics`: Get bot analytics. Get usage analytics of a bot per period: users, sessions, messages, events and LLM calls, tokens and cost.
- `botpress_list_bot_issues`: List bot issues. List the grouped runtime issues (errors) of a bot with counts and last-seen time.
- `botpress_list_conversations`: List conversations. List the conversations of a bot, with channel, integration and message count. Filter by date, channel or participant.
- `botpress_get_conversation`: Get conversation. Get one conversation of a bot by id.
- `botpress_list_messages`: List messages. List the messages of a bot, for one conversation or for a date range.
- `botpress_list_users`: List users. List the end users who talked to a bot. Filter by conversation or date.
- `botpress_get_user`: Get user. Get one end user of a bot by id.
- `botpress_list_tables`: List tables. List the Tables of a bot with their schema.
- `botpress_get_table`: Get table. Get one Table with its schema, row count and indexing state.
- `botpress_find_table_rows`: Find table rows. Read rows of a Table with an optional MongoDB-like filter, text search, column selection and sorting. Read only.
- `botpress_list_files`: List files. List the files in the knowledge base of a bot (key, size, type, indexing status).
- `botpress_get_file`: Get file. Get the metadata of one file of a bot, by id or key.
- `botpress_search_files`: Search files. Semantic search over the indexed files of a bot. Returns the best matching text passages.
- `botpress_get_bot_content`: Inspect Studio bot content. Inspect authenticated Studio bot JSON in bounded pages. Returns a snapshot\_hash and observed JSON Pointer paths; follow paths to inspect workflow/instruction strings. Credential fields are omitted. Does not change or publish anything. API: official SDK getBotJson.
- `botpress_preview_bot_content_edit`: Validate and preview Studio text edits. Read-only local preview/validation of existing workflow or instruction text replacements against a fresh snapshot\_hash. Returns before/after changes and preview\_hash for user approval. No draft save, vendor compile validation or publish occurs. Only observed string paths may be edited; structure/IDs/settings/credentials cannot be changed.
- `botpress_get_content_operation`: Inspect content publish operation. Read the persistent result of a content publish in this authenticated workspace and bot. An uncertain outcome must be reconciled in Studio; never retry it with a new operation\_id.

### Changes data (1)

- `botpress_publish_bot_content_edit`: Publish approved Studio text edits. WRITE: publish exactly the approved text edits to the live Studio bot using official SDK publishFromBotJson. Obtain user approval first. Requires confirm:true, snapshot\_hash, exact preview\_hash and stable operation\_id. Rechecks current content, preserves all unedited data and prevents replay after uncertain publication. No atomic vendor conditional write: avoid simultaneous Studio edits. Hosted persistent operation storage is required. Inspect status/Studio before retrying; success requires readback of text and a changed deployment timestamp.

### Your UsefulAPI plan (4)

- `botpress_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `botpress_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Botpress tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `botpress_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Botpress (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `botpress_cancel_subscription`: Cancel the paid plan. Cancel every paid Botpress subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run botpress\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Botpress in Claude or ChatGPT?

Check the health of a bot. Read a customer conversation. Look up the rows of a bot table. Search the knowledge base files. See who has access to a workspace. See [what you can do](https://usefulapi.io/botpress/#uses) for the details.

### Is this an official Botpress product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Botpress. The server calls the Botpress API with your own Botpress access, so it sees only the data that your account can see.

### How do I connect Botpress to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Botpress by UsefulAPI** and the URL `https://botpress.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Personal Access Token** and **Workspace id**. Then turn on **Botpress by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http botpress https://botpress.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/botpress/#connect).

### How do I connect Botpress to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Botpress by UsefulAPI** and the URL `https://botpress.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Personal Access Token** and **Workspace id**. Then install **Botpress by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Botpress MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Personal Access Token** and **Workspace id**. See [Before you connect](https://usefulapi.io/botpress/#setup) for where to find them.

### Do I put my Botpress key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Personal Access Token** and **Workspace id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Botpress credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Botpress API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Botpress.

### Can the AI change my Botpress data?

Yes, if you approve it. 1 of the 23 Botpress tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`botpress_usage_status` is free). They do not change the limits of the Botpress API, which still apply. Each subscription covers this Botpress server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `botpress_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `botpress_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `botpress_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Botpress tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `botpress_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Botpress MCP server page](https://usefulapi.io/botpress/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
