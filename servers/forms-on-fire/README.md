# Forms On Fire / Appenate MCP server

> Read mobile forms, entries, users and tasks; create confirmed draft or sent tasks for field workers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Forms On Fire / Appenate).

- Server URL: https://forms-on-fire.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/forms-on-fire/

## Connect Forms On Fire / Appenate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Forms On Fire / Appenate by UsefulAPI, URL https://forms-on-fire.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Forms%20On%20Fire%20%2F%20Appenate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fforms-on-fire.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http forms-on-fire https://forms-on-fire.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install forms-on-fire@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Forms On Fire / Appenate by UsefulAPI' https://forms-on-fire.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add forms-on-fire --url https://forms-on-fire.usefulapi.io/mcp`, then `codex mcp login forms-on-fire`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Forms On Fire / Appenate by UsefulAPI, URL https://forms-on-fire.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Forms On Fire / Appenate by UsefulAPI, URL https://forms-on-fire.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://forms-on-fire.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account platform**, **CompanyId** and **IntegrationKey**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Select the platform that hosts your account, then copy CompanyId and an API key from Organization Setup. Prefer a restricted user-level key with only needed permissions. Your key is encrypted for authorized calls; requested forms, entries, users and task data reaches your chosen AI client/LLM provider. Revoke the key in the vendor dashboard to stop access; disconnect UsefulAPI to end this connection. Creating a task requires explicit confirmation; drafts are the default, and send_immediate=true notifies the worker. No operation is automatically replayed: check the platform after an uncertain result. Vendor API eligibility, quotas and subscriptions remain separate. Billing follows platform plus company, normally including key rotation.

## Example requests

- How many inspection forms were submitted this week, and by whom?
- Show the answers of the latest 'Site Safety Check' entries.
- Which tasks assigned to Maria are still open?
- Create a task for tom@example.com to fill out the 'Timesheet' form, due tomorrow.

## Pricing

- Free: $0 per platform and organization, 50 tool calls / month
- Pro: $15/mo · $150/yr per platform and organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per platform and organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per platform and organization, 1,000,000 tool calls / month

Each paid plan covers this Forms On Fire / Appenate server only.

## Tools (15)

### Read only (10)

- `formsonfire_list_forms`: List forms. List the forms (screens) in the organization with id, name, version and status. Use a form id with formsonfire\_get\_form or formsonfire\_search\_entries.
- `formsonfire_get_form`: Get form definition. One form's definition: name, version, status and its fields (names and types, which are the names to use for prefilled answers). Give the form's id (GUID) or its external id.
- `formsonfire_search_entries`: Search form entries. Search submitted form entries (the completed forms your team sent in): who filled them, when, where (GPS) and every answer. Filter by form id or external id, version and a date range (by received time, or complete time via order\_by). Returns the page of Entries with TotalRows.
- `formsonfire_search_tasks`: Search tasks. Search tasks (jobs assigned to field workers, each with one or more activities such as filling out a form): status, assignee, due time, activities and history. Filter by assignee, status, name, task template and date range. Returns the page of Tasks with TotalRows.
- `formsonfire_get_task`: Get task. One task by its id (GUID), with activities and history.
- `formsonfire_list_users`: List users. List the organization's users (field workers and admins): name, email, status, groups, website role and last activity. Passwords and keys are never returned.
- `formsonfire_get_user`: Get user. One user by id (GUID): name, status, groups, folders, role and registered devices.
- `formsonfire_list_groups`: List user groups. List user groups with their id, name and member user ids. Filter by name or external id. Returns UserGroups with TotalRows.
- `formsonfire_list_data_sources`: List data sources. List the data sources (lookup tables that feed dropdowns and prefill in forms, such as customers, sites or products): id, external id, name and row count. Use formsonfire\_get\_data\_source for the rows.
- `formsonfire_get_data_source`: Get data source. One data source by id (GUID) or external id: its column headers, TotalRows and (with return\_rows) a page of rows. Rows are only returned when return\_rows is true; page through them with page\_no.

### Changes data (1)

- `formsonfire_create_task`: Create task. WRITE: create a task for a field worker with one form to fill out, optionally with prefilled answers. By default it remains a draft; send\_immediate=true sends it and notifies the worker. Identify the worker by email, user id or external id (list\_users). The form is identified by its external id (formsonfire\_get\_form shows field names for the prefilled answers). Requires confirm=true and a due time. Not idempotent: calling twice creates two tasks.

### Your UsefulAPI plan (4)

- `formsonfire_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `formsonfire_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Forms On Fire tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `formsonfire_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Forms On Fire (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `formsonfire_cancel_subscription`: Cancel the paid plan. Cancel every paid Forms On Fire subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run formsonfire\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Forms On Fire / Appenate in Claude or ChatGPT?

Review submitted forms. Check field-work progress. Prepare an approved task. Inspect lookup tables. Review team access. See [what you can do](https://usefulapi.io/forms-on-fire/#uses) for the details.

### Is this an official Forms On Fire / Appenate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Forms On Fire / Appenate. The server calls the Forms On Fire / Appenate API with your own Forms On Fire / Appenate access, so it sees only the data that your account can see.

### How do I connect Forms On Fire / Appenate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Forms On Fire / Appenate by UsefulAPI** and the URL `https://forms-on-fire.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account platform**, **CompanyId** and **IntegrationKey**. Then turn on **Forms On Fire / Appenate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http forms-on-fire https://forms-on-fire.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/forms-on-fire/#connect).

### How do I connect Forms On Fire / Appenate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Forms On Fire / Appenate by UsefulAPI** and the URL `https://forms-on-fire.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account platform**, **CompanyId** and **IntegrationKey**. Then install **Forms On Fire / Appenate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Forms On Fire / Appenate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account platform**, **CompanyId** and **IntegrationKey**. See [Before you connect](https://usefulapi.io/forms-on-fire/#setup) for where to find them.

### Do I put my Forms On Fire / Appenate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account platform**, **CompanyId** and **IntegrationKey**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Forms On Fire / Appenate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Forms On Fire / Appenate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Forms On Fire / Appenate.

### Can the AI change my Forms On Fire / Appenate data?

Yes, if you approve it. 1 of the 11 Forms On Fire / Appenate tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`formsonfire_usage_status` is free). They do not change the limits of the Forms On Fire / Appenate API, which still apply. Each subscription covers this Forms On Fire / Appenate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `formsonfire_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `formsonfire_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `formsonfire_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Forms On Fire / Appenate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `formsonfire_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Forms On Fire / Appenate MCP server page](https://usefulapi.io/forms-on-fire/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
