# SupportBee MCP server

> Read SupportBee tickets, replies and reports; reply, comment, label, assign and archive tickets. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SupportBee).

- Server URL: https://supportbee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/supportbee/

## Connect SupportBee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SupportBee by UsefulAPI, URL https://supportbee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SupportBee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsupportbee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http supportbee https://supportbee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install supportbee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SupportBee by UsefulAPI' https://supportbee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add supportbee --url https://supportbee.usefulapi.io/mcp`, then `codex mcp login supportbee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SupportBee by UsefulAPI, URL https://supportbee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SupportBee by UsefulAPI, URL https://supportbee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://supportbee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SupportBee company** and **SupportBee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The company is the first part of your desk address (`acme` for acme.supportbee.com). Find the API token in SupportBee under your **profile menu → API Token**; it acts with that user's permissions, so a dedicated agent makes its activity easy to track. A reply you send through this server is e-mailed to the customer. Your token is used only to call the SupportBee API on your behalf; it is never shown to anyone.

## Example requests

- How many tickets are waiting in the shared inbox right now?
- Search tickets from jane@acme.com and summarize her issue.
- How many tickets did we get over the last 30 days?
- Assign ticket 1042 to our agent Jane Smith.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this SupportBee server only.

## Tools (26)

### Read only (14)

- `supportbee_list_tickets`: List tickets. List tickets of the shared inbox, newest activity first, with filters (assignee, team, label, requester, dates, spam/trash/archived). By default archived, spam and trashed tickets are left out. Each ticket has id, subject, labels, requester, assignee, replies\_count, comments\_count, unanswered, archived and the first message text (cut). With total\_only=true only the number of matching tickets comes back.
- `supportbee_search_tickets`: Search tickets. Full-text search over tickets (subject, body, requester) with SupportBee's search syntax, newest activity first. Spam and trash are excluded unless asked.
- `supportbee_get_ticket`: Get a ticket. One ticket with subject, requester, labels, assignees, state and the first message text. Replies and comments are separate calls.
- `supportbee_list_replies`: List the replies of a ticket. The public replies (the conversation with the customer) of a ticket, oldest first, as text.
- `supportbee_get_reply`: Get one reply of a ticket. One reply of a ticket (text, replier, cc/bcc).
- `supportbee_list_comments`: List the internal comments of a ticket. The internal comments (visible to agents only, never e-mailed) of a ticket, oldest first, as text.
- `supportbee_get_ticket_audit`: Get the audit trail of a ticket. What happened to a ticket and who did it (assignments, label changes, replies, archiving) with timestamps.
- `supportbee_list_labels`: List labels. All custom labels of the company (name and color). Use a label name with supportbee\_add\_label or the label filter.
- `supportbee_list_teams`: List teams. The teams of the company (id, name), optionally only those that have users in them, or only the token user's teams.
- `supportbee_list_users`: List users. The agents, admins and collaborators of the desk (id, name, e-mail, role, teams), or customer groups. Use the id as assigned\_user or user\_id.
- `supportbee_get_user`: Get a user. One user or customer with role, teams, ticket counts and a few of their recent tickets.
- `supportbee_list_snippets`: List snippets. The canned replies (snippets) of the company: name, tags and text, to reuse in a reply.
- `supportbee_list_forwarding_addresses`: List forwarding addresses. The support e-mail addresses (forwarding addresses) of the desk: id, name, the address tickets arrive at and the from address.
- `supportbee_get_report`: Get a report. A report as time-series data points (value, timestamp): tickets\_count, replies\_count or avg\_first\_response\_time, optionally for one agent, team or label. Needs an admin token.

### Changes data (8)

- `supportbee_reply_to_ticket`: Reply to a ticket (sends an e-mail). WRITE: SENDS AN E-MAIL to the customer. Posts a public reply on ONE ticket; SupportBee e-mails it to the ticket's requester and to the cc/bcc addresses you list (at most 10 addresses in total). It cannot be recalled. The reply comes from the token's user. For a note only your team sees, use supportbee\_add\_comment.
- `supportbee_add_comment`: Add an internal comment to a ticket. WRITE: adds an internal comment to a ticket. Comments are visible to your agents only and are never e-mailed to the customer.
- `supportbee_add_label`: Add a label to a ticket. WRITE: adds an existing label to a ticket (404 if the label does not exist; names come from supportbee\_list\_labels). Safe to repeat.
- `supportbee_remove_label`: Remove a label from a ticket. WRITE: removes a label from a ticket (the label itself stays; 404 if the ticket does not have it).
- `supportbee_assign_ticket`: Assign a ticket to a user or a team. WRITE: assigns a ticket to ONE agent (user\_id) or ONE team (team\_id), not both. A ticket that belongs to a team can only go to a member of that team; assigning to another team removes the user assignee. The customer is not e-mailed (SupportBee may notify the assigned agent).
- `supportbee_unassign_ticket`: Remove the user or team assignment of a ticket. WRITE: clears the user assignee or the team assignee of a ticket.
- `supportbee_set_ticket_archived`: Archive or un-archive a ticket. WRITE: archives a ticket (archived=true, it leaves the open inbox) or moves it back (archived=false). Nothing is deleted or sent. POST/DELETE /tickets/{id}/archive.
- `supportbee_set_ticket_answered`: Mark a ticket answered or unanswered. WRITE: marks a ticket as answered (answered=true) or unanswered (answered=false) without sending anything. POST/DELETE /tickets/{id}/answered.

### Your UsefulAPI plan (4)

- `supportbee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `supportbee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SupportBee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `supportbee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SupportBee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `supportbee_cancel_subscription`: Cancel the paid plan. Cancel every paid SupportBee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run supportbee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SupportBee in Claude or ChatGPT?

Find tickets by assignee, label, requester or text. Read a ticket with its replies, comments and history. Check ticket counts and first response time. Reply to a ticket or add an internal comment. Add or remove labels, assign or archive tickets. Find a canned reply for a ticket. See [what you can do](https://usefulapi.io/supportbee/#uses) for the details.

### Is this an official SupportBee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SupportBee. The server calls the SupportBee API with your own SupportBee access, so it sees only the data that your account can see.

### How do I connect SupportBee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SupportBee by UsefulAPI** and the URL `https://supportbee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SupportBee company** and **SupportBee API token**. Then turn on **SupportBee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http supportbee https://supportbee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/supportbee/#connect).

### How do I connect SupportBee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SupportBee by UsefulAPI** and the URL `https://supportbee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SupportBee company** and **SupportBee API token**. Then install **SupportBee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SupportBee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SupportBee company** and **SupportBee API token**. See [Before you connect](https://usefulapi.io/supportbee/#setup) for where to find them.

### Do I put my SupportBee key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SupportBee company** and **SupportBee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SupportBee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SupportBee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SupportBee.

### Can the AI change my SupportBee data?

Yes, if you approve it. 8 of the 22 SupportBee tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`supportbee_usage_status` is free). They do not change the limits of the SupportBee API, which still apply. Each subscription covers this SupportBee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `supportbee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `supportbee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `supportbee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SupportBee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `supportbee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SupportBee MCP server page](https://usefulapi.io/supportbee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
