# Freshservice MCP server

> Read tickets, assets, changes and articles; create and update tickets and add notes in Freshservice. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Freshservice).

- Server URL: https://freshservice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freshservice/

## Connect Freshservice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Freshservice by UsefulAPI, URL https://freshservice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Freshservice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreshservice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freshservice https://freshservice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freshservice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Freshservice by UsefulAPI' https://freshservice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freshservice --url https://freshservice.usefulapi.io/mcp`, then `codex mcp login freshservice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Freshservice by UsefulAPI, URL https://freshservice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Freshservice by UsefulAPI, URL https://freshservice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freshservice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshservice domain** and **Freshservice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API key in Freshservice → **Profile settings** (below the change password section). Your credentials are used only to call the API on your behalf and to derive a private user id; they are never shown to anyone.

## Example requests

- Which high-priority tickets are still open and unassigned?
- Show me the conversation on ticket 1042 and summarize what the requester asked.
- Add a private note to ticket 1042 saying we are waiting on the supplier.
- Which knowledge base articles mention VPN setup?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Freshservice server only.

## Tools (30)

### Read only (23)

- `freshservice_list_tickets`: List tickets. List service tickets, newest first. Filter by requester, requester email, workspace, or updated\_since (ISO 8601). For a search by fields, use freshservice\_filter\_tickets.
- `freshservice_filter_tickets`: Filter tickets. Search tickets by fields with a query such as priority:4 AND status:2 or agent\_id:null (unassigned). Field names are snake\_case (see freshservice\_list\_ticket\_fields). Quotes are added for you.
- `freshservice_get_ticket`: Get ticket. Get one ticket by id, optionally with its conversations, requester, stats or tags included.
- `freshservice_list_ticket_conversations`: List ticket conversations. List the replies and notes on one ticket, in order. Notes marked private are internal.
- `freshservice_list_ticket_fields`: List ticket fields. List the ticket form fields, including custom fields and their allowed values. Use it to find field names for freshservice\_filter\_tickets.
- `freshservice_list_requesters`: List requesters. List requesters (end users). Search with query such as primary\_email:'jane@acme.com', or filter by email.
- `freshservice_get_requester`: Get requester. Get one requester by id.
- `freshservice_list_agents`: List agents. List agents (staff who work tickets). Filter by email, state (fulltime or occasional), or a query such as email:'agent@acme.com'.
- `freshservice_get_agent`: Get agent. Get one agent by id, with groups and roles.
- `freshservice_list_groups`: List groups. List agent groups (teams that tickets are assigned to).
- `freshservice_list_departments`: List departments. List departments (organisation units of requesters).
- `freshservice_list_assets`: List assets. List CMDB assets (hardware, software and other configuration items).
- `freshservice_get_asset`: Get asset. Get one asset by its display id (the number shown in the asset's URL).
- `freshservice_list_changes`: List changes. List change requests. Filter with query (e.g. priority:4 OR priority:3), view (e.g. my\_open, unassigned) or updated\_since.
- `freshservice_get_change`: Get change. Get one change request by id.
- `freshservice_list_problems`: List problems. List problem records (root-cause investigations). Filter by updated\_since or query.
- `freshservice_get_problem`: Get problem. Get one problem record by id.
- `freshservice_list_solution_categories`: List solution categories. List knowledge base categories (the top level of solution articles).
- `freshservice_list_solution_folders`: List solution folders. List knowledge base folders. A folder sits inside a category.
- `freshservice_list_solution_articles`: List solution articles. List knowledge base articles in one folder.
- `freshservice_get_solution_article`: Get solution article. Get one knowledge base article with its full description.
- `freshservice_search_solution_articles`: Search solution articles. Search knowledge base articles by text (e.g. 'printer setup').
- `freshservice_list_announcements`: List announcements. List service announcements (for example outages or planned maintenance).

### Changes data (3)

- `freshservice_create_ticket`: Create ticket. Create a ticket for a requester. Give requester\_id or email (one is required). This creates a real ticket that can notify people.
- `freshservice_update_ticket`: Update ticket. Change a ticket's status, priority, urgency, impact, type, group or agent. Only the fields you pass change.
- `freshservice_add_ticket_note`: Add ticket note. Add a note to a ticket. The default is a PRIVATE note, which only agents see and which does not e-mail the requester.

### Your UsefulAPI plan (4)

- `freshservice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freshservice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Freshservice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freshservice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Freshservice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freshservice_cancel_subscription`: Cancel the paid plan. Cancel every paid Freshservice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freshservice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Freshservice in Claude or ChatGPT?

Find unassigned tickets that need attention. Summarize a ticket for the next agent. Add a private note or update a ticket. Open a ticket for a requester. Find the knowledge article for a question. Check assets and changes before work starts. See [what you can do](https://usefulapi.io/freshservice/#uses) for the details.

### Is this an official Freshservice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Freshservice. The server calls the Freshservice API with your own Freshservice access, so it sees only the data that your account can see.

### How do I connect Freshservice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Freshservice by UsefulAPI** and the URL `https://freshservice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Freshservice domain** and **Freshservice API key**. Then turn on **Freshservice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freshservice https://freshservice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freshservice/#connect).

### How do I connect Freshservice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Freshservice by UsefulAPI** and the URL `https://freshservice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Freshservice domain** and **Freshservice API key**. Then install **Freshservice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Freshservice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Freshservice domain** and **Freshservice API key**. See [Before you connect](https://usefulapi.io/freshservice/#setup) for where to find them.

### Do I put my Freshservice key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Freshservice domain** and **Freshservice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Freshservice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Freshservice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Freshservice.

### Can the AI change my Freshservice data?

Yes, if you approve it. 3 of the 26 Freshservice tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freshservice_usage_status` is free). They do not change the limits of the Freshservice API, which still apply. Each subscription covers this Freshservice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freshservice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freshservice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freshservice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Freshservice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freshservice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Freshservice MCP server page](https://usefulapi.io/freshservice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
