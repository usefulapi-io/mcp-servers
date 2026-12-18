# CentralStationCRM MCP server

> Read CentralStationCRM people, companies, deals, tasks; create and update people, companies, deals. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CentralStationCRM).

- Server URL: https://centralstationcrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/centralstationcrm/

## Connect CentralStationCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CentralStationCRM by UsefulAPI, URL https://centralstationcrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CentralStationCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcentralstationcrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http centralstationcrm https://centralstationcrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install centralstationcrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CentralStationCRM by UsefulAPI' https://centralstationcrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add centralstationcrm --url https://centralstationcrm.usefulapi.io/mcp`, then `codex mcp login centralstationcrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CentralStationCRM by UsefulAPI, URL https://centralstationcrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CentralStationCRM by UsefulAPI, URL https://centralstationcrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://centralstationcrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CentralStationCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in CentralStationCRM → **My settings** → API key. The key acts with that user's permissions; a dedicated user makes its activity easy to track. Your key is used only to call the CentralStationCRM API on your behalf; it is never shown to anyone.

## Example requests

- Which deals are still open and what are they worth in total?
- Find the contact with the email anna@example.com and show her open tasks.
- Create a deal 'Website relaunch' for the company Muster GmbH worth 4,500 EUR.
- Add a note to Muster GmbH: customer wants a quote by Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CentralStationCRM server only.

## Tools (38)

### Read only (24)

- `centralstationcrm_get_current_user`: Get current user. The CentralStationCRM user this API key belongs to: id, name, login email, the account (subdomain) it is signed in to, timezone. Use the user id to assign records or tasks.
- `centralstationcrm_list_users`: List users. List the users of the CentralStationCRM account (id, name, email). Use the ids for responsible-user filters and for assigning records.
- `centralstationcrm_list_people`: List people. List contact people. Optionally filter by tag and order by name, creation or last update. Use search\_people to find a person by name, email or phone.
- `centralstationcrm_search_people`: Search people. Find people by last name, first name, email address or phone number (email and phone cannot be combined). Give at least one criterion.
- `centralstationcrm_get_person`: Get person. One person by id, optionally with related records (companies, deals, tags, tasks, email addresses, phone numbers, addresses).
- `centralstationcrm_list_companies`: List companies. List companies. Optionally filter by tag and order by name, creation or last update. Use search\_companies to find one by name.
- `centralstationcrm_search_companies`: Search companies. Find companies by name.
- `centralstationcrm_get_company`: Get company. One company by id, optionally with related records (people, deals, tags, tasks, contact details, addresses).
- `centralstationcrm_list_deals`: List deals. List deals (sales opportunities) with value, state (open\_0/25/50/75, won, lost), pipeline and stage ids, target date. Filter by company, responsible user, pipeline or state; order by date, value, state or name.
- `centralstationcrm_search_deals`: Search deals. Find deals by name.
- `centralstationcrm_get_deal`: Get deal. One deal by id, optionally with its tags, people, company, tasks and calendar events.
- `centralstationcrm_get_deal_stats`: Get deal statistics. Number and total value of all deals (optionally only those with a tag), with the account currency.
- `centralstationcrm_list_deal_types`: List deal pipelines. List the deal types (pipelines) with their stages. Use the ids (and stage ids) to create deals and to move them between stages.
- `centralstationcrm_list_projects`: List projects. List projects with state, target date and company. Filter by tag; order by date, state or name.
- `centralstationcrm_search_projects`: Search projects. Find projects by name.
- `centralstationcrm_get_project`: Get project. One project by id, optionally with its tags, people, company, tasks and calendar events.
- `centralstationcrm_list_tasks`: List tasks. List tasks (to-dos, calls, emails, visits) of the account. Filter by open/closed state, due-date range and responsible user.
- `centralstationcrm_get_task`: Get task. One task by id.
- `centralstationcrm_list_notes`: List notes and activity log entries. List protocols: notes, logged emails and other history entries. Filter by the person, company, deal or project they belong to.
- `centralstationcrm_get_note`: Get note. One note / history entry by id.
- `centralstationcrm_list_calendar_events`: List calendar events. List calendar events (appointments, meetings) of the account. Filter by upcoming/old and date range.
- `centralstationcrm_search_all`: Search everything. Full-text search across people, companies, deals and projects for a term.
- `centralstationcrm_list_tags`: List tags. List all tag names used in the account.
- `centralstationcrm_count_records`: Count records. Total number of people, companies, deals or projects (optionally only those with a tag).

