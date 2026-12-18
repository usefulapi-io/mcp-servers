# Textline MCP server

> Read Textline conversations, contacts and reports; send a text, add notes, resolve or transfer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Textline).

- Server URL: https://textline.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/textline/

## Connect Textline to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Textline by UsefulAPI, URL https://textline.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Textline%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftextline.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http textline https://textline.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install textline@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Textline by UsefulAPI' https://textline.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add textline --url https://textline.usefulapi.io/mcp`, then `codex mcp login textline`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Textline by UsefulAPI, URL https://textline.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Textline by UsefulAPI, URL https://textline.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://textline.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Textline API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Textline go to **Settings → Tools & Integrations → Developer API** and copy the **access token**. API access depends on your Textline plan. The server acts as the agent the token belongs to and sees only what that agent may see. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which text conversations are still open in my main inbox?
- Show the conversation with the number 555-0100.
- Who are the agents on my team and who is on call?
- Add an internal note to the conversation with Jane Smith: needs a quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Textline server only.

## Tools (27)

### Read only (17)

- `textline_list_conversations`: List conversations. List conversations (one per contact) in a department of the Textline shared inbox, with the contact and resolved status. Optional keyword search.
- `textline_get_conversation`: Get conversation messages. Retrieve one conversation and its posts (messages in and out, internal whispers, resolve/transfer events), newest page first. Page with page/page\_size or with before\_uuid/after\_uuid (a post uuid).
- `textline_get_conversation_by_phone`: Get conversation by phone number. Retrieve the conversation with a phone number (in a department) and its posts (messages).
- `textline_list_customers`: Search contacts. List or search contacts (customers) in the Textline address book: name, phone, email, tags, notes, custom fields, consent and reachability.
- `textline_get_customer`: Get contact. Retrieve one contact (customer) from the address book by UUID.
- `textline_get_customer_by_phone`: Get contact by phone number. Retrieve one contact (customer) from the address book by phone number.
- `textline_list_custom_fields`: List contact custom fields. List the address book's custom fields (name, data type, UUID). Use the UUIDs with textline\_update\_customer.
- `textline_list_saved_searches`: List saved searches. List the address book's saved searches (contact segments) with name, description and UUID.
- `textline_get_organization`: Get organization. Retrieve the organization (account) name, optionally with its departments and agents.
- `textline_list_departments`: List departments. List the departments (groups / inbox phone lines) the token's agent can see: name, UUID, phone number, type (sms, facebook, smart\_sms) and member agent UUIDs.
- `textline_list_agents`: List agents. List the agents (users) in the organization: name, email, UUID, permission level, availability and department UUIDs.
- `textline_get_agent`: Get agent. Retrieve one agent (user) by UUID or email: name, permission level, availability (on\_call) and departments.
- `textline_list_dispositions`: List dispositions. List the dispositions (resolution reasons) set up in the account, optionally for one department. Use a UUID with textline\_resolve\_conversation.
- `textline_list_surveys`: List surveys. List surveys (NPS, CSAT, custom) with their type and UUID.
- `textline_list_survey_responses`: List survey responses. List the responses to one survey (ratings, follow-up text, contact, tags). Default: the last 30 days.
- `textline_report_conversations`: Report conversations by date. Reporting API: list a department's conversations filtered by created/updated time, resolved, archived or blocked, with total\_records. To get the next page pass the returned next.search\_uuid, next.page and next.page\_size exactly (the same filters are kept). Then use textline\_report\_posts per conversation.
- `textline_report_posts`: Report posts of a conversation. Reporting API: list all posts (messages, whispers) of one conversation with creator, thread, first-response flags, filtered by created time, with total\_records. To get the next page pass the returned next.search\_uuid, next.page and next.page\_size exactly.

### Changes data (6)

- `textline_send_message`: Send SMS message. SENDS A REAL SMS/MMS to ONE contact from your Textline number — the customer receives it immediately and it cannot be unsent; it consumes message credits. Address it by conversation\_uuid or by phone\_number (+ optional department). Confirm the recipient and text with the user first. One recipient per call; no bulk sends.
- `textline_add_whisper`: Add internal note (whisper). WRITE: add an internal whisper (a note only your agents see, never sent to the customer) to a conversation, by conversation\_uuid or phone\_number. POST /api/conversation/{uuid}.json or POST /api/conversations.json with a whisper.
- `textline_resolve_conversation`: Resolve conversation. WRITE: mark a conversation resolved (closed), optionally with a disposition from textline\_list\_dispositions. Nothing is sent to the customer.
- `textline_transfer_conversation`: Transfer conversation. WRITE: assign a conversation to another agent of the same department, by agent UUID or email (one of them). Nothing is sent to the customer.
- `textline_create_customer`: Create contact. WRITE: add a contact (customer) to the Textline address book. Sends nothing to the contact.
- `textline_update_customer`: Update contact. WRITE: update a contact's name, email, notes, tags (add, remove or replace) or custom fields (by custom-field UUID from textline\_list\_custom\_fields). Overwrites the fields you pass; sends nothing to the contact.

### Your UsefulAPI plan (4)

- `textline_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `textline_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Textline tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `textline_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Textline (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `textline_cancel_subscription`: Cancel the paid plan. Cancel every paid Textline subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run textline\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Textline in Claude or ChatGPT?

Find open conversations in an inbox. Read the conversation with a phone number. Look up contacts, agents and survey answers. Report on conversations in a date range. Reply, add a note, resolve or hand over a conversation. Add or update a contact in the address book. See [what you can do](https://usefulapi.io/textline/#uses) for the details.

### Is this an official Textline product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Textline. The server calls the Textline API with your own Textline access, so it sees only the data that your account can see.

### How do I connect Textline to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Textline by UsefulAPI** and the URL `https://textline.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Textline API access token**. Then turn on **Textline by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http textline https://textline.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/textline/#connect).

### How do I connect Textline to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Textline by UsefulAPI** and the URL `https://textline.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Textline API access token**. Then install **Textline by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Textline MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Textline API access token**. See [Before you connect](https://usefulapi.io/textline/#setup) for where to find it.

### Do I put my Textline key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Textline API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Textline credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Textline API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Textline.

### Can the AI change my Textline data?

Yes, if you approve it. 6 of the 23 Textline tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`textline_usage_status` is free). They do not change the limits of the Textline API, which still apply. Each subscription covers this Textline server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `textline_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `textline_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `textline_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Textline tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `textline_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Textline MCP server page](https://usefulapi.io/textline/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
