# Sierra Interactive MCP server

> Find leads, tasks and agents; add notes and tasks; report lead sources in Sierra Interactive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sierra Interactive).

- Server URL: https://sierra-interactive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sierra-interactive/

## Connect Sierra Interactive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sierra Interactive by UsefulAPI, URL https://sierra-interactive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sierra%20Interactive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsierra-interactive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sierra-interactive https://sierra-interactive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sierra-interactive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sierra Interactive by UsefulAPI' https://sierra-interactive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sierra-interactive --url https://sierra-interactive.usefulapi.io/mcp`, then `codex mcp login sierra-interactive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sierra Interactive by UsefulAPI, URL https://sierra-interactive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sierra Interactive by UsefulAPI, URL https://sierra-interactive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sierra-interactive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sierra Interactive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Sierra, open the **gear icon → Integrations → Sierra Interactive** and copy the API key (admin access needed). API access can depend on your Sierra plan. To revoke access, disable and re-enable the integration in Sierra: that makes a new key.

## Example requests

- Which new leads came in this week, and who are they assigned to?
- Show me the notes and open tasks for lead jane.doe@example.com.
- Which lead sources brought us the most leads this year, and how many of them closed?
- Add a note to John Smith's lead and create a call task for tomorrow at 10:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sierra Interactive server only.

## Tools (26)

### Read only (16)

- `sierra_find_leads`: Find leads. Find leads by name, email, phone, status, assigned agent, tags, source, creation date or last update. Without lead\_status Sierra returns only active leads (New, Qualify, Active, Prime, Pending). detail 'summary' (default) gives the main fields; 'full' gives the whole record. Notes are added when notes\_first or note\_updated\_from is set.
- `sierra_get_lead`: Get lead. One lead's full record by id, email or phone: contact data, status, agent, search preferences, opt-outs. Optionally its tags, saved searches and running action plans.
- `sierra_get_lead_intent_score`: Get lead intent score. A lead's real-time intent score, tier (0 none, 1 cold, 2 warm, 3 hot) and the activity behind it. enabled:false = scoring is off for the lead's site.
- `sierra_list_lead_notes`: List lead notes. Notes on one lead (who wrote each, when, system or user note).
- `sierra_get_saved_listings`: Get saved listings. Listings (MLS number and region) that a lead saved.
- `sierra_find_saved_searches`: Find saved searches. A lead's saved property searches (criteria and alert settings).
- `sierra_find_tasks`: Find tasks. Lead tasks (calls, emails, texts, other to-dos) for one lead or across the account, filtered by assignee, creator, type and due time. Sorted by due time. GET /leads/{lead}/task, or GET /lead-task without a lead.
- `sierra_find_agents`: Find agents. Agents of the account by name, email, user name, status or office, with phones, role and MLS id. Returns every office type unless office\_type is set.
- `sierra_find_users`: Find users. Admin users (agents, lenders, managers) with id, email, role and status. Use a user id as the task assignee.
- `sierra_list_lead_sources`: List lead sources. The account's lead sources (name, custom or built-in, active).
- `sierra_list_lead_tags`: List lead tags. The account's lead tags, optionally those whose name contains a text.
- `sierra_list_lead_ponds`: List lead ponds. The account's lead ponds (shared lead pools).
- `sierra_find_offices`: Find offices. Offices by name, MLS id or email, with address and phone. Returns every office type unless office\_type is set.
- `sierra_get_phone_call`: Get phone call. One phone call: lead, inbound or outbound, outcome, note, duration in seconds.
- `sierra_get_action_plans`: Get action plans. Name, description and type of action plans by id (planId from a lead's activeActionPlans).
- `sierra_lead_source_report`: Lead source report. Leads created in a period (at most 366 days, UTC creation date), grouped by source (default), agent or status. Per group: leads, active (New, Qualify, Active, Prime, Pending), closed, lost (Junk, DoNotContact), other (Archived, Watch), closed\_pct and share\_pct; rows with the most leads first. Counts Sierra's AllExceptDeleted leads: deleted and Blocked leads are not counted. Reads Find Leads (GET /leads/find) by creation date, at most 25 pages of 100 leads; complete:false when that cap ends the read. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (6)

- `sierra_create_lead`: Create lead. Add one new lead. Refused when a lead with this exact email already exists (best-effort check; use sierra\_update\_lead). Without assign\_to\_agent\_\* the lead goes into the site's lead distribution. Sierra creates a website account for the lead with a random password; send\_registration\_email true also emails the lead a welcome message (default false).
- `sierra_update_lead`: Update lead. Change fields of one lead (by id or email). Only the fields you pass change; clear\_fields blanks fields. tags adds tags, remove\_tags removes them. assign\_to\_agent\_\* reassigns the lead.
- `sierra_add_note`: Add note. Add a note to one lead's history. notify\_agent (default true) notifies the lead's agent.
- `sierra_create_task`: Create task. Add a task to one lead, assigned to a user (sierra\_find\_users gives ids). contents is required for type Other. Without by\_user\_id the task is a system task that only the API and managers can edit.
- `sierra_update_task`: Update task. Change one task: assignee, due time, type, text or favorite. Only the fields you pass change; contents is required when the type is Other.
- `sierra_delete_task`: Delete task. Delete one lead task by id. This cannot be undone.

### Your UsefulAPI plan (4)

- `sierra_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sierra_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sierra Interactive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sierra_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sierra Interactive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sierra_cancel_subscription`: Cancel the paid plan. Cancel every paid Sierra Interactive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sierra\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sierra Interactive in Claude or ChatGPT?

Review this week's new leads and their agents. Read a lead's notes, tasks and saved listings. Check a lead's real-time intent score. Report which lead sources bring the most leads. Add a new lead with a follow-up call task. Add a note and update a lead's agent or tags. See [what you can do](https://usefulapi.io/sierra-interactive/#uses) for the details.

### Is this an official Sierra Interactive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sierra Interactive. The server calls the Sierra Interactive API with your own Sierra Interactive access, so it sees only the data that your account can see.

### How do I connect Sierra Interactive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sierra Interactive by UsefulAPI** and the URL `https://sierra-interactive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sierra Interactive API key**. Then turn on **Sierra Interactive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sierra-interactive https://sierra-interactive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sierra-interactive/#connect).

### How do I connect Sierra Interactive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sierra Interactive by UsefulAPI** and the URL `https://sierra-interactive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sierra Interactive API key**. Then install **Sierra Interactive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sierra Interactive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sierra Interactive API key**. See [Before you connect](https://usefulapi.io/sierra-interactive/#setup) for where to find it.

### Do I put my Sierra Interactive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sierra Interactive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sierra Interactive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sierra Interactive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sierra Interactive.

### Can the AI change my Sierra Interactive data?

Yes, if you approve it. 6 of the 22 Sierra Interactive tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sierra_usage_status` is free). They do not change the limits of the Sierra Interactive API, which still apply. Each subscription covers this Sierra Interactive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sierra_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sierra_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sierra_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sierra Interactive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sierra_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sierra Interactive MCP server page](https://usefulapi.io/sierra-interactive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
