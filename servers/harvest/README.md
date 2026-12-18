# Harvest MCP server

> Read time entries, projects, clients, tasks and invoices; log and update tracked time. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Harvest).

- Server URL: https://harvest.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/harvest/

## Connect Harvest to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Harvest by UsefulAPI, URL https://harvest.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Harvest%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fharvest.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http harvest https://harvest.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install harvest@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Harvest by UsefulAPI' https://harvest.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add harvest --url https://harvest.usefulapi.io/mcp`, then `codex mcp login harvest`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Harvest by UsefulAPI, URL https://harvest.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Harvest by UsefulAPI, URL https://harvest.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://harvest.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Harvest personal access token** and **Harvest Account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token at **id.getharvest.com → Developers**; the Account ID is shown next to it. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many hours did my team log last week, split by project?
- Which invoices are still unpaid for Acme Ltd?
- What expenses were logged this month and are not yet billed?
- Which projects are currently active and who are the clients?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Harvest server only.

## Tools (24)

### Read only (15)

- `harvest_list_time_entries`: List time entries. List time entries, optionally filtered by user, project, client, task, date range, running/billed status, or updated-since. Paginated.
- `harvest_get_time_entry`: Get time entry. Retrieve a single time entry by id.
- `harvest_list_projects`: List projects. List projects, optionally filtered by active status or client, or updated-since. Paginated.
- `harvest_get_project`: Get project. Retrieve a single project by id.
- `harvest_list_clients`: List clients. List clients, optionally filtered by active status or updated-since. Paginated.
- `harvest_get_client`: Get client. Retrieve a single client by id.
- `harvest_list_tasks`: List tasks. List tasks (the billable/non-billable work categories that can be assigned to projects), optionally filtered by active status or updated-since. Paginated.
- `harvest_list_users`: List users. List users in the account, optionally filtered by active status or updated-since. Paginated.
- `harvest_get_current_user`: Get current user. Retrieve the currently authenticated user (whom the access token belongs to).
- `harvest_list_project_assignments`: List my project assignments. List the authenticated user's active project assignments — the projects and their assignable tasks the current user can log time against (use this to find the project\_id + task\_id for harvest\_create\_time\_entry). Paginated.
- `harvest_list_invoices`: List invoices. List invoices, optionally filtered by client, project, state, date range, or updated-since. Paginated.
- `harvest_get_invoice`: Get invoice. Retrieve a single invoice by id, including its line items.
- `harvest_list_estimates`: List estimates. List estimates, optionally filtered by client, state, date range, or updated-since. Paginated.
- `harvest_list_expenses`: List expenses. List expenses, optionally filtered by user, client, project, date range, billed status, or updated-since. Paginated.
- `harvest_get_company`: Get company. Retrieve the company/account settings for the authenticated account (name, currency, time/date formats, week start, feature flags).

### Changes data (5)

- `harvest_create_time_entry`: Create time entry. Create a time entry. Requires project\_id, task\_id and spent\_date. Provide `hours` to log a specific duration; OR provide `started_time` (+ optional `ended_time`) for a timestamped entry; OR omit both to start a running timer (on a timestamp-tracking account). Use harvest\_list\_project\_assignments to find valid project\_id + task\_id. Harvest REST: POST /time\_entries. WRITE — creates data.
- `harvest_update_time_entry`: Update time entry. Update an existing time entry's hours, notes, spent date, or project/task. Only the fields you provide are changed. Harvest REST: PATCH /time\_entries/{id}. WRITE — modifies data.
- `harvest_stop_time_entry`: Stop running time entry. Stop a currently running time entry (no-op error if it is already stopped). Harvest REST: PATCH /time\_entries/{id}/stop. WRITE — modifies data.
- `harvest_restart_time_entry`: Restart stopped time entry. Restart a previously stopped time entry, resuming its timer (error if it is already running). Harvest REST: PATCH /time\_entries/{id}/restart. WRITE — modifies data.
- `harvest_delete_time_entry`: Delete time entry. Permanently delete a time entry by id. This cannot be undone. Harvest REST: DELETE /time\_entries/{id}. WRITE — destroys data.

### Your UsefulAPI plan (4)

- `harvest_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `harvest_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Harvest tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `harvest_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Harvest (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `harvest_cancel_subscription`: Cancel the paid plan. Cancel every paid Harvest subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run harvest\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Harvest in Claude or ChatGPT?

Summarize hours logged by project, client or person. Find unpaid invoices for a client. List expenses that are not yet billed. Log hours or start, stop and restart a timer. Fix or delete a wrong time entry. See [what you can do](https://usefulapi.io/harvest/#uses) for the details.

### Is this an official Harvest product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Harvest. The server calls the Harvest API with your own Harvest access, so it sees only the data that your account can see.

### How do I connect Harvest to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Harvest by UsefulAPI** and the URL `https://harvest.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Harvest personal access token** and **Harvest Account ID**. Then turn on **Harvest by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http harvest https://harvest.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/harvest/#connect).

### How do I connect Harvest to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Harvest by UsefulAPI** and the URL `https://harvest.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Harvest personal access token** and **Harvest Account ID**. Then install **Harvest by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Harvest MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Harvest personal access token** and **Harvest Account ID**. See [Before you connect](https://usefulapi.io/harvest/#setup) for where to find them.

### Do I put my Harvest key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Harvest personal access token** and **Harvest Account ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Harvest credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Harvest API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Harvest.

### Can the AI change my Harvest data?

Yes, if you approve it. 5 of the 20 Harvest tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`harvest_usage_status` is free). They do not change the limits of the Harvest API, which still apply. Each subscription covers this Harvest server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `harvest_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `harvest_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `harvest_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Harvest tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `harvest_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Harvest MCP server page](https://usefulapi.io/harvest/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
