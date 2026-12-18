# Helpwise MCP server

> Read Helpwise conversations, contacts, tags and reports; note, tag, assign, close; send one email. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Helpwise).

- Server URL: https://helpwise.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/helpwise/

## Connect Helpwise to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Helpwise by UsefulAPI, URL https://helpwise.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Helpwise%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhelpwise.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http helpwise https://helpwise.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install helpwise@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Helpwise by UsefulAPI' https://helpwise.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add helpwise --url https://helpwise.usefulapi.io/mcp`, then `codex mcp login helpwise`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Helpwise by UsefulAPI, URL https://helpwise.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Helpwise by UsefulAPI, URL https://helpwise.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://helpwise.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpwise API key** and **Helpwise API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Helpwise under **Settings → Integrations → API** (the API needs a plan that includes API access, Premium and up). Your key and secret are used only to call the Helpwise API on your behalf; they are never shown to anyone.

## Example requests

- How many conversations did we receive and close last week?
- Show the newest conversations and whether each is open or closed.
- Find the contact Jane Smith and her recent conversations.
- Show the messages and internal notes in my newest support conversation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Helpwise server only.

## Tools (25)

### Read only (12)

- `helpwise_list_conversations`: List conversations. List conversations (threads) of one or more inboxes, newest first, with subject, snippet, tags, assignee, read/starred/closed flags and contact. Pick the folder with `folder` (default: all). Page with `next_page_token`. Inbox ids come from helpwise\_list\_inboxes.
- `helpwise_get_conversation`: Get conversation. One conversation with its messages, notes, drafts, assignment and contacts. Page long conversations with `page_token` from the previous reply.
- `helpwise_list_contacts`: List contacts. List contacts (name, company, job title, emails, phones, id). Page with limit and offset.
- `helpwise_search_contacts`: Search contacts. Search contacts by a name, email or phone term. Page with limit and offset.
- `helpwise_get_contact`: Get contact. One contact with emails, phones, company, custom fields and recent conversations.
- `helpwise_list_tags`: List tags. All tags (id, name, colour, parent, inbox). Use the ids with helpwise\_apply\_tags.
- `helpwise_get_tag`: Get tag. One tag by id.
- `helpwise_get_report`: Overall report. Overall and team-performance report for a date range: new/closed/assigned conversations (with change vs the previous period), inbound/outbound messages per day, busiest hour/day, average first response, response and resolution time, CSAT and per-agent performance. Optional inbox and tag filters.
- `helpwise_get_tags_report`: Tags report. Per-tag report for one inbox and a date range: conversations per tag (and share), open conversations, average response, first-response and resolution time.
- `helpwise_list_inboxes`: List inboxes. List the account's inboxes (mailboxes) with id, name, address and type. Use the ids in the other tools. POST /mailboxes/list (V0).
- `helpwise_list_users`: List users. List the team members (agents) with access to an inbox: id, name, email. Use the ids with helpwise\_assign\_conversation. POST /users/list (V0).
- `helpwise_get_current_user`: Get current user. The Helpwise user the API key belongs to (name, email, id). POST /users/me (V0).

### Changes data (9)

- `helpwise_create_contact`: Create contact. WRITE: create a new contact in Helpwise (name, company, job title, emails, phones, custom fields). Nothing is sent to the person. Creating the same email twice may create a duplicate.
- `helpwise_update_contact`: Update contact. WRITE: change a contact's name, company, job title, emails, phones or custom fields. Helpwise updates with PUT, so this tool first reads the contact and sends the current values together with your changes; a list you pass (emails, phones, custom\_fields) REPLACES the old list. Nothing is sent to the person.
- `helpwise_add_note`: Add note. WRITE: add an internal note to a conversation. Visible to your Helpwise team only; it is not sent to the customer. Notes cannot be deleted through this API. POST /notes/add (V0).
- `helpwise_assign_conversation`: Assign conversation. WRITE: assign a conversation to a team member (user id from helpwise\_list\_users), or pass assigned\_to 0 to unassign it. The assignee may be notified by Helpwise. POST /threads/assign (V0).
- `helpwise_close_conversations`: Close conversations. WRITE: close up to 25 conversations (mark them done). They can be reopened with helpwise\_reopen\_conversations. Nothing is sent to customers.
- `helpwise_reopen_conversations`: Reopen conversations. WRITE: move up to 25 conversations back to the inbox (reopen closed ones). Nothing is sent to customers.
- `helpwise_apply_tags`: Apply tags. WRITE: apply existing tags (ids from helpwise\_list\_tags) to up to 25 conversations. Tags can drive Helpwise automations. Applying a tag already present changes nothing.
- `helpwise_remove_tags`: Remove tags from conversations. WRITE: take tags off up to 25 conversations. The tags themselves are not deleted.
- `helpwise_send_email`: Send email. WRITE: SEND A REAL EMAIL from a Helpwise inbox to the given customer address(es). Irreversible; once sent it cannot be recalled. At most 10 recipients in total (to + cc), one message per call; never use it for lists or campaigns. This starts a new message (it is not a reply on an existing conversation). The body is plain text (blank line = new paragraph); it is sent as HTML. POST /emails/send\_mail (V0).

### Your UsefulAPI plan (4)

- `helpwise_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `helpwise_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Helpwise tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `helpwise_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Helpwise (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `helpwise_cancel_subscription`: Cancel the paid plan. Cancel every paid Helpwise subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run helpwise\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Helpwise in Claude or ChatGPT?

Review open conversations in an inbox. Look up, add or update a contact. Check team performance and tag reports. Tag, assign, close or reopen conversations. Add an internal note to a conversation. Send an email from an inbox. See [what you can do](https://usefulapi.io/helpwise/#uses) for the details.

### Is this an official Helpwise product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Helpwise. The server calls the Helpwise API with your own Helpwise access, so it sees only the data that your account can see.

### How do I connect Helpwise to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Helpwise by UsefulAPI** and the URL `https://helpwise.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Helpwise API key** and **Helpwise API secret**. Then turn on **Helpwise by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http helpwise https://helpwise.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/helpwise/#connect).

### How do I connect Helpwise to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Helpwise by UsefulAPI** and the URL `https://helpwise.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Helpwise API key** and **Helpwise API secret**. Then install **Helpwise by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Helpwise MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Helpwise API key** and **Helpwise API secret**. See [Before you connect](https://usefulapi.io/helpwise/#setup) for where to find them.

### Do I put my Helpwise key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpwise API key** and **Helpwise API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Helpwise credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Helpwise API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Helpwise.

### Can the AI change my Helpwise data?

Yes, if you approve it. 9 of the 21 Helpwise tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`helpwise_usage_status` is free). They do not change the limits of the Helpwise API, which still apply. Each subscription covers this Helpwise server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `helpwise_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `helpwise_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `helpwise_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Helpwise tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `helpwise_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Helpwise MCP server page](https://usefulapi.io/helpwise/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
