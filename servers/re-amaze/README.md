# Re:amaze MCP server

> Manage Re:amaze conversations, messages, contacts and help articles. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Re:amaze).

- Server URL: https://re-amaze.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/re-amaze/

## Connect Re:amaze to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Re:amaze by UsefulAPI, URL https://re-amaze.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Re%3Aamaze%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fre-amaze.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http re-amaze https://re-amaze.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install re-amaze@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Re:amaze by UsefulAPI' https://re-amaze.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add re-amaze --url https://re-amaze.usefulapi.io/mcp`, then `codex mcp login re-amaze`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Re:amaze by UsefulAPI, URL https://re-amaze.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Re:amaze by UsefulAPI, URL https://re-amaze.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://re-amaze.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Re:amaze API token**, **Re:amaze login email** and **Re:amaze brand**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Re:amaze → **Settings → Developer → API Token**. The brand is the subdomain in `yourbrand.reamaze.io`.

## Example requests

- Show me the open support conversations from the last 3 days.
- What was our conversation volume and response time last month?
- Find the conversations from customer jane.smith@example.com.
- Show the messages in our most recently updated open support conversation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Re:amaze server only.

## Tools (28)

### Read only (16)

- `reamaze_list_conversations`: List conversations. List/search conversations (support tickets). All filters optional; returns a page of conversations.
- `reamaze_get_conversation`: Get conversation. Get a single conversation by its slug.
- `reamaze_list_messages`: List messages. List messages. If `conversation` (a slug) is given, list that conversation's messages (GET /conversations/{slug}/messages); otherwise list messages across the brand (GET /messages). All other filters optional. Re:amaze REST.
- `reamaze_list_contacts`: List contacts. List/search contacts (customers). All filters optional; returns a page of contacts.
- `reamaze_get_contact`: Get contact. Get a single contact (customer) by identifier (email or id).
- `reamaze_list_articles`: List articles. List/search help-center (knowledge-base) articles. All filters optional.
- `reamaze_get_article`: Get article. Get a single help-center article by its slug.
- `reamaze_list_staff`: List staff. List staff (agent) accounts on the brand.
- `reamaze_list_channels`: List channels. List channels (inboxes: email, chat, social, etc.). Channel slugs are used as `category` filters.
- `reamaze_get_channel`: Get channel. Get a single channel by its slug.
- `reamaze_report_volume`: Report: volume. Get the conversation-volume report (counts over time). Both dates optional.
- `reamaze_report_response_time`: Report: response time. Get the response-time report (how quickly conversations were answered). Both dates optional.
- `reamaze_list_contact_notes`: List contact notes. List all internal notes on a contact, by email or phone. The vendor has no paging for notes, so the reply keeps whole notes that fit the size limit. If next is set, call again with the same identifier, next.after (when set) and next.skip.
- `reamaze_list_response_templates`: List response templates. List saved reply templates, optionally searched by keywords `q`. Long bodies are shortened: get one by id for the full body (a very long body comes in parts, see reamaze\_get\_response\_template). If next is set, call again with the same q, next.page and next.skip. The docs do not state the page size, so otherwise call page 2, 3, ... until the list is empty.
- `reamaze_get_response_template`: Get response template. Get one response template (saved reply) by id, with its body. A body too big for one reply comes in parts: if next is set, call again with the same id, next.offset and next.digest until next is absent. A changed body is refused, so start again without offset.
- `reamaze_list_satisfaction_ratings`: List satisfaction ratings. List customer satisfaction ratings (1-5), newest first. All filters optional. Needs the access\_reports permission.

### Changes data (8)

- `reamaze_create_conversation`: Create conversation. Create a new conversation (support ticket) with its first message.
- `reamaze_reply_conversation`: Reply to conversation. Add a message to an existing conversation — a customer-facing reply or an internal note.
- `reamaze_update_conversation`: Update conversation. Update fields on an existing conversation (subject, status, tags, assignee). Only provided fields change.
- `reamaze_create_contact`: Create contact. Create a new contact (customer).
- `reamaze_update_contact`: Update contact. Update fields on an existing contact. Only provided fields change.
- `reamaze_create_contact_note`: Create contact note. WRITE: add an internal note to a contact, by email or phone. Ask the user before adding a note.
- `reamaze_create_article`: Create article. WRITE: create a help-center article. Status defaults to draft; use published only when the user asks to publish. Ask the user before creating or publishing. Re:amaze REST: POST /articles (the topic goes in topic\_id).
- `reamaze_update_article`: Update article. WRITE: update a help-center article by slug. Only provided fields change. Ask the user before changing a live article or publishing one.

### Your UsefulAPI plan (4)

- `re_amaze_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `re_amaze_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Re:amaze tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `re_amaze_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Re:amaze (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `re_amaze_cancel_subscription`: Cancel the paid plan. Cancel every paid Re:amaze subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run re\_amaze\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Re:amaze in Claude or ChatGPT?

Review conversations of a channel and read their messages. Check conversation volume and response time. Look up, add or update a customer. Reply to a conversation or start a new one. Change a conversation's status, tags or assignee. Find a help-center article. See [what you can do](https://usefulapi.io/re-amaze/#uses) for the details.

### Is this an official Re:amaze product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Re:amaze. The server calls the Re:amaze API with your own Re:amaze access, so it sees only the data that your account can see.

### How do I connect Re:amaze to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Re:amaze by UsefulAPI** and the URL `https://re-amaze.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Re:amaze API token**, **Re:amaze login email** and **Re:amaze brand**. Then turn on **Re:amaze by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http re-amaze https://re-amaze.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/re-amaze/#connect).

### How do I connect Re:amaze to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Re:amaze by UsefulAPI** and the URL `https://re-amaze.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Re:amaze API token**, **Re:amaze login email** and **Re:amaze brand**. Then install **Re:amaze by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Re:amaze MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Re:amaze API token**, **Re:amaze login email** and **Re:amaze brand**. See [Before you connect](https://usefulapi.io/re-amaze/#setup) for where to find them.

### Do I put my Re:amaze key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Re:amaze API token**, **Re:amaze login email** and **Re:amaze brand**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Re:amaze credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Re:amaze API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Re:amaze.

### Can the AI change my Re:amaze data?

Yes, if you approve it. 8 of the 24 Re:amaze tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`re_amaze_usage_status` is free). They do not change the limits of the Re:amaze API, which still apply. Each subscription covers this Re:amaze server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `re_amaze_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `re_amaze_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `re_amaze_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Re:amaze tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `re_amaze_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Re:amaze MCP server page](https://usefulapi.io/re-amaze/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
