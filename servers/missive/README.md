# Missive MCP server

> Read email/chat conversations, messages, contacts and teams; draft, send and update threads. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Missive).

- Server URL: https://missive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/missive/

## Connect Missive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Missive by UsefulAPI, URL https://missive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Missive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmissive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http missive https://missive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install missive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Missive by UsefulAPI' https://missive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add missive --url https://missive.usefulapi.io/mcp`, then `codex mcp login missive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Missive by UsefulAPI, URL https://missive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Missive by UsefulAPI, URL https://missive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://missive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Missive API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Missive → **Settings → API** (create a new token; requires a Productive plan). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me the latest conversations in my team inbox.
- What messages are in the conversation with Jane Smith?
- Which shared labels and teams do we have set up?
- Create a draft reply to Jane Smith thanking her for her order.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Missive server only.

## Tools (23)

### Read only (16)

- `missive_list_conversations`: List conversations. List conversations (email/chat threads). Missive requires EXACTLY ONE mailbox-type filter — one of inbox / assigned / closed / flagged / snoozed / trashed / all / shared\_label / team\_inbox / team\_all / organization.
- `missive_get_conversation`: Get conversation. Get a single conversation by id.
- `missive_list_conversation_messages`: List conversation messages. List the messages (emails) in a conversation.
- `missive_get_message`: Get message. Get a single message, including the full body.
- `missive_list_conversation_comments`: List conversation comments. List internal comments (team chat) on a conversation.
- `missive_list_conversation_drafts`: List conversation drafts. List draft messages on a conversation.
- `missive_list_conversation_posts`: List conversation posts. List posts (integration/app-generated items) on a conversation.
- `missive_list_contacts`: List contacts. List contacts in a contact book.
- `missive_get_contact`: Get contact. Get a single contact by id.
- `missive_list_contact_books`: List contact books. List contact books (address books).
- `missive_list_contact_groups`: List contact groups. List contact groups or organizations within a contact book.
- `missive_list_teams`: List teams. List teams in the organization(s).
- `missive_list_users`: List users. List users (team members).
- `missive_list_shared_labels`: List shared labels. List shared labels (team-shared folders/tags).
- `missive_list_organizations`: List organizations. List organizations you belong to.
- `missive_list_responses`: List responses. List canned responses / templates.

### Changes data (3)

- `missive_create_draft`: Create draft. Create a draft email/message. WARNING: setting send=true SENDS a real email immediately (send\_at schedules it) instead of saving a draft. Attach to an existing thread with `conversation`.
- `missive_update_conversation`: Update conversation. Update a conversation — assign/unassign users, add/remove shared labels, close/reopen, move to inbox, or set subject/color/team.
- `missive_create_contact`: Create contact. Create a contact in the given contact book.

### Your UsefulAPI plan (4)

- `missive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `missive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Missive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `missive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Missive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `missive_cancel_subscription`: Cancel the paid plan. Cancel every paid Missive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run missive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Missive in Claude or ChatGPT?

Catch up on the latest conversations. Read a whole conversation. Draft or send an email. Assign, label or close conversations. Find contacts and add a new one. See [what you can do](https://usefulapi.io/missive/#uses) for the details.

### Is this an official Missive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Missive. The server calls the Missive API with your own Missive access, so it sees only the data that your account can see.

### How do I connect Missive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Missive by UsefulAPI** and the URL `https://missive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Missive API token**. Then turn on **Missive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http missive https://missive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/missive/#connect).

### How do I connect Missive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Missive by UsefulAPI** and the URL `https://missive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Missive API token**. Then install **Missive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Missive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Missive API token**. See [Before you connect](https://usefulapi.io/missive/#setup) for where to find it.

### Do I put my Missive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Missive API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Missive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Missive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Missive.

### Can the AI change my Missive data?

Yes, if you approve it. 3 of the 19 Missive tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`missive_usage_status` is free). They do not change the limits of the Missive API, which still apply. Each subscription covers this Missive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `missive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `missive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `missive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Missive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `missive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Missive MCP server page](https://usefulapi.io/missive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
