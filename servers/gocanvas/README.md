# GoCanvas MCP server

> Read GoCanvas forms, submissions, users, dispatches and reference data; create dispatches. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoCanvas).

- Server URL: https://gocanvas.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gocanvas/

## Connect GoCanvas to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoCanvas by UsefulAPI, URL https://gocanvas.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoCanvas%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgocanvas.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gocanvas https://gocanvas.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gocanvas@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoCanvas by UsefulAPI' https://gocanvas.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gocanvas --url https://gocanvas.usefulapi.io/mcp`, then `codex mcp login gocanvas`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoCanvas by UsefulAPI, URL https://gocanvas.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoCanvas by UsefulAPI, URL https://gocanvas.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gocanvas.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In GoCanvas, open your **profile → API Settings** (administrator) and create an **OAuth application**; copy the client ID and the client secret (shown only once). API v3 is included in the Pro and Max plans or available as an add-on. The server acts as the user who owns the application and sees what that user can see. Your credentials are used only to call the GoCanvas API on your behalf and to derive a private account id.

## Example requests

- Which inspection forms were submitted this week, and by whom?
- Show me the answers of the latest completed safety checklist.
- List my field users and the departments they belong to.
- Dispatch the site inspection form to Maria for tomorrow at 8 AM.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GoCanvas server only.

## Tools (27)

### Read only (21)

- `gocanvas_get_me`: Get the connected GoCanvas user. The user who owns the connected OAuth application: id, login, company id and name, default department and role. Use it to learn the default department id.
- `gocanvas_list_forms`: List GoCanvas forms. Forms (mobile form definitions) the connected user can see: id, name, status, version, department. Paged, 100 per page. Use gocanvas\_get\_form for a form's fields (entries).
- `gocanvas_get_form`: Get a GoCanvas form definition. One form definition, including its screens and entries (field ids and labels). Use format 'flat' for the simplest list of fields (what you need to read submissions or create a dispatch), 'nested' (default) for the full structure, 'metadata' or 'minimal' for less.
- `gocanvas_list_form_reports`: List report definitions of a GoCanvas form. The report (PDF) definitions attached to a form: id, name, format, whether emailed by default. Paged.
- `gocanvas_list_submissions`: List GoCanvas submissions. Completed forms (submissions): id, form, number, created time, department, user, status. At least one of form\_id, user\_id or user\_email is required (user\_id and user\_email cannot be combined). Default status is completed. Dates filter created\_at. Paged, 100 per page. Use gocanvas\_get\_submission for the answers.
- `gocanvas_get_submission`: Get a GoCanvas submission. One submission with all its responses (entry id, label, type, value). Accepts the numeric submission id or the client GUID.
- `gocanvas_list_submission_revisions`: List revisions of a GoCanvas submission. The revision history of a submission (who changed it and when). Paged.
- `gocanvas_list_users`: List GoCanvas users. Users of the company: id, name, email, enabled. Paged, 100 per page.
- `gocanvas_get_user`: Get a GoCanvas user. One user by id: name, login, contact data, default department and role.
- `gocanvas_list_departments`: List GoCanvas departments. Departments of the company: id, name, description. The pseudo department -1 'All' is included.
- `gocanvas_list_department_users`: List users of a GoCanvas department. The users in one department with their department role.
- `gocanvas_list_dispatches`: List GoCanvas dispatches. Dispatches (jobs sent to field workers): id, form, assignee, status, schedule. At least one of user\_id, department\_id or form\_id is required. Dates are ISO-8601. Paged.
- `gocanvas_get_dispatch`: Get a GoCanvas dispatch. One dispatch by id with its pre-filled responses, schedule and status.
- `gocanvas_list_customers`: List GoCanvas customers. Customers (contacts of the Project Management view): individuals or businesses, optionally tied to a site. Paged.
- `gocanvas_list_projects`: List GoCanvas projects. Projects of the Project Management view. Paged.
- `gocanvas_list_sites`: List GoCanvas sites. Sites (job locations) of the Project Management view. Paged.
- `gocanvas_list_reference_data`: List GoCanvas reference data sets. Reference data (lookup tables used by forms): id, name, columns, version. Without department\_id the user's default department is used.
- `gocanvas_get_reference_data`: Get a GoCanvas reference data set. One reference data set with its rows.
- `gocanvas_list_groups`: List GoCanvas groups. User groups: id, name, and the forms and users assigned. Paged.
- `gocanvas_list_workflows`: List GoCanvas workflows. Workflows (handoff chains between users) the connected user takes part in, with their handoff states and the count of tasks available to claim. Paged.
- `gocanvas_list_locations`: List GoCanvas tracker locations. GPS location events of field users (needs the tracker feature). start\_date and end\_date are required and may span at most 7 days. Omit user\_id for all users of the company. Paged.

### Changes data (2)

- `gocanvas_create_dispatch`: Create a GoCanvas dispatch. WRITE: creates a dispatch, a job that appears on the assignee's mobile device (immediate\_dispatch is sent at once, with a push notification when send\_notification is true; scheduled\_dispatch needs scheduled\_at and scheduled\_end). Responses pre-fill the assignee's form (entry ids from gocanvas\_get\_form). Without assignee\_id the dispatch stays unassigned. Not idempotent: calling twice creates two dispatches. Media fields cannot be pre-filled.
- `gocanvas_mark_dispatch_received`: Mark a GoCanvas dispatch as received. WRITE: acknowledges a dispatch (status becomes received). Only works for a dispatch in the assigned state that is assigned to the connected user; repeating it is refused by GoCanvas.

### Your UsefulAPI plan (4)

- `gocanvas_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gocanvas_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoCanvas tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gocanvas_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoCanvas (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gocanvas_cancel_subscription`: Cancel the paid plan. Cancel every paid GoCanvas subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gocanvas\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoCanvas in Claude or ChatGPT?

List our forms and their fields. Find submissions and read their answers. List field users and their departments. Check the dispatches sent to field workers. Dispatch a form to a field worker. Check where field users were. See [what you can do](https://usefulapi.io/gocanvas/#uses) for the details.

### Is this an official GoCanvas product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoCanvas. The server calls the GoCanvas API with your own GoCanvas access, so it sees only the data that your account can see.

### How do I connect GoCanvas to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoCanvas by UsefulAPI** and the URL `https://gocanvas.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **GoCanvas by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gocanvas https://gocanvas.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gocanvas/#connect).

### How do I connect GoCanvas to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoCanvas by UsefulAPI** and the URL `https://gocanvas.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **GoCanvas by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoCanvas MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/gocanvas/#setup) for where to find them.

### Do I put my GoCanvas key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoCanvas credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoCanvas API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoCanvas.

### Can the AI change my GoCanvas data?

Yes, if you approve it. 2 of the 23 GoCanvas tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gocanvas_usage_status` is free). They do not change the limits of the GoCanvas API, which still apply. Each subscription covers this GoCanvas server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gocanvas_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gocanvas_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gocanvas_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoCanvas tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gocanvas_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoCanvas MCP server page](https://usefulapi.io/gocanvas/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
