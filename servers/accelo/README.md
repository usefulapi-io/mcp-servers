# Accelo MCP server

> Manage Accelo companies, contacts, jobs, tasks, tickets and time. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Accelo).

- Server URL: https://accelo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/accelo/

## Connect Accelo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Accelo by UsefulAPI, URL https://accelo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Accelo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faccelo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http accelo https://accelo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install accelo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Accelo by UsefulAPI' https://accelo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add accelo --url https://accelo.usefulapi.io/mcp`, then `codex mcp login accelo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Accelo by UsefulAPI, URL https://accelo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Accelo by UsefulAPI, URL https://accelo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://accelo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accelo client secret**, **Accelo client id** and **Accelo deployment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Register a service application in Accelo → **Configuration → API**. The deployment is the subdomain in `yourcompany.api.accelo.com`.

## Example requests

- List the active projects for Acme Ltd and who manages each one.
- Which invoices are still unpaid for our clients right now?
- Show the sales opportunities currently in our pipeline.
- Add a task called 'Send revised quote' to Acme Ltd's website project.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Accelo server only.

## Tools (27)

### Read only (19)

- `accelo_list_companies`: List companies. List companies (client organizations). Accelo API: GET /api/v0/companies. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_company`: Get a company. Fetch a single company (client organization). Accelo API: GET /api/v0/companies/{id}. Returns { meta, response }.
- `accelo_list_contacts`: List contacts. List contacts (people at companies). Accelo API: GET /api/v0/contacts. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_contact`: Get a contact. Fetch a single contact (a person). Accelo API: GET /api/v0/contacts/{id}. Returns { meta, response }.
- `accelo_list_jobs`: List jobs (projects). List jobs — Accelo "jobs" are projects. Accelo API: GET /api/v0/jobs. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_job`: Get a job (project). Fetch a single job (project). Accelo API: GET /api/v0/jobs/{id}. Returns { meta, response }.
- `accelo_list_tasks`: List tasks. List tasks (units of work logged against an object such as a job or company). Accelo API: GET /api/v0/tasks. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_task`: Get a task. Fetch a single task. Accelo API: GET /api/v0/tasks/{id}. Returns { meta, response }.
- `accelo_list_activities`: List activities. List activities — notes, emails, calls, and meetings logged against objects. Accelo API: GET /api/v0/activities. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_activity`: Get an activity. Fetch a single activity (note/email/call/meeting). Accelo API: GET /api/v0/activities/{id}. Returns { meta, response }.
- `accelo_list_invoices`: List invoices. List invoices. Accelo API: GET /api/v0/invoices. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_invoice`: Get an invoice. Fetch a single invoice. Accelo API: GET /api/v0/invoices/{id}. Returns { meta, response }.
- `accelo_list_prospects`: List prospects (sales). List prospects — sales opportunities in the pipeline. Accelo API: GET /api/v0/prospects. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_prospect`: Get a prospect (sale). Fetch a single prospect (sales opportunity). Accelo API: GET /api/v0/prospects/{id}. Returns { meta, response }.
- `accelo_list_staff`: List staff. List staff (Accelo users in your deployment). Accelo API: GET /api/v0/staff. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_staff`: Get a staff member. Fetch a single staff member. Accelo API: GET /api/v0/staff/{id}. Returns { meta, response }.
- `accelo_list_issues`: List issues (tickets). List issues — support/service tickets. Accelo API: GET /api/v0/issues. Supports \_page/\_limit/\_fields/\_filters/\_search. Returns { meta, response }.
- `accelo_get_issue`: Get an issue (ticket). Fetch a single issue (support/service ticket). Accelo API: GET /api/v0/issues/{id}. Returns { meta, response }.
- `accelo_request`: Raw read request. Power-user escape hatch: GET any Accelo API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the host, starting with a slash, INCLUDING any query string, e.g. "/api/v0/companies?\_limit=1&\_filters=status(1)" or "/api/v0/tasks/123". Returns { meta, response }.

### Changes data (4)

- `accelo_create_company`: Create a company. MUTATES Accelo data: creates a new company (client organization). Accelo API: POST /api/v0/companies (form-encoded). Returns { meta, response } with the created company. (Accelo has no separate delete tool here; to UPDATE, POST to /api/v0/companies/{id}.)
- `accelo_create_contact`: Create a contact. MUTATES Accelo data: creates a new contact (a person). Accelo API: POST /api/v0/contacts (form-encoded). NOTE: a contact's company affiliation is set separately via an affiliation (POST /api/v0/contacts/{id}/affiliations), not on creation. Returns { meta, response } with the created contact.
- `accelo_create_task`: Create a task. MUTATES Accelo data: creates a new task. Accelo tasks are always logged AGAINST an object (a job, company, issue, etc.), so against\_type + against\_id are required. Accelo API: POST /api/v0/tasks (form-encoded). Returns { meta, response }.
- `accelo_create_activity`: Create an activity (log a note/email/call). MUTATES Accelo data: logs an activity (a note, email, call, or meeting) against an object. This is the highest-value safe write — e.g. add a note/comment to a job or company. against\_type + against\_id say what it is logged against (required). Accelo API: POST /api/v0/activities (form-encoded). Returns { meta, response }.

### Your UsefulAPI plan (4)

- `accelo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `accelo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Accelo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `accelo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Accelo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `accelo_cancel_subscription`: Cancel the paid plan. Cancel every paid Accelo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run accelo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Accelo in Claude or ChatGPT?

Check the status of client projects. Find which invoices clients still owe. Summarize the sales pipeline. Review open support tickets. Add a task or log an activity. Look up or add a company and contact. See [what you can do](https://usefulapi.io/accelo/#uses) for the details.

### Is this an official Accelo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Accelo. The server calls the Accelo API with your own Accelo access, so it sees only the data that your account can see.

### How do I connect Accelo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Accelo by UsefulAPI** and the URL `https://accelo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Accelo client secret**, **Accelo client id** and **Accelo deployment**. Then turn on **Accelo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http accelo https://accelo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/accelo/#connect).

### How do I connect Accelo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Accelo by UsefulAPI** and the URL `https://accelo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Accelo client secret**, **Accelo client id** and **Accelo deployment**. Then install **Accelo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Accelo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Accelo client secret**, **Accelo client id** and **Accelo deployment**. See [Before you connect](https://usefulapi.io/accelo/#setup) for where to find them.

### Do I put my Accelo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Accelo client secret**, **Accelo client id** and **Accelo deployment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Accelo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Accelo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Accelo.

### Can the AI change my Accelo data?

Yes, if you approve it. 4 of the 23 Accelo tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`accelo_usage_status` is free). They do not change the limits of the Accelo API, which still apply. Each subscription covers this Accelo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `accelo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `accelo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `accelo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Accelo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `accelo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Accelo MCP server page](https://usefulapi.io/accelo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
