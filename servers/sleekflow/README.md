# SleekFlow MCP server

> Read chats, contacts, teams and broadcasts; send messages and notes, and manage labels in SleekFlow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SleekFlow).

- Server URL: https://sleekflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sleekflow/

## Connect SleekFlow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SleekFlow by UsefulAPI, URL https://sleekflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SleekFlow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsleekflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sleekflow https://sleekflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sleekflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SleekFlow by UsefulAPI' https://sleekflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sleekflow --url https://sleekflow.usefulapi.io/mcp`, then `codex mcp login sleekflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SleekFlow by UsefulAPI, URL https://sleekflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SleekFlow by UsefulAPI, URL https://sleekflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sleekflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SleekFlow Platform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SleekFlow → **Channels → Add integrations → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which open conversations are unread, and who is assigned to them?
- Show me the last 20 messages in the conversation with this customer.
- Add a 'VIP' label to this contact and assign the conversation to Sam.
- How many conversations did we have per day last week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SleekFlow server only.

## Tools (29)

### Read only (18)

- `sleekflow_list_contacts`: List contacts. List contacts with their profile fields, labels and lists. Filter by phone, email or name.
- `sleekflow_get_contact`: Get a contact. Get one contact by user profile id, with all profile fields.
- `sleekflow_list_conversations`: List conversations. List inbox conversations with status, assignee, channel and last update. Good first call to find open or unread chats. A repeat call within 1 second can return HTTP 400 'Server busy': wait 1 second, then call again.
- `sleekflow_get_conversation`: Get a conversation. Get one conversation: contact, status, assignee and channel.
- `sleekflow_list_messages`: List messages in a conversation. List the messages of one conversation. Filter by time with start\_timestamp and end\_timestamp (Unix seconds).
- `sleekflow_search_messages`: Search messages. Search messages across all conversations by keyword, channel or status.
- `sleekflow_list_channels`: List connected channels. List the messaging channels connected to the account (WhatsApp, Messenger, LINE, WeChat, web and others).
- `sleekflow_list_staff`: List staff. List staff members, optionally one team's members.
- `sleekflow_get_staff`: Get a staff member. Get one staff member: name, role, status and teams.
- `sleekflow_list_teams`: List teams. List all teams in the account.
- `sleekflow_get_team`: Get a team. Get one team and its members.
- `sleekflow_list_labels`: List labels. List the contact labels (hashtags) and their colors.
- `sleekflow_list_contact_lists`: List contact lists. List contact lists (groups of contacts).
- `sleekflow_get_contact_list`: Get a contact list. Get one contact list and its details.
- `sleekflow_list_broadcasts`: List broadcasts. List broadcast campaigns, optionally by name.
- `sleekflow_get_broadcast`: Get a broadcast. Get one broadcast campaign and its details.
- `sleekflow_get_broadcast_recipients`: List broadcast recipients. List the recipients of one broadcast with their delivery status.
- `sleekflow_get_analytics`: Get conversation analytics. Get conversation analytics data for a date range.

### Changes data (7)

- `sleekflow_send_message`: Send a message to a contact. Send a text message to a customer through a connected channel. The customer receives it: confirm the text and recipient first. Outside WhatsApp's 24-hour window only an approved template works. Phone numbers: international format, no '+'.
- `sleekflow_send_internal_note`: Add an internal note. Add an internal note to a conversation. The customer does not see it. Optional staff\_user\_id posts the note as that staff member.
- `sleekflow_add_or_update_contacts`: Add or update contacts. Create contacts, or update them when the phone number already exists. Send one or more contacts.
- `sleekflow_update_contact`: Update a contact. Change one contact's name, phone or email, or add and remove labels. Fields you leave out stay as they are.
- `sleekflow_assign_conversation`: Assign a conversation. Assign a conversation to a staff member. Pass staff\_id 'unassigned' to remove the assignee.
- `sleekflow_add_contacts_to_list`: Add contacts to a list. Add contacts to one contact list.
- `sleekflow_create_labels`: Create labels. Create one or more contact labels with a color: blue, pink, yellow, green, red, purple, grey or cyan.

### Your UsefulAPI plan (4)

- `sleekflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sleekflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SleekFlow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sleekflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SleekFlow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sleekflow_cancel_subscription`: Cancel the paid plan. Cancel every paid SleekFlow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sleekflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SleekFlow in Claude or ChatGPT?

Find open conversations and who holds them. Read the latest messages with a customer. Check conversation analytics and broadcast delivery. Add or update a contact and label it. Reply to a customer with a text message. See [what you can do](https://usefulapi.io/sleekflow/#uses) for the details.

### Is this an official SleekFlow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SleekFlow. The server calls the SleekFlow API with your own SleekFlow access, so it sees only the data that your account can see.

### How do I connect SleekFlow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SleekFlow by UsefulAPI** and the URL `https://sleekflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SleekFlow Platform API key**. Then turn on **SleekFlow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sleekflow https://sleekflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sleekflow/#connect).

### How do I connect SleekFlow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SleekFlow by UsefulAPI** and the URL `https://sleekflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SleekFlow Platform API key**. Then install **SleekFlow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SleekFlow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SleekFlow Platform API key**. See [Before you connect](https://usefulapi.io/sleekflow/#setup) for where to find it.

### Do I put my SleekFlow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SleekFlow Platform API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SleekFlow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SleekFlow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SleekFlow.

### Can the AI change my SleekFlow data?

Yes, if you approve it. 7 of the 25 SleekFlow tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sleekflow_usage_status` is free). They do not change the limits of the SleekFlow API, which still apply. Each subscription covers this SleekFlow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sleekflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sleekflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sleekflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SleekFlow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sleekflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SleekFlow MCP server page](https://usefulapi.io/sleekflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