### Changes data (10)

- `centralstationcrm_create_person`: Create person. WRITE: create a contact person (last name required), optionally with email addresses and phone numbers. Nothing is sent to the contact.
- `centralstationcrm_update_person`: Update person. WRITE: change fields of a person. Only the fields you give are sent; the rest stays.
- `centralstationcrm_create_company`: Create company. WRITE: create a company. Nothing is sent to the contact.
- `centralstationcrm_update_company`: Update company. WRITE: change fields of a company. Only the fields you give are sent.
- `centralstationcrm_create_deal`: Create deal. WRITE: create a deal (sales opportunity). Use list\_deal\_types for pipeline and stage ids. Pipelines with a monetary value or target date need value and target\_date (value\_type defaults to total); the vendor says what is missing. Nothing is sent to the contact.
- `centralstationcrm_update_deal`: Update deal. WRITE: change fields of a deal, for example move it to another stage or set its state to won or lost. Only the fields you give are sent.
- `centralstationcrm_update_project`: Update legacy project. WRITE: update a project in a legacy CentralStationCRM account. Read the project first and pass its current name and target\_date if they should stay the same; the vendor requires both. Ask the user before changing the project. On newer accounts, use centralstationcrm\_update\_deal.
- `centralstationcrm_create_task`: Create task. WRITE: create a task (to-do, call, email, visit...) optionally attached to a person, company or deal and assigned to a user. Nothing is sent to the contact.
- `centralstationcrm_update_task`: Update task. WRITE: change a task, for example mark it done (finished = true), rename it or reschedule it. Only the fields you give are sent.
- `centralstationcrm_create_note`: Create note. WRITE: add a note to the history of one or more people, companies, deals or projects. Nothing is sent to the contact.

### Your UsefulAPI plan (4)

- `centralstationcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `centralstationcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CentralStationCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `centralstationcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CentralStationCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `centralstationcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid CentralStationCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run centralstationcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CentralStationCRM in Claude or ChatGPT?

Review deals and the total value of all deals. Find a contact and their related records. List open tasks by due date and owner. Create or update a deal. Add or update a person or company. Add a note or create and complete a task. See [what you can do](https://usefulapi.io/centralstationcrm/#uses) for the details.

### Is this an official CentralStationCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CentralStationCRM. The server calls the CentralStationCRM API with your own CentralStationCRM access, so it sees only the data that your account can see.

### How do I connect CentralStationCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CentralStationCRM by UsefulAPI** and the URL `https://centralstationcrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CentralStationCRM API key**. Then turn on **CentralStationCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http centralstationcrm https://centralstationcrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/centralstationcrm/#connect).

### How do I connect CentralStationCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CentralStationCRM by UsefulAPI** and the URL `https://centralstationcrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CentralStationCRM API key**. Then install **CentralStationCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CentralStationCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CentralStationCRM API key**. See [Before you connect](https://usefulapi.io/centralstationcrm/#setup) for where to find it.

### Do I put my CentralStationCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CentralStationCRM API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CentralStationCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CentralStationCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CentralStationCRM.

### Can the AI change my CentralStationCRM data?

Yes, if you approve it. 10 of the 34 CentralStationCRM tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`centralstationcrm_usage_status` is free). They do not change the limits of the CentralStationCRM API, which still apply. Each subscription covers this CentralStationCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `centralstationcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `centralstationcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `centralstationcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CentralStationCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `centralstationcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CentralStationCRM MCP server page](https://usefulapi.io/centralstationcrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
