# TomTicket MCP server

> Read tickets, customers and knowledge base; open, reply to and close tickets in TomTicket. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TomTicket).

- Server URL: https://tomticket.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tomticket/

## Connect TomTicket to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TomTicket by UsefulAPI, URL https://tomticket.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TomTicket%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftomticket.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tomticket https://tomticket.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tomticket@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TomTicket by UsefulAPI' https://tomticket.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tomticket --url https://tomticket.usefulapi.io/mcp`, then `codex mcp login tomticket`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TomTicket by UsefulAPI, URL https://tomticket.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TomTicket by UsefulAPI, URL https://tomticket.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tomticket.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TomTicket API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in TomTicket under **Administração → Configurações da Conta → API → Novo Token**. The API needs a Premium or Enterprise plan. Tick **Pode criar e modificar dados** only if you want the write tools. Your token is used only to call the TomTicket API on your behalf; it is never shown to anyone.

## Example requests

- Which open tickets are waiting for an operator in the support department?
- Show me the full history of ticket 1234 and the last customer message.
- Find the help-center article about resetting a password and summarise it.
- Open a new ticket for customer ana@example.com about a late delivery, normal priority.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TomTicket server only.

## Tools (23)

### Read only (12)

- `tomticket_list_tickets`: List tickets. List support tickets (chamados), 50 per page. Filter by customer, department, status, operator, organization, category, priority or dates. Use page to read more.
- `tomticket_get_ticket`: Get ticket. Get the full details of one ticket, with its messages and history.
- `tomticket_list_customers`: List customers. List customers (clientes), 50 per page.
- `tomticket_get_customer`: Get customer. Get the details of one customer by internal id or e-mail.
- `tomticket_list_organizations`: List organizations. List organizations, 50 per page.
- `tomticket_list_departments`: List departments. List the departments of the account. Use their ids for tickets, statuses, categories and operators.
- `tomticket_list_department_statuses`: List department statuses. List the ticket statuses of one department.
- `tomticket_list_department_categories`: List department categories. List the ticket categories of one department.
- `tomticket_list_department_operators`: List department operators. List the operators (atendentes) of one department.
- `tomticket_list_ticket_custom_fields`: List ticket custom fields. List the custom fields used on tickets, with their ids. Use the ids as keys of custom\_field when you create a ticket.
- `tomticket_search_knowledge_base`: Search knowledge base. Search the help-desk knowledge base (base de conhecimento) articles by a search term.
- `tomticket_read_knowledge_base_article`: Read knowledge base article. Read one knowledge base article by id.

### Changes data (7)

- `tomticket_create_ticket`: Create ticket. Open a new ticket for a customer. TomTicket does not send an e-mail for a ticket created through the API.
- `tomticket_reply_to_ticket`: Reply to ticket. Add an operator reply message to a ticket. For an internal note, use tomticket\_add\_ticket\_comment instead.
- `tomticket_add_ticket_comment`: Add ticket comment. Add a comment to a ticket.
- `tomticket_update_ticket`: Update ticket. Change the customer, department, category or subject of one ticket. Only the fields you send are changed.
- `tomticket_finish_ticket`: Finish ticket. Finish (close) one ticket with a closing message and an optional work time. Reopen it in TomTicket if needed.
- `tomticket_create_customer`: Create customer. Create one customer. The password is not set by this tool.
- `tomticket_update_customer`: Update customer. Change the details of one customer. Only the fields you send are changed. The password is not set by this tool.

### Your UsefulAPI plan (4)

- `tomticket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tomticket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TomTicket tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tomticket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TomTicket (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tomticket_cancel_subscription`: Cancel the paid plan. Cancel every paid TomTicket subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tomticket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TomTicket in Claude or ChatGPT?

Review the tickets of a department. Find a help-center article for a customer question. Reply to a ticket and add an internal comment. Open a ticket for a customer by email. Move a ticket and finish it with a closing message. See [what you can do](https://usefulapi.io/tomticket/#uses) for the details.

### Is this an official TomTicket product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TomTicket. The server calls the TomTicket API with your own TomTicket access, so it sees only the data that your account can see.

### How do I connect TomTicket to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TomTicket by UsefulAPI** and the URL `https://tomticket.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TomTicket API token**. Then turn on **TomTicket by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tomticket https://tomticket.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tomticket/#connect).

### How do I connect TomTicket to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TomTicket by UsefulAPI** and the URL `https://tomticket.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TomTicket API token**. Then install **TomTicket by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TomTicket MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TomTicket API token**. See [Before you connect](https://usefulapi.io/tomticket/#setup) for where to find it.

### Do I put my TomTicket key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TomTicket API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TomTicket credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TomTicket API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TomTicket.

### Can the AI change my TomTicket data?

Yes, if you approve it. 7 of the 19 TomTicket tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tomticket_usage_status` is free). They do not change the limits of the TomTicket API, which still apply. Each subscription covers this TomTicket server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tomticket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tomticket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tomticket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TomTicket tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tomticket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TomTicket MCP server page](https://usefulapi.io/tomticket/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
