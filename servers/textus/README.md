# TextUs MCP server

> Read texts, contacts, campaigns and opt-outs; send SMS, add contacts and notes in TextUs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TextUs).

- Server URL: https://textus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/textus/

## Connect TextUs to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TextUs by UsefulAPI, URL https://textus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TextUs%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftextus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http textus https://textus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install textus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TextUs by UsefulAPI' https://textus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add textus --url https://textus.usefulapi.io/mcp`, then `codex mcp login textus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TextUs by UsefulAPI, URL https://textus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TextUs by UsefulAPI, URL https://textus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://textus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TextUs API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In TextUs open your user icon → **Profile → Advanced user settings → API Tokens**, then click **Create Token**. A token has the same access as your user and can send real text messages. Delete the token in TextUs at any time to revoke access.

## Example requests

- Show me the unread conversations in my TextUs inbox.
- Find the conversation with +1 303 555 1234 and summarize the last 10 messages.
- How did my last campaign perform? Show delivery and reply counts.
- Which phone numbers opted out in the last batch?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this TextUs server only.

## Tools (28)

### Read only (21)

- `textus_get_profile`: Get my profile. Get the profile of the user who owns the API token, including account memberships and roles.
- `textus_list_accounts`: List accounts. List the TextUs accounts the user belongs to, with phone numbers and role. Most other tools need an account `slug` from here.
- `textus_get_account`: Get an account. Get one account by slug: name, phone numbers, type and links.
- `textus_list_account_users`: List account users. List the users who belong to an account.
- `textus_list_contacts`: List or search contacts. List contacts of an account in alphabetical order. Use `q` to search by name or phone number. Pass a saved `contact_filter` slug for a saved view (default `all`).
- `textus_list_contact_filters`: List contact filters. List the saved contact filters (views) of an account.
- `textus_get_contact`: Get a contact. Get all known data about one contact: name, phone numbers, custom data and tags.
- `textus_list_contact_notes`: List contact notes. List the notes users wrote about a contact.
- `textus_list_conversation_filters`: List conversation filters. List the conversation filters (inbox views such as unread, mine, closed) of an account, with unread counts.
- `textus_list_conversations`: List or search conversations. List conversations in an inbox view, newest message first. Use filter `search` with `q` (a phone number or text) to find a conversation.
- `textus_get_conversation`: Get a conversation. Get one conversation: contact, assigned users, state and last message.
- `textus_get_conversation_timeline`: Get conversation timeline. Get the messages and events of a conversation, newest first. Messages include direction, body and delivery state.
- `textus_get_conversation_stats`: Get conversation stats. Get stats for one conversation: start time, engagement grade and outbound delivery percentage.
- `textus_list_campaign_filters`: List campaign filters. List the campaign views of an account (for example mine, all).
- `textus_list_campaigns`: List campaigns. List campaigns (bulk messages) in a campaign view, ordered by scheduled time, with title, body and state.
- `textus_get_campaign`: Get a campaign. Get one campaign: message body, state, schedule and recipient counts.
- `textus_get_campaign_analytics`: Get campaign analytics. Get aggregated statistics (campaigns sent, recipients, delivery) for all campaigns of an account.
- `textus_list_groups`: List groups. List contact groups in a group folder (`mine` or account groups). Use `q` to search group names.
- `textus_list_group_contacts`: List group contacts. List the contacts that belong to a group.
- `textus_list_opt_outs`: List opt-outs. List phone numbers that opted out of messages for an account. Use `q` for a partial search (3 digits or more).
- `textus_list_saved_replies`: List saved replies. List the canned message bodies a user saved.

### Changes data (3)

- `textus_send_message`: Send a text message. WRITE: sends a REAL SMS from the account's number to one or more recipients. It cannot be undone and is never retried. Show the user the recipients and text first, then call with confirm=true.
- `textus_create_contact`: Create a contact. WRITE: creates a new contact in an account.
- `textus_add_contact_note`: Add a contact note. WRITE: adds an internal note to a contact. The contact does not see it.

### Your UsefulAPI plan (4)

- `textus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `textus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TextUs tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `textus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TextUs (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `textus_cancel_subscription`: Cancel the paid plan. Cancel every paid TextUs subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run textus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TextUs in Claude or ChatGPT?

Catch up on the unread conversations in an inbox. Find a contact by phone number and review the history. Review how a bulk message campaign performed. Check which phone numbers opted out before a send. Add a new lead as a contact and record a note. See [what you can do](https://usefulapi.io/textus/#uses) for the details.

### Is this an official TextUs product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TextUs. The server calls the TextUs API with your own TextUs access, so it sees only the data that your account can see.

### How do I connect TextUs to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TextUs by UsefulAPI** and the URL `https://textus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TextUs API token**. Then turn on **TextUs by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http textus https://textus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/textus/#connect).

### How do I connect TextUs to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TextUs by UsefulAPI** and the URL `https://textus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TextUs API token**. Then install **TextUs by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TextUs MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TextUs API token**. See [Before you connect](https://usefulapi.io/textus/#setup) for where to find it.

### Do I put my TextUs key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TextUs API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TextUs credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TextUs API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TextUs.

### Can the AI change my TextUs data?

Yes, if you approve it. 3 of the 24 TextUs tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`textus_usage_status` is free). They do not change the limits of the TextUs API, which still apply. Each subscription covers this TextUs server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `textus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `textus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `textus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TextUs tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `textus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TextUs MCP server page](https://usefulapi.io/textus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
