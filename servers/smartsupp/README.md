# Smartsupp MCP server

> Read chats, contacts and stats; reply, add notes, assign, close and tag chats in Smartsupp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smartsupp).

- Server URL: https://smartsupp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartsupp/

## Connect Smartsupp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smartsupp by UsefulAPI, URL https://smartsupp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smartsupp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartsupp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartsupp https://smartsupp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartsupp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smartsupp by UsefulAPI' https://smartsupp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartsupp --url https://smartsupp.usefulapi.io/mcp`, then `codex mcp login smartsupp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smartsupp by UsefulAPI, URL https://smartsupp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smartsupp by UsefulAPI, URL https://smartsupp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartsupp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smartsupp API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Smartsupp → **Settings → API tokens**. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. A token carries broad access, so keep it secret.

## Example requests

- Which conversations are still open and waiting for an agent?
- Show the last 20 messages of the chat with the customer who asked about delivery.
- What was our average first response time last week?
- Assign this conversation to Anna and add an internal note with the refund details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Smartsupp server only.

## Tools (21)

### Read only (12)

- `smartsupp_list_agents`: List agents. List the support agents of the Smartsupp account with their status and roles. Use it first to find the agent ids that the write tools need.
- `smartsupp_get_agent`: Get agent. Get one support agent by id: name, role, status and whether the agent is active.
- `smartsupp_search_conversations`: Search conversations. Search chat conversations with filters (field, value, op must|must\_not|and|or; up to 15), sorting (up to 3 sort keys) and optional full-text search. Returns total, items and the `after` cursor for the next page.
- `smartsupp_find_conversation`: Find conversation by external id. Find a conversation by the external id that your own system stored for it.
- `smartsupp_get_conversation`: Get conversation. Get one conversation: status, assigned agents, tags, rating and contact. Optional extras: messages, internal notes, visitor paths and statistics.
- `smartsupp_list_conversation_messages`: List conversation messages. List the messages of one conversation, newest first by default, with an `after` cursor for older pages.
- `smartsupp_find_contact`: Find contact by email. Find a contact (a known customer) by email address.
- `smartsupp_get_contact`: Get contact. Get one contact by id: name, email, phone, properties, tags and notes.
- `smartsupp_get_visitor`: Get visitor. Get one website visitor by id, as stored in Smartsupp.
- `smartsupp_list_tags`: List tags. List the conversation tags of the account with their ids, names and colors.
- `smartsupp_get_statistics`: Get statistics. Get one chat metric for a date range: response time, first response time, time to close, new or closed conversations, or ratings.
- `smartsupp_get_office_hours`: Get office hours. Get the office hours settings of the account.

### Changes data (5)

- `smartsupp_reply_to_conversation`: Reply to conversation. Send a text reply from an agent into a conversation. The customer sees the reply when it is sent, so confirm the text first.
- `smartsupp_add_internal_note`: Add internal note. Add an internal note to a conversation. Only agents see it; the customer does not. It does not assign the conversation or change its status.
- `smartsupp_assign_conversation`: Assign conversation. Assign a conversation to one agent. Calling it again with the same agent gives the same result.
- `smartsupp_close_conversation`: Close conversation. Close a conversation. Calling it again on a closed conversation gives the same result.
- `smartsupp_tag_conversation`: Tag conversation. Attach an existing tag to a conversation (get the tag id from smartsupp\_list\_tags). Adding the same tag again changes nothing.

### Your UsefulAPI plan (4)

- `smartsupp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartsupp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smartsupp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartsupp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smartsupp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartsupp_cancel_subscription`: Cancel the paid plan. Cancel every paid Smartsupp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartsupp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smartsupp in Claude or ChatGPT?

Find chats that wait for an agent. Review a customer chat and its history. Measure first response time and chat volume. Reply to a customer and assign the chat. Tag a chat and add an internal note. See [what you can do](https://usefulapi.io/smartsupp/#uses) for the details.

### Is this an official Smartsupp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smartsupp. The server calls the Smartsupp API with your own Smartsupp access, so it sees only the data that your account can see.

### How do I connect Smartsupp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smartsupp by UsefulAPI** and the URL `https://smartsupp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Smartsupp API token**. Then turn on **Smartsupp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartsupp https://smartsupp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartsupp/#connect).

### How do I connect Smartsupp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smartsupp by UsefulAPI** and the URL `https://smartsupp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Smartsupp API token**. Then install **Smartsupp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smartsupp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Smartsupp API token**. See [Before you connect](https://usefulapi.io/smartsupp/#setup) for where to find it.

### Do I put my Smartsupp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smartsupp API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smartsupp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smartsupp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smartsupp.

### Can the AI change my Smartsupp data?

Yes, if you approve it. 5 of the 17 Smartsupp tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartsupp_usage_status` is free). They do not change the limits of the Smartsupp API, which still apply. Each subscription covers this Smartsupp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartsupp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartsupp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartsupp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smartsupp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartsupp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smartsupp MCP server page](https://usefulapi.io/smartsupp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
