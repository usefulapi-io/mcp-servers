# Mojo Helpdesk MCP server

> Read tickets, users and articles; create or update tickets, add comments and tags in Mojo Helpdesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mojo Helpdesk).

- Server URL: https://mojo-helpdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mojo-helpdesk/

## Connect Mojo Helpdesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mojo Helpdesk by UsefulAPI, URL https://mojo-helpdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mojo%20Helpdesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmojo-helpdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mojo-helpdesk https://mojo-helpdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mojo-helpdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mojo Helpdesk by UsefulAPI' https://mojo-helpdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mojo-helpdesk --url https://mojo-helpdesk.usefulapi.io/mcp`, then `codex mcp login mojo-helpdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mojo Helpdesk by UsefulAPI, URL https://mojo-helpdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mojo Helpdesk by UsefulAPI, URL https://mojo-helpdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mojo-helpdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mojo Helpdesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Mojo Helpdesk → **My profile → Security → Dev settings → API keys**. Use a read-write key to let assistants create or change tickets; a read-only key only reads. Keys belong to one agent, and the key holder needs API access on.

## Example requests

- Which open tickets are waiting for a reply from us?
- Show me all tickets in the billing queue that are on hold.
- Find the knowledge base article about resetting a password.
- Add the tag 'vip' to ticket 1042.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mojo Helpdesk server only.

## Tools (33)

### Read only (24)

- `mojohelpdesk_list_tickets`: List tickets. List tickets, sorted by a chosen field. Start here to see recent or open work.
- `mojohelpdesk_search_tickets`: Search tickets. Search tickets with an Elasticsearch query in the format of the web advanced search (for example created\_on:\[2026-11-01T00:00:00Z TO \*\]). Omit the query to list all tickets.
- `mojohelpdesk_get_ticket`: Get a ticket. Get one ticket with its status, priority, queue, assignee and description.
- `mojohelpdesk_list_ticket_comments`: List ticket comments. List the comments on a ticket. Comments include user responses and internal notes.
- `mojohelpdesk_list_staff_notes`: List staff notes. List the internal staff notes on a ticket (not visible to the requester).
- `mojohelpdesk_list_ticket_events`: List a ticket's events. List the change history of one ticket (status, assignee and queue changes). Needs the Manager role.
- `mojohelpdesk_list_event_log`: List event log entries. List event log entries across the help desk, optionally for one ticket. Needs the Manager role.
- `mojohelpdesk_list_ticket_tasks`: List ticket tasks. List the checklist tasks on a ticket.
- `mojohelpdesk_list_ticket_attachments`: List ticket attachments. List the files attached to a ticket.
- `mojohelpdesk_list_ticket_queues`: List ticket queues. List the ticket queues (departments that hold tickets).
- `mojohelpdesk_get_ticket_queue`: Get a ticket queue. Get one ticket queue with its settings.
- `mojohelpdesk_list_ticket_types`: List ticket types. List the ticket types (categories such as incident or request).
- `mojohelpdesk_list_ticket_forms`: List ticket forms. List the ticket forms that requesters can submit. Needs the Manager role.
- `mojohelpdesk_list_teams`: List teams. List the teams of agents.
- `mojohelpdesk_get_team`: Get a team. Get one team and its members.
- `mojohelpdesk_list_groups`: List groups. List groups (formerly called companies).
- `mojohelpdesk_get_group`: Get a group. Get one group with its settings.
- `mojohelpdesk_list_agents`: List agents. List the agents (staff who work tickets).
- `mojohelpdesk_list_users`: List users. List users, both agents and requesters.
- `mojohelpdesk_get_user`: Get a user. Get one user by id.
- `mojohelpdesk_find_user_by_email`: Find a user by e-mail. Find a user by the e-mail address. Use it to link a requester to their tickets.
- `mojohelpdesk_list_tags`: List ticket tags. List the tags that label tickets.
- `mojohelpdesk_search_articles`: Search knowledge base articles. Search the knowledge base for articles that answer a question. Omit the query to list visible articles.
- `mojohelpdesk_get_article`: Get a knowledge base article. Get one knowledge base article with its body. Needs the Manager role.

### Changes data (5)

- `mojohelpdesk_create_ticket`: Create a ticket. Create a new ticket in a queue. Needs a read-write API key. Pass user\_id to name the requester.
- `mojohelpdesk_update_ticket`: Update a ticket. Change the fields of one ticket, for example its status, priority or assignee. Only the fields you pass change. Needs a read-write API key.
- `mojohelpdesk_add_ticket_comment`: Add a comment to a ticket. Post a public comment on a ticket, which the requester can see. Needs a read-write API key.
- `mojohelpdesk_add_ticket_tag`: Add a tag to a ticket. Add a tag to a ticket by tag id, or by label (the tag is created if it does not exist). Pass one of tag\_id or tag\_label. Needs a read-write API key.
- `mojohelpdesk_remove_ticket_tag`: Remove a tag from a ticket. Remove a tag from a ticket by tag id or label. Pass one of tag\_id or tag\_label. Needs a read-write API key.

### Your UsefulAPI plan (4)

- `mojohelpdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mojohelpdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mojo Helpdesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mojohelpdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mojo Helpdesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mojohelpdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Mojo Helpdesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mojohelpdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mojo Helpdesk in Claude or ChatGPT?

Find tickets that wait for a reply. Look up a requester by e-mail. Search the knowledge base for an answer. Open a ticket for a requester. Reply to a ticket and add a tag. Review internal notes and tasks on a ticket. See [what you can do](https://usefulapi.io/mojo-helpdesk/#uses) for the details.

### Is this an official Mojo Helpdesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mojo Helpdesk. The server calls the Mojo Helpdesk API with your own Mojo Helpdesk access, so it sees only the data that your account can see.

### How do I connect Mojo Helpdesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mojo Helpdesk by UsefulAPI** and the URL `https://mojo-helpdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mojo Helpdesk API key**. Then turn on **Mojo Helpdesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mojo-helpdesk https://mojo-helpdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mojo-helpdesk/#connect).

### How do I connect Mojo Helpdesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mojo Helpdesk by UsefulAPI** and the URL `https://mojo-helpdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mojo Helpdesk API key**. Then install **Mojo Helpdesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mojo Helpdesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mojo Helpdesk API key**. See [Before you connect](https://usefulapi.io/mojo-helpdesk/#setup) for where to find it.

### Do I put my Mojo Helpdesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mojo Helpdesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mojo Helpdesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mojo Helpdesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mojo Helpdesk.

### Can the AI change my Mojo Helpdesk data?

Yes, if you approve it. 5 of the 29 Mojo Helpdesk tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mojohelpdesk_usage_status` is free). They do not change the limits of the Mojo Helpdesk API, which still apply. Each subscription covers this Mojo Helpdesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mojohelpdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mojohelpdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mojohelpdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mojo Helpdesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mojohelpdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mojo Helpdesk MCP server page](https://usefulapi.io/mojo-helpdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
