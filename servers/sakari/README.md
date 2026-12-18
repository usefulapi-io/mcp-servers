# Sakari MCP server

> Manage Sakari SMS contacts, conversations, templates and campaigns, and send texts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sakari).

- Server URL: https://sakari.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sakari/

## Connect Sakari to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sakari by UsefulAPI, URL https://sakari.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sakari%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsakari.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sakari https://sakari.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sakari@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sakari by UsefulAPI' https://sakari.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sakari --url https://sakari.usefulapi.io/mcp`, then `codex mcp login sakari`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sakari by UsefulAPI, URL https://sakari.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sakari by UsefulAPI, URL https://sakari.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sakari.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id**, **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find all three in hub.sakari.io: click the **cog icon** (top right) and scroll to **API Credentials** (click Request Credentials if none are shown). The credentials act on your whole Sakari account, including sending texts that cost balance. They are used only to call the Sakari API on your behalf and are never shown to anyone.

## Example requests

- Which conversations in my Sakari inbox have unread messages?
- How many text messages did we send this week and what is my balance?
- Find the contact with mobile ending 4421 and show our last messages.
- Draft and send a reminder text to contact 63f1 (after I confirm the wording).

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Sakari server only.

## Tools (27)

### Read only (18)

- `sakari_get_account`: Get account. The Sakari account these credentials belong to: name, plan, balance, default country, business info and options. API credentials are never returned.
- `sakari_get_balance`: Get account balance. Prepaid balance, default country, remaining segments and the price per segment.
- `sakari_list_contacts`: List contacts. List or search contacts (partial matches on name, mobile or email; filter by tag).
- `sakari_get_contact`: Get contact. One contact by id: name, mobile (with validity and line type), email, lists, attributes, opt-in and blocked state.
- `sakari_list_messages`: List messages. List messages (sent and received) with status, segments, price and timestamps; filter by contact or conversation.
- `sakari_get_message`: Get message. One message by id: text, direction, status, segments, price, error.
- `sakari_list_conversations`: List conversations. List conversations (the inbox): contact, last message, unread count, open or closed.
- `sakari_get_conversation`: Get conversation. One conversation by id. Use sakari\_list\_messages with conversation\_id for its messages.
- `sakari_list_templates`: List templates. List reusable message templates.
- `sakari_get_template`: Get template. One message template by id.
- `sakari_list_campaigns`: List campaigns. List message campaigns with schedule, template, status and reporting.
- `sakari_get_campaign`: Get campaign. One campaign by id.
- `sakari_list_calls`: List calls. Call history (voice) with direction, status, duration and contact; filter by contact, conversation, direction, status or date range.
- `sakari_get_call`: Get call. One call history record by id.
- `sakari_list_links`: List tracked links. Shortened tracked links with destination, short URL and click stats.
- `sakari_list_forms`: List lead forms. Lead capture forms with active state, impressions and conversions.
- `sakari_list_webhooks`: List webhooks. Active webhook subscriptions (message event notifications).
- `sakari_list_autoresponders`: List autoresponders. Autoresponders (automatic replies) configured on the account.

### Changes data (5)

- `sakari_create_contact`: Create contact. WRITE: create a contact. If a contact with the same mobile number exists, merge\_strategy decides what happens (append, core or remove, per Sakari). A contact is not opted in to messages by this call.
- `sakari_update_contact`: Update contact. WRITE: change a contact's name, email or mobile. Sakari's update replaces the contact, so this reads the current contact first and sends it back whole (lists, opt-in, blocked, attributes) with only your changes applied.
- `sakari_send_message`: Send text message. WRITE: SEND REAL TEXT MESSAGES that cost account balance and cannot be recalled. Recipients: phone numbers (international format), existing contact ids, or conversation ids (max 100 in total). Only text people who opted in; Sakari enforces TCPA/CTIA rules and the sender is responsible. Confirm the recipients and the text with the user first. Placeholders like {{firstName}} are filled per contact.
- `sakari_close_conversation`: Close conversation. WRITE: mark a conversation closed in the Sakari inbox (a new inbound message reopens it).
- `sakari_create_template`: Create template. WRITE: create a reusable SMS template (does not send anything).

### Your UsefulAPI plan (4)

- `sakari_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sakari_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sakari tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sakari_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sakari (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sakari_cancel_subscription`: Cancel the paid plan. Cancel every paid Sakari subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sakari\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sakari in Claude or ChatGPT?

Find conversations with unread messages. Check sent messages, campaigns and your balance. Find a contact and your last messages with them. Send a text message. Add or update a contact. Close a conversation or save a message template. See [what you can do](https://usefulapi.io/sakari/#uses) for the details.

### Is this an official Sakari product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sakari. The server calls the Sakari API with your own Sakari access, so it sees only the data that your account can see.

### How do I connect Sakari to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sakari by UsefulAPI** and the URL `https://sakari.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account id**, **Client id** and **Client secret**. Then turn on **Sakari by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sakari https://sakari.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sakari/#connect).

### How do I connect Sakari to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sakari by UsefulAPI** and the URL `https://sakari.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account id**, **Client id** and **Client secret**. Then install **Sakari by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sakari MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account id**, **Client id** and **Client secret**. See [Before you connect](https://usefulapi.io/sakari/#setup) for where to find them.

### Do I put my Sakari key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account id**, **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sakari credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sakari API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sakari.

### Can the AI change my Sakari data?

Yes, if you approve it. 5 of the 23 Sakari tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sakari_usage_status` is free). They do not change the limits of the Sakari API, which still apply. Each subscription covers this Sakari server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sakari_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sakari_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sakari_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sakari tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sakari_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sakari MCP server page](https://usefulapi.io/sakari/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
