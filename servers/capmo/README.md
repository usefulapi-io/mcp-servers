# Capmo MCP server

> Read tickets, plans and site journals; create and update tickets and change orders in Capmo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Capmo).

- Server URL: https://capmo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/capmo/

## Connect Capmo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Capmo by UsefulAPI, URL https://capmo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Capmo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcapmo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http capmo https://capmo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install capmo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Capmo by UsefulAPI' https://capmo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add capmo --url https://capmo.usefulapi.io/mcp`, then `codex mcp login capmo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Capmo by UsefulAPI, URL https://capmo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Capmo by UsefulAPI, URL https://capmo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://capmo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Capmo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy the key on your Capmo **personal account settings** page. The key acts as you, so keep it private and do not share it with others. It is used only to call the Capmo API on your behalf.

## Example requests

- Which tickets in the Riverside project are open and past their deadline?
- Show me the change orders that are not completed yet and their total cost.
- List the site journals for this week and who was on site each day.
- Create a ticket for the broken window on level 2 and assign it to the glazing company.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Capmo server only.

## Tools (27)

### Read only (19)

- `capmo_list_projects`: List projects. List the projects the API key's user can access, one page at a time. Use it first to find a project id.
- `capmo_get_project`: Get a project. Get one project: name, address, status phase, client, responsible contact, type, and start and end dates.
- `capmo_list_project_tickets`: List tickets. List the tickets (defects, tasks, issues) of one project, one page at a time. Each ticket has name, status, deadline, company, responsible users and cost.
- `capmo_get_project_ticket`: Get a ticket. Get one ticket with its status, description, deadline, cost, company and plan location.
- `capmo_list_ticket_comments`: List ticket comments. List the comments on one ticket, one page at a time.
- `capmo_list_ticket_categories`: List ticket categories. List the ticket categories of one project. Use their ids as category\_id when you create or update a ticket.
- `capmo_list_project_people`: List project people. List the contacts in one project's contact book (name, email, position, company).
- `capmo_list_project_companies`: List project companies. List the companies in one project's contact book (trades and contractors on the project).
- `capmo_list_organisation_people`: List organisation contacts. List the contacts in the organisation's contact book, optionally filtered by email.
- `capmo_list_documents`: List project documents. List the documents of one project (name, type, size, version, folder).
- `capmo_get_document`: Get a project document. Get one project document with its name, mime type, size, version number and folder.
- `capmo_list_plans`: List plans. List the plans (drawings) of one project.
- `capmo_get_plan`: Get a plan. Get one plan with its name, folder, file, status and version.
- `capmo_list_site_journals`: List site journals. List the site journals (daily site reports) of one project.
- `capmo_get_site_journal`: Get a site journal. Get one site journal: date, weather, company attendances, visits and custom texts.
- `capmo_list_change_orders`: List change orders. List the change orders of one project (name, cost, step, assignee, completion).
- `capmo_get_change_order`: Get a change order. Get one change order with its reason, cost, companies, assignees, step and description.
- `capmo_list_change_order_steps`: List change order steps. List the workflow steps a change order can sit in for one project. Use their ids as step\_id.
- `capmo_list_room_listings`: List room listings. List the room listings (rooms and spaces) of one project.

### Changes data (4)

- `capmo_create_project_ticket`: Create a ticket. Create a ticket in one project. Writes a new record to the customer's Capmo project. Status defaults to OPEN.
- `capmo_update_project_ticket`: Update a ticket. Change fields of one ticket. Only the fields you pass change; send null to clear a nullable field.
- `capmo_create_change_order`: Create a change order. Create a change order in one project. Writes a new record to the customer's Capmo project.
- `capmo_update_change_order`: Update a change order. Change fields of one change order. Only the fields you pass change; send null to clear a nullable field.

### Your UsefulAPI plan (4)

- `capmo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `capmo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Capmo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `capmo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Capmo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `capmo_cancel_subscription`: Cancel the paid plan. Cancel every paid Capmo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run capmo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Capmo in Claude or ChatGPT?

Find overdue tickets in a project. Log a new ticket for a defect. Change the fields of a ticket. Review change orders and their cost. Read site journals and project documents. See [what you can do](https://usefulapi.io/capmo/#uses) for the details.

### Is this an official Capmo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Capmo. The server calls the Capmo API with your own Capmo access, so it sees only the data that your account can see.

### How do I connect Capmo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Capmo by UsefulAPI** and the URL `https://capmo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Capmo API key**. Then turn on **Capmo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http capmo https://capmo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/capmo/#connect).

### How do I connect Capmo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Capmo by UsefulAPI** and the URL `https://capmo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Capmo API key**. Then install **Capmo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Capmo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Capmo API key**. See [Before you connect](https://usefulapi.io/capmo/#setup) for where to find it.

### Do I put my Capmo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Capmo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Capmo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Capmo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Capmo.

### Can the AI change my Capmo data?

Yes, if you approve it. 4 of the 23 Capmo tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`capmo_usage_status` is free). They do not change the limits of the Capmo API, which still apply. Each subscription covers this Capmo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `capmo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `capmo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `capmo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Capmo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `capmo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Capmo MCP server page](https://usefulapi.io/capmo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
