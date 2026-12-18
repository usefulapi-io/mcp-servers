# Trengo MCP server

> Work tickets and messages, look up contacts and teams, pull reports, and reply, assign or close. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trengo).

- Server URL: https://trengo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trengo/

## Connect Trengo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trengo by UsefulAPI, URL https://trengo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trengo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrengo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trengo https://trengo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trengo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trengo by UsefulAPI' https://trengo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trengo --url https://trengo.usefulapi.io/mcp`, then `codex mcp login trengo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trengo by UsefulAPI, URL https://trengo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trengo by UsefulAPI, URL https://trengo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trengo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trengo personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Trengo → **Settings → Apps & integrations → Rest API** → new personal access token. It acts with your own Trengo permissions, channels and teams. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many tickets did we create and close last week?
- Show me my newest open tickets and who they are from.
- Which agent closed the most tickets this month?
- Close the ticket from Jane Smith about her late delivery.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Trengo server only.

## Tools (28)

### Read only (15)

- `trengo_list_tickets`: List tickets. List tickets (conversations) visible to the token's user, newest activity first, with channel and latest message. Filter by status, contact, assignee, channel, label, last message direction or update time.
- `trengo_list_ticket_messages`: List a ticket's messages. List the messages of one ticket — inbound, outbound and internal notes — with the contact or agent behind each.
- `trengo_get_email_message`: Get an email message. Fetch the full email behind one message of a ticket: original HTML body, from, to, subject and Message-ID. The message must be an email message.
- `trengo_list_contacts`: List or search contacts. List contacts, or search them by name, email or phone number.
- `trengo_get_contact`: Get a contact. Fetch one contact with name, email, phone and custom field data, optionally with notes.
- `trengo_list_contact_groups`: List contact groups. List the contact groups in the account — use their ids with trengo\_update\_contact.
- `trengo_list_users`: List users. List the agents (users) in the Trengo account — use their ids to assign tickets or filter.
- `trengo_list_teams`: List teams. List the teams in the account — use their ids to assign tickets to a team.
- `trengo_list_labels`: List labels. List the ticket labels (tags) in the account, for filtering tickets and reports.
- `trengo_list_ticket_results`: List ticket results. List the ticket results (closing outcomes, e.g. 'Resolved', 'Sale') that can be applied when closing a ticket.
- `trengo_list_custom_fields`: List custom fields. List the custom fields defined for tickets, contacts and profiles.
- `trengo_list_quick_replies`: List quick replies. List the saved quick replies (canned responses), optionally only the messaging or email ones — useful for drafting consistent answers.
- `trengo_get_reporting_metrics`: Get reporting metrics. Aggregate support metrics over a period: new, created, assigned, closed and reopened tickets, average first response time and average total resolution time (seconds). Filter by team, channel, label or direction.
- `trengo_get_agent_performance`: Get agent performance. Per-agent performance over a period: messages sent, notes, tickets assigned and closed, average first response and resolution times (with and without business hours).
- `trengo_get_ticket_details_report`: Get ticket details report. Per-ticket reporting rows: status, assignee, labels, first reply, first resolution and total resolution times (with and without business hours). Filter by team, channel, label, direction, status and created/closed/assigned date ranges; sort by a timing metric. For large accounts page with start\_after\_ticket\_id instead of page.

### Changes data (9)

- `trengo_create_ticket`: Create a ticket. Open a new ticket for an existing contact on a channel. Nothing is sent to the customer until you post a message with trengo\_send\_ticket\_message.
- `trengo_assign_ticket`: Assign a ticket. Assign a ticket to a user or a team, with an optional assignment note. Reversible by reassigning.
- `trengo_close_ticket`: Close a ticket. Close a ticket, optionally applying a ticket result (see trengo\_list\_ticket\_results). Reversible with trengo\_reopen\_ticket.
- `trengo_reopen_ticket`: Reopen a ticket. Reopen a closed ticket.
- `trengo_send_ticket_message`: Send a ticket message. Post a message on a ticket. With internal\_note=true it is an internal note visible only to agents. OTHERWISE IT IS DELIVERED TO THE CUSTOMER on the ticket's channel (email, WhatsApp, chat...) and cannot be recalled — confirm the text first.
- `trengo_create_contact`: Create a contact. Create a contact on a channel. The identifier is the contact's address on that channel: an email address for email channels, a phone number for WhatsApp/SMS/voice.
- `trengo_update_contact`: Update a contact. Rename a contact and/or set the contact groups it belongs to. contact\_group\_ids REPLACES the contact's groups.
- `trengo_create_board_card`: Create a board card. Create a card (e.g. a deal or task) in a stage of a Trengo board. The board id is in the board's URL in Trengo.
- `trengo_update_board_card`: Update a board card. Partially update a board card: rename it, move it to another stage, or set its users (owners) and contacts (leads). user\_ids / contact\_ids replace the current sets.

### Your UsefulAPI plan (4)

- `trengo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trengo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trengo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trengo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trengo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trengo_cancel_subscription`: Cancel the paid plan. Cancel every paid Trengo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trengo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trengo in Claude or ChatGPT?

Find open tickets and who they are from. Read a ticket and summarize the conversation. Report on ticket volume and agent performance. Look up, create or update a contact. Assign, close or reopen a ticket. Create a ticket, add a note or reply to a customer. See [what you can do](https://usefulapi.io/trengo/#uses) for the details.

### Is this an official Trengo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trengo. The server calls the Trengo API with your own Trengo access, so it sees only the data that your account can see.

### How do I connect Trengo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trengo by UsefulAPI** and the URL `https://trengo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Trengo personal access token**. Then turn on **Trengo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trengo https://trengo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trengo/#connect).

### How do I connect Trengo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trengo by UsefulAPI** and the URL `https://trengo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Trengo personal access token**. Then install **Trengo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trengo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Trengo personal access token**. See [Before you connect](https://usefulapi.io/trengo/#setup) for where to find it.

### Do I put my Trengo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trengo personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trengo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trengo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Trengo.

### Can the AI change my Trengo data?

Yes, if you approve it. 9 of the 24 Trengo tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trengo_usage_status` is free). They do not change the limits of the Trengo API, which still apply. Each subscription covers this Trengo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trengo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trengo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trengo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trengo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trengo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trengo MCP server page](https://usefulapi.io/trengo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
