# Jitbit MCP server

> Read tickets and knowledge base; create tickets, add replies and close them in Jitbit. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jitbit).

- Server URL: https://jitbit-helpdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jitbit-helpdesk/

## Connect Jitbit to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jitbit by UsefulAPI, URL https://jitbit-helpdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jitbit%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjitbit-helpdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jitbit-helpdesk https://jitbit-helpdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jitbit-helpdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jitbit by UsefulAPI' https://jitbit-helpdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jitbit-helpdesk --url https://jitbit-helpdesk.usefulapi.io/mcp`, then `codex mcp login jitbit-helpdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jitbit by UsefulAPI, URL https://jitbit-helpdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jitbit by UsefulAPI, URL https://jitbit-helpdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jitbit-helpdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jitbit account** and **Jitbit user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Account: the part before **.jitbit.com** in your helpdesk address (for example **acme** for acme.jitbit.com). Token: open **/User/Token** in your helpdesk (or your profile's API Token button). The token acts as you, with your permissions, and is never shown to anyone.

## Example requests

- Which tickets are unanswered right now, and how old is each one?
- Summarize the conversation on ticket 382 and list what the customer still waits for.
- Find the knowledge base article about password resets and show its steps.
- How many tickets did we get this week in each category?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jitbit server only.

## Tools (25)

### Read only (17)

- `jitbit_list_tickets`: List tickets. List tickets the user can see, newest first. Filter by mode (all, unanswered, unclosed, handledbyme), status, category, creator, company, assignee, tag and dates. Returns summaries, not bodies: use jitbit\_get\_ticket for one ticket.
- `jitbit_get_ticket`: Get ticket. Get one ticket with its subject, body, status, category, submitter, assignee, due date, tags and time spent.
- `jitbit_list_ticket_comments`: List ticket comments. List the comments (replies and internal notes) of a ticket in order, with author, date, and whether each is for technicians only.
- `jitbit_list_ticket_attachments`: List ticket attachments. List the file attachments of a ticket with file name, size, file id and download URL. The file content is not returned.
- `jitbit_get_ticket_custom_fields`: Get ticket custom fields. Get the custom fields of a ticket with their current values.
- `jitbit_get_ticket_time_log`: Get ticket time log. List each logged time entry of a ticket with user, status, seconds and date. Needs technician rights.
- `jitbit_search_tickets`: Search tickets. Search tickets by text, with optional creator, assignee, category, status and creation-date filters.
- `jitbit_get_ticket_stats`: Get ticket stats. Get ticket counts: total, closed, in process, new, unanswered, unassigned, unclosed, handled by the user. With for\_current\_user true, return the stats available to the current user.
- `jitbit_list_categories`: List categories. List the ticket categories the user can see, with their section. Use the category ids in other tools.
- `jitbit_list_priorities`: List priorities. List the ticket priorities, standard and custom.
- `jitbit_list_comment_templates`: List canned responses. List the canned responses (comment templates), optionally for one category. Use them as a base for a reply.
- `jitbit_get_user`: Get user. Get one user by id: name, email, company, role flags (admin, technician, manager) and status.
- `jitbit_find_user_by_email`: Find user by email. Find a user by email address and return the full user record. Needs helpdesk-administrator or technician rights.
- `jitbit_find_user_by_username`: Find user by username. Find a user by username and return the full user record. Needs administrator or technician rights.
- `jitbit_list_users`: List users. List users, with paging and filters for role, company and department. Needs administrator rights.
- `jitbit_list_kb_articles`: List knowledge base articles. List knowledge base articles with titles, links, categories and tags. The article bodies are not included: use jitbit\_get\_kb\_article.
- `jitbit_get_kb_article`: Get knowledge base article. Get one knowledge base article with its full body.

### Changes data (4)

- `jitbit_create_ticket`: Create ticket. Create a new ticket in a category. It is recorded as made through the API. It sends the customer a confirmation email unless suppress\_confirmation is true. Use user\_id only for a technician creating a ticket for someone else.
- `jitbit_add_comment`: Add comment. Post a reply or an internal note on a ticket. A reply (for\_techs\_only false) notifies the ticket's subscribers, which can include the customer. Check the ticket first.
- `jitbit_update_ticket`: Update ticket. Change a ticket's category, priority, status, assignee or due date. Only the given fields change. It does not change the subject, body or tags. Regular users can change only their own tickets; technicians and administrators can change any ticket they can see. Setting status\_id 3 closes the ticket and may email the customer; jitbit\_close\_ticket with suppress\_notification avoids that. Set assigned\_user\_id to 0 to remove the assignee, and due\_date to an empty string to remove the due date.
- `jitbit_close_ticket`: Close ticket. Close a ticket. With suppress\_notification true, no email notifications are sent (to the customer or to subscribers). Otherwise the result matches status 3 in jitbit\_update\_ticket.

### Your UsefulAPI plan (4)

- `jitbit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jitbit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jitbit tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jitbit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jitbit (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jitbit_cancel_subscription`: Cancel the paid plan. Cancel every paid Jitbit subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jitbit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jitbit in Claude or ChatGPT?

Find unanswered tickets and read the conversation. Draft a reply from the knowledge base. Count tickets by category for a period. Reply to a ticket and close it. Open a new ticket in a category. See [what you can do](https://usefulapi.io/jitbit-helpdesk/#uses) for the details.

### Is this an official Jitbit product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jitbit. The server calls the Jitbit API with your own Jitbit access, so it sees only the data that your account can see.

### How do I connect Jitbit to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jitbit by UsefulAPI** and the URL `https://jitbit-helpdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jitbit account** and **Jitbit user token**. Then turn on **Jitbit by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jitbit-helpdesk https://jitbit-helpdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jitbit-helpdesk/#connect).

### How do I connect Jitbit to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jitbit by UsefulAPI** and the URL `https://jitbit-helpdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jitbit account** and **Jitbit user token**. Then install **Jitbit by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jitbit MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Jitbit account** and **Jitbit user token**. See [Before you connect](https://usefulapi.io/jitbit-helpdesk/#setup) for where to find them.

### Do I put my Jitbit key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jitbit account** and **Jitbit user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jitbit credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jitbit API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jitbit.

### Can the AI change my Jitbit data?

Yes, if you approve it. 4 of the 21 Jitbit tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jitbit_usage_status` is free). They do not change the limits of the Jitbit API, which still apply. Each subscription covers this Jitbit server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jitbit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jitbit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jitbit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jitbit tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jitbit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jitbit MCP server page](https://usefulapi.io/jitbit-helpdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
