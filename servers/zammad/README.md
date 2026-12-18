# Zammad MCP server

> Search and read Zammad tickets, customers and organizations; add notes, replies and ticket updates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zammad).

- Server URL: https://zammad.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zammad/

## Connect Zammad to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zammad by UsefulAPI, URL https://zammad.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zammad%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzammad.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zammad https://zammad.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zammad@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zammad by UsefulAPI' https://zammad.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zammad --url https://zammad.usefulapi.io/mcp`, then `codex mcp login zammad`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zammad by UsefulAPI, URL https://zammad.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zammad by UsefulAPI, URL https://zammad.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zammad.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zammad address** and **Zammad access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Zammad address:** for Zammad Cloud just the name (`acme` for acme.zammad.com); for a self-hosted Zammad its public `https://` address (`https://support.example.com`). **Access token:** in Zammad open your **Profile → Token Access → Create** and tick the permissions you want (ticket.agent for agents; admin.group only if you want the group list). The token acts with your user's permissions, so a dedicated agent user makes its activity easy to track. It is used only to call your Zammad on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show me all open tickets assigned to me, highest priority first.
- Find tickets from Acme Ltd that mention a refund.
- Summarize the conversation on the most recent ticket from Jane Smith.
- Add an internal note to ticket 1042: customer called back, waiting on parts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zammad server only.

## Tools (24)

### Read only (16)

- `zammad_get_me`: Get current user. The Zammad user this access token belongs to: id, name, e-mail, roles and groups. Use it to confirm the connection and the token's permissions.
- `zammad_search_tickets`: Search tickets. Search tickets with Zammad's query syntax. With Elasticsearch on the instance you can use fields, e.g. `state.name:open AND group.name:Sales`, `customer.email:"a@b.com"`, `title:invoice`, `number:20001`; a plain word searches ticket text. Replies carry ids plus names (group, state, priority, owner, customer). Returns 10 tickets per page by default; page through with page and next\_page.
- `zammad_list_tickets`: List tickets. List the tickets the token's user can see (an agent sees the tickets of their groups; a customer only their own). For anything targeted use zammad\_search\_tickets.
- `zammad_get_ticket`: Get ticket. One ticket by its numeric id (not the ticket number): title, group, state, priority, owner, customer, organization, dates, escalation and article count.
- `zammad_list_ticket_articles`: List ticket articles. All articles (messages, internal notes, e-mails, phone notes) of one ticket in order, with sender, type, internal flag, from/to/cc, subject, body and attachment names and ids (read a text attachment with zammad\_read\_attachment\_text). Long bodies are cut at 6000 characters; use zammad\_get\_ticket\_article for the full text.
- `zammad_get_ticket_article`: Get ticket article. One article by its id with its full body, headers and attachment names.
- `zammad_read_attachment_text`: Read attachment text. Read the text of ONE attachment of a ticket article. Text files only (text/\*, JSON, XML, YAML, CSV): up to 20,000 characters are returned; files over 2 MB and binary files (PDF, images, Office) are refused. Get the ids from zammad\_list\_ticket\_articles.
- `zammad_list_ticket_tags`: List ticket tags. The tags on one ticket. GET /api/v1/tags?object=Ticket&o\_id={ticket\_id}. Needs an agent token.
- `zammad_list_ticket_states`: List ticket states. The ticket states of the instance (new, open, pending reminder, pending close, closed, ...) with ids and whether they are active. Use the names in zammad\_update\_ticket.
- `zammad_list_ticket_priorities`: List ticket priorities. The ticket priorities of the instance (e.g. '1 low', '2 normal', '3 high') with ids. Use the names in zammad\_update\_ticket.
- `zammad_list_groups`: List groups. The ticket groups (queues) of the instance, with ids, names and agent ids. Zammad requires the admin.group permission for this list; with an agent-only token it returns an authorization error.
- `zammad_search_users`: Search users. Search customers and agents by name, e-mail, login, phone or organization. Returns profile fields (no credentials). Needs an agent token.
- `zammad_get_user`: Get user. One user (customer or agent) by id: name, e-mail, phone, organization, roles, VIP flag and notes. No credentials.
- `zammad_search_organizations`: Search organizations. Search customer organizations by name or domain. Needs an agent token.
- `zammad_list_organizations`: List organizations. List customer organizations with domain, VIP flag and member ids. Needs an agent token.
- `zammad_get_organization`: Get organization. One organization by id: name, domain, notes, VIP flag, member ids.

### Changes data (4)

- `zammad_add_internal_note`: Add internal note. WRITE: add an INTERNAL note (visible to agents only, never e-mailed to the customer) to ONE ticket. Needs an agent's token (a customer's token is refused, because Zammad would make the note public). The ticket's other data is not changed. POST /api/v1/ticket\_articles with type=note, internal=true.
- `zammad_reply_to_ticket`: Reply to ticket (e-mails the customer). WRITE: send a customer-visible reply on ONE ticket. THIS E-MAILS A REAL PERSON: the reply is delivered by e-mail to exactly ONE recipient and cannot be recalled. By default the recipient is the ticket's customer (looked up from the ticket); `to` may name one other single address. No cc, no bulk, no attachments. Needs an agent's token (a customer's token is refused). For an internal remark use zammad\_add\_internal\_note. GET /api/v1/tickets/{id}, then POST /api/v1/ticket\_articles with type=email, internal=false.
- `zammad_update_ticket`: Update ticket. WRITE: change fields of ONE ticket: state, priority, owner (agent), group and/or title. Use names from zammad\_list\_ticket\_states / zammad\_list\_ticket\_priorities / zammad\_list\_groups. Pending states need `pending_time`. Never deletes, removes or merges (those states are refused). The instance's own triggers still run, so closing or reassigning a ticket can send the customer or agent a notification e-mail.
- `zammad_create_ticket`: Create ticket. WRITE: create ONE new ticket for an EXISTING customer (by e-mail address or user id) in a group, with a first article recorded as written by the customer (type note or phone). It does not send an e-mail by itself, but the instance's triggers may (for example an automatic confirmation to the customer). It never creates new users.

### Your UsefulAPI plan (4)

- `zammad_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zammad_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zammad tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zammad_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zammad (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zammad_cancel_subscription`: Cancel the paid plan. Cancel every paid Zammad subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zammad\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zammad in Claude or ChatGPT?

Find tickets by customer, state or keyword. Read a ticket conversation and summarize it. Look up a customer or an organization. Add an internal note to a ticket. Update a ticket's state, priority, owner, group or title. Reply to a customer or open a new ticket. See [what you can do](https://usefulapi.io/zammad/#uses) for the details.

### Is this an official Zammad product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zammad. The server calls the Zammad API with your own Zammad access, so it sees only the data that your account can see.

### How do I connect Zammad to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zammad by UsefulAPI** and the URL `https://zammad.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zammad address** and **Zammad access token**. Then turn on **Zammad by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zammad https://zammad.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zammad/#connect).

### How do I connect Zammad to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zammad by UsefulAPI** and the URL `https://zammad.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zammad address** and **Zammad access token**. Then install **Zammad by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zammad MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zammad address** and **Zammad access token**. See [Before you connect](https://usefulapi.io/zammad/#setup) for where to find them.

### Do I put my Zammad key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zammad address** and **Zammad access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zammad credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zammad API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zammad.

### Can the AI change my Zammad data?

Yes, if you approve it. 4 of the 20 Zammad tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zammad_usage_status` is free). They do not change the limits of the Zammad API, which still apply. Each subscription covers this Zammad server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zammad_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zammad_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zammad_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zammad tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zammad_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zammad MCP server page](https://usefulapi.io/zammad/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
