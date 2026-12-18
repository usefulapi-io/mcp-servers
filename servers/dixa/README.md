# Dixa MCP server

> Read conversations, customers and queues; add notes, tags and status changes in Dixa. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dixa).

- Server URL: https://dixa.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dixa/

## Connect Dixa to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dixa by UsefulAPI, URL https://dixa.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dixa%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdixa.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dixa https://dixa.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dixa@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dixa by UsefulAPI' https://dixa.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dixa --url https://dixa.usefulapi.io/mcp`, then `codex mcp login dixa`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dixa by UsefulAPI, URL https://dixa.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dixa by UsefulAPI, URL https://dixa.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dixa.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dixa API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in the Dixa admin interface (see the Dixa developer docs on creating an API token). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which conversations mention a refund, and who is assigned to them?
- Show me the messages in conversation 12345 and any internal notes.
- Which agents are online right now, and which queues are they in?
- Add an internal note to conversation 12345 saying the customer is waiting for a callback.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dixa server only.

## Tools (35)

### Read only (26)

- `dixa_get_organization`: Get organization. Get the Dixa organization name, subdomain and details. Good first call to confirm the token works.
- `dixa_search_conversations`: Search conversations. Full-text search over conversations (subjects and message text), with highlights. Returns conversation ids for the other conversation tools.
- `dixa_get_conversation`: Get a conversation. Get one conversation by id, including its channel and requester.
- `dixa_list_conversation_messages`: List conversation messages. List all messages of a conversation, in order (customer and agent messages).
- `dixa_list_conversation_notes`: List internal notes. List the internal notes of a conversation (visible to agents only).
- `dixa_list_conversation_tags`: List conversation tags. List the tags on one conversation.
- `dixa_list_conversation_ratings`: List conversation ratings. List the latest rating (CSAT/NPS/thumbs) status of a conversation, per survey question.
- `dixa_get_conversation_activity`: Get conversation activity log. Get the activity log of one conversation (assignments, status changes, tags).
- `dixa_list_flows`: List conversation flows. List the conversation flows, optionally for one channel.
- `dixa_list_end_users`: List end users. List end users (customers), optionally filtered by email, phone or external id.
- `dixa_get_end_user`: Get an end user. Get one end user (customer) by id.
- `dixa_list_end_user_conversations`: List an end user's conversations. List the conversations of one end user (customer).
- `dixa_list_agents`: List agents. List agents and admins of the organization, optionally filtered by email or phone.
- `dixa_get_agent`: Get an agent. Get one agent or admin by id.
- `dixa_list_agents_presence`: List agent presence. List the presence status of all agents in the organization.
- `dixa_list_teams`: List teams. List the teams of the organization.
- `dixa_get_team`: Get a team. Get one team by id.
- `dixa_list_team_members`: List team members. List the agents who are members of one team.
- `dixa_list_queues`: List queues. List the queues that route conversations to agents.
- `dixa_get_queue`: Get a queue. Get one queue by id.
- `dixa_list_tags`: List tags. List the conversation tags of the organization.
- `dixa_list_custom_attributes`: List custom attribute definitions. List the custom attribute definitions (for conversations and end users).
- `dixa_list_business_hours_schedules`: List business hours schedules. List the business hours schedules.
- `dixa_get_business_hours_status`: Check if business is open. Check whether a business hours schedule is open now, or at a given time.
- `dixa_list_knowledge_collections`: List knowledge collections. List the knowledge base collections (help centers).
- `dixa_get_knowledge_article`: Get a knowledge article. Get one knowledge base article by id, with its translations.

### Changes data (5)

- `dixa_add_internal_note`: Add internal note. Add an internal note to a conversation. Internal notes are not sent to the customer.
- `dixa_close_conversation`: Close conversation. Close a conversation by id.
- `dixa_reopen_conversation`: Reopen conversation. Reopen a closed conversation.
- `dixa_tag_conversation`: Tag conversation. Add an active tag to a conversation.
- `dixa_untag_conversation`: Untag conversation. Remove a tag from a conversation.

### Your UsefulAPI plan (4)

- `dixa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dixa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dixa tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dixa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dixa (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dixa_cancel_subscription`: Cancel the paid plan. Cancel every paid Dixa subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dixa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dixa in Claude or ChatGPT?

Search conversations and read the thread. Look up a customer and their history. Check agent presence and queues. Check whether the business is open. Add a note, a tag or a status change. See [what you can do](https://usefulapi.io/dixa/#uses) for the details.

### Is this an official Dixa product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dixa. The server calls the Dixa API with your own Dixa access, so it sees only the data that your account can see.

### How do I connect Dixa to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dixa by UsefulAPI** and the URL `https://dixa.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dixa API token**. Then turn on **Dixa by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dixa https://dixa.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dixa/#connect).

### How do I connect Dixa to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dixa by UsefulAPI** and the URL `https://dixa.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dixa API token**. Then install **Dixa by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dixa MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dixa API token**. See [Before you connect](https://usefulapi.io/dixa/#setup) for where to find it.

### Do I put my Dixa key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dixa API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dixa credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dixa API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dixa.

### Can the AI change my Dixa data?

Yes, if you approve it. 5 of the 31 Dixa tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dixa_usage_status` is free). They do not change the limits of the Dixa API, which still apply. Each subscription covers this Dixa server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dixa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dixa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dixa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dixa tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dixa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dixa MCP server page](https://usefulapi.io/dixa/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
