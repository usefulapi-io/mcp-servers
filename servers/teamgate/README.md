# Teamgate MCP server

> Manage Teamgate CRM leads, people, companies, deals, activities and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Teamgate).

- Server URL: https://teamgate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/teamgate/

## Connect Teamgate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Teamgate by UsefulAPI, URL https://teamgate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Teamgate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fteamgate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http teamgate https://teamgate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install teamgate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Teamgate by UsefulAPI' https://teamgate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add teamgate --url https://teamgate.usefulapi.io/mcp`, then `codex mcp login teamgate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Teamgate by UsefulAPI, URL https://teamgate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Teamgate by UsefulAPI, URL https://teamgate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://teamgate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application key** and **User token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Teamgate, the token is under **My profile → Integrations → API access**. The application key comes from **Settings → Additional features → External apps → New API key request**. The token acts with that user's permissions, and the API needs a Teamgate plan that includes it. Your credentials are used only to call the Teamgate API on your behalf; they are never shown to anyone.

## Example requests

- Show my open deals by stage with their values.
- Which new leads came in this week, and who owns each of them?
- Find the company Acme Ltd and list the people who work there.
- Add a note to the Acme Ltd deal: sent the proposal today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Teamgate server only.

## Tools (38)

### Read only (24)

- `teamgate_list_users`: List users. List the Teamgate users of the account with id, name and username. Use the ids as owner\_id filters and values.
- `teamgate_get_user`: Get user. One Teamgate user by id.
- `teamgate_list_leads`: List leads. List or search leads (unqualified prospects) with owner, status, source, industry and contact details. Filter by name, email, phone, status, owner, source, star or creation date.
- `teamgate_get_lead`: Get lead. One lead by id with all its details.
- `teamgate_list_lead_statuses`: List lead statuses. List the lead statuses of the account (use the names as the status filter or value on leads).
- `teamgate_list_people`: List people. List or search people (contacts) with job title, company, owner, source and contact details. Filter by name, email, phone, owner, customer status or creation date.
- `teamgate_get_person`: Get person. One person by id with all their details.
- `teamgate_list_companies`: List companies. List or search companies with owner, industry, source, customer and prospect status and contact details. Filter by name, email, phone, owner, VAT code or creation date.
- `teamgate_get_company`: Get company. One company by id with all its details.
- `teamgate_list_company_people`: List people of a company. List the people who work at one company.
- `teamgate_list_deals`: List deals. List or search deals (sales opportunities) with value, stage, status, owner and expected closing date. Filter by name, status, stage, owner, source or creation date.
- `teamgate_get_deal`: Get deal. One deal by id with value, stage, status, owner, buyer and dates.
- `teamgate_list_deal_stages`: List stages of a deal. List the pipeline stages that one deal can be in (id, name, win probability; the deal's current stage is marked selected).
- `teamgate_list_contact_deals`: List deals of a person or company. List the deals that belong to one person or one company.
- `teamgate_list_pipelines`: List pipelines. List the sales pipelines (id and name). Use teamgate\_get\_pipeline for the stages of one.
- `teamgate_get_pipeline`: Get pipeline. One sales pipeline by id, with its stages.
- `teamgate_list_activities`: List activities. List activities (tasks, calls, appointments and notes) across the account.
- `teamgate_list_record_activities`: List activities of a record. List the activities (tasks, calls, appointments, notes) linked to one lead, person, company or deal.
- `teamgate_get_activity`: Get activity. One activity (task, call, appointment or note) by id.
- `teamgate_search`: Search records. Search leads, people, companies and deals by name in one request.
- `teamgate_list_sources`: List sources. List the lead/deal sources of the account (where records come from).
- `teamgate_list_industries`: List industries. List the industries of the account.
- `teamgate_list_products`: List products. List the products of the catalogue (id, name, price).
- `teamgate_list_custom_fields`: List custom fields. List the custom field definitions of the account (id, name, type, module).

### Changes data (10)

- `teamgate_create_lead`: Create lead. WRITE: create a lead. Give a person's name, or a company\_name for a company lead. Teamgate may start workflows or notifications for new leads.
- `teamgate_update_lead`: Update lead. WRITE: change fields of one lead. Only the fields you pass are sent; this overwrites their current values.
- `teamgate_create_person`: Create person. WRITE: create a person (contact). Optionally link them to a company with their job title.
- `teamgate_update_person`: Update person. WRITE: change fields of one person. Only the fields you pass are sent; this overwrites their current values.
- `teamgate_create_company`: Create company. WRITE: create a company.
- `teamgate_update_company`: Update company. WRITE: change fields of one company. Only the fields you pass are sent; this overwrites their current values.
- `teamgate_create_deal`: Create deal. WRITE: create a deal for a buyer (a person or company).
- `teamgate_update_deal`: Update deal. WRITE: change fields of one deal, for example move it to another stage or mark it won or lost. Only the fields you pass are sent; this overwrites their current values.
- `teamgate_create_activity`: Create activity. WRITE: create a task, call or appointment, optionally linked to leads, companies or deals. Teamgate may send reminders to the owner.
- `teamgate_add_note`: Add note. WRITE: add a note to one or more leads, companies or deals. The note cannot be edited or removed with these tools.

### Your UsefulAPI plan (4)

- `teamgate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `teamgate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Teamgate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `teamgate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Teamgate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `teamgate_cancel_subscription`: Cancel the paid plan. Cancel every paid Teamgate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run teamgate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Teamgate in Claude or ChatGPT?

Review open deals by stage with their values. See new leads and who owns them. Find a company, its people and its deals. Read the activities linked to a record. Add a lead, person, company or deal. Update deals, add notes or schedule activities. See [what you can do](https://usefulapi.io/teamgate/#uses) for the details.

### Is this an official Teamgate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Teamgate. The server calls the Teamgate API with your own Teamgate access, so it sees only the data that your account can see.

### How do I connect Teamgate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Teamgate by UsefulAPI** and the URL `https://teamgate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application key** and **User token**. Then turn on **Teamgate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http teamgate https://teamgate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/teamgate/#connect).

### How do I connect Teamgate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Teamgate by UsefulAPI** and the URL `https://teamgate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application key** and **User token**. Then install **Teamgate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Teamgate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application key** and **User token**. See [Before you connect](https://usefulapi.io/teamgate/#setup) for where to find them.

### Do I put my Teamgate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application key** and **User token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Teamgate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Teamgate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Teamgate.

### Can the AI change my Teamgate data?

Yes, if you approve it. 10 of the 34 Teamgate tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`teamgate_usage_status` is free). They do not change the limits of the Teamgate API, which still apply. Each subscription covers this Teamgate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `teamgate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `teamgate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `teamgate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Teamgate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `teamgate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Teamgate MCP server page](https://usefulapi.io/teamgate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
