# Flexie CRM MCP server

> Read contacts, leads, deals and tasks; create leads, notes and tasks, update deals in Flexie CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Flexie CRM).

- Server URL: https://flexie-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/flexie-crm/

## Connect Flexie CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Flexie CRM by UsefulAPI, URL https://flexie-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Flexie%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fflexie-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http flexie-crm https://flexie-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install flexie-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Flexie CRM by UsefulAPI' https://flexie-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add flexie-crm --url https://flexie-crm.usefulapi.io/mcp`, then `codex mcp login flexie-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Flexie CRM by UsefulAPI, URL https://flexie-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Flexie CRM by UsefulAPI, URL https://flexie-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://flexie-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace name** and **Flexie API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Flexie → **Settings → API Settings**. The key is used only to call the Flexie API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are open in the pipeline, and what is each worth?
- Find every contact whose email is at acme.com and list their open tasks.
- Add a note to contact 17: we agreed the renewal terms on the call today.
- Create a task for user 3 to call the customer back tomorrow at 10:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Flexie CRM server only.

## Tools (27)

### Read only (17)

- `flexie_list_contacts`: List contacts. List contacts in the Flexie workspace, with paging, sorting and a text search. Returns { total, contacts: \[...\] }.
- `flexie_get_contact`: Get a contact. Get one contact by id, with all its fields.
- `flexie_list_leads`: List leads. List leads in the Flexie workspace, with paging, sorting and a text search. Returns { total, leads: \[...\] }.
- `flexie_get_lead`: Get a lead. Get one lead by id, with all its fields.
- `flexie_list_accounts`: List accounts. List accounts in the Flexie workspace, with paging, sorting and a text search. Returns { total, accounts: \[...\] }.
- `flexie_get_account`: Get a account. Get one account by id, with all its fields.
- `flexie_list_deals`: List deals. List deals in the Flexie workspace, with paging, sorting and a text search. Returns { total, deals: \[...\] }.
- `flexie_get_deal`: Get a deal. Get one deal by id, with all its fields.
- `flexie_list_cases`: List cases. List cases in the Flexie workspace, with paging, sorting and a text search. Returns { total, cases: \[...\] }.
- `flexie_get_case`: Get a case. Get one case by id, with all its fields.
- `flexie_search_contacts`: Search contacts with a rule set. Filter contacts with a rule set, for example {"filters": {"condition": "AND", "rules": \[{"field": "email", "operator": "contains", "value": "acme.com"}\]}, "orderBy": "date\_modified", "orderByDir": "DESC", "limit": 50}.
- `flexie_list_tasks`: List tasks. List tasks (to-dos linked to records), with paging and sorting. Returns { total, tasks: \[...\] }.
- `flexie_list_pipelines`: List pipelines. List the sales pipelines of the workspace.
- `flexie_list_stages`: List pipeline stages. List the pipeline stages (deal stages) of the workspace.
- `flexie_list_users`: List users. List the users (team members) of the workspace, for example to find an owner id. Returns { total, users: \[...\] }.
- `flexie_list_reports`: List reports. List the reports saved in the workspace. Returns { total, reports: \[...\] }.
- `flexie_get_report_data`: Get a report's data. Get the rows of one saved report, with paging and sorting.

### Changes data (6)

- `flexie_create_contact`: Create a contact. Create a contact in the workspace from field values. Creates a new record each call.
- `flexie_create_lead`: Create a lead. Create a lead in the workspace from field values. Creates a new record each call.
- `flexie_update_deal`: Update a deal. Change some fields of one deal (partial update; fields you omit stay as they are).
- `flexie_create_note`: Add a note to a record. Add a free-form note to a record, for example entity\_type "contact" and entity\_id "17". Creates a new note each call.
- `flexie_create_task`: Create a task. Create a task (to-do), optionally linked to a record and with a reminder. Creates a new task each call.
- `flexie_complete_task`: Complete a task. Mark one task as complete. Repeating the call on a completed task is safe.

### Your UsefulAPI plan (4)

- `flexie_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `flexie_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Flexie CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `flexie_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Flexie CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `flexie_cancel_subscription`: Cancel the paid plan. Cancel every paid Flexie CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run flexie\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Flexie CRM in Claude or ChatGPT?

Review the open deals in each pipeline. Find contacts by a rule and read their tasks. Pull the rows of a saved report. Capture a new lead and set a follow-up task. Add a call summary to a contact. Update the fields of one deal. See [what you can do](https://usefulapi.io/flexie-crm/#uses) for the details.

### Is this an official Flexie CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Flexie CRM. The server calls the Flexie CRM API with your own Flexie CRM access, so it sees only the data that your account can see.

### How do I connect Flexie CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Flexie CRM by UsefulAPI** and the URL `https://flexie-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workspace name** and **Flexie API key**. Then turn on **Flexie CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http flexie-crm https://flexie-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/flexie-crm/#connect).

### How do I connect Flexie CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Flexie CRM by UsefulAPI** and the URL `https://flexie-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workspace name** and **Flexie API key**. Then install **Flexie CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Flexie CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workspace name** and **Flexie API key**. See [Before you connect](https://usefulapi.io/flexie-crm/#setup) for where to find them.

### Do I put my Flexie CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workspace name** and **Flexie API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Flexie CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Flexie CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Flexie CRM.

### Can the AI change my Flexie CRM data?

Yes, if you approve it. 6 of the 23 Flexie CRM tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`flexie_usage_status` is free). They do not change the limits of the Flexie CRM API, which still apply. Each subscription covers this Flexie CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `flexie_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `flexie_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `flexie_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Flexie CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `flexie_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Flexie CRM MCP server page](https://usefulapi.io/flexie-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
