# Breezeway MCP server

> Read properties, reservations, tasks and people; create, change and comment on tasks in Breezeway. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Breezeway).

- Server URL: https://breezeway.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/breezeway/

## Connect Breezeway to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Breezeway by UsefulAPI, URL https://breezeway.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Breezeway%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbreezeway.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http breezeway https://breezeway.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install breezeway@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Breezeway by UsefulAPI' https://breezeway.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add breezeway --url https://breezeway.usefulapi.io/mcp`, then `codex mcp login breezeway`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Breezeway by UsefulAPI, URL https://breezeway.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Breezeway by UsefulAPI, URL https://breezeway.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://breezeway.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Breezeway issues API credentials to account holders on request: use the form linked from **developer.breezeway.io → Obtaining Credentials**. Your credentials are used only to get Breezeway access tokens and call the API on your behalf; they are never shown to anyone.

## Example requests

- Which guests check out tomorrow, and at which properties?
- List the open housekeeping tasks for my Beach House property this week.
- Create an urgent maintenance task at the lake cabin: the dishwasher is leaking.
- Close task 74589947 and approve it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Breezeway server only.

## Tools (27)

### Read only (17)

- `breezeway_list_companies`: List companies. Breezeway companies this API client can access, with id and name. Only meaningful for partner / enterprise (cross-company) keys; use the ids as company\_id on other tools. Returns only active, paid companies.
- `breezeway_list_properties`: List properties. List properties (homes) with id, name, address, status, groups, notes and photos. Use the property id as home\_id / property\_id on other tools.
- `breezeway_get_property`: Get property. One property by Breezeway id: address, status, groups, notes (access, wifi, trash, directions...), access code, photos and external references.
- `breezeway_list_property_tags`: List property tags. Property tags configured for the company (id, name). Tags are created in the Breezeway app.
- `breezeway_list_reservations`: List reservations. List reservations with guests, check-in/out dates and times, property, status, tags and access codes. With no filters Breezeway returns reservations whose checkout date is today or later. Use checkin\_from/checkin\_to to see arrivals and checkout\_from/checkout\_to for departures.
- `breezeway_get_reservation`: Get reservation. One reservation by Breezeway id: guests, dates and times, property, status, tags, guest type, access and guest codes.
- `breezeway_list_reservation_tasks`: List tasks linked to a reservation. Tasks linked to one reservation (for example the departure clean), with status, assignees, schedule, costs and supplies.
- `breezeway_list_tasks`: List tasks. List the tasks of ONE property (Breezeway requires a property): status, department, priority, schedule, assignees, costs, supplies, tags and report link. Filter by department, assignee and date ranges (scheduled, finished, created, updated; give both ends of a range).
- `breezeway_get_task`: Get task. One task by id: status, department, priority, schedule, assignees, costs, supplies, tags, timings and report link.
- `breezeway_get_task_comments`: Get task comments. The comments on a task (id, text, created time).
- `breezeway_get_task_requirements`: Get task checklist responses. Checklist requirements of a task and what staff answered or photographed when completing it.
- `breezeway_list_task_tags`: List task tags. Task tags configured for the company (id, name); use the ids when creating or updating tasks.
- `breezeway_list_people`: List people. List staff and contractors: id, name, contact details, role/department, groups, availability and status. Use the ids to assign tasks or comment.
- `breezeway_get_person`: Get person. One person by id: contact details, department, groups, availability and status.
- `breezeway_list_templates`: List task templates. Active task templates (checklists) with id, name and department. Use template\_id when creating a task.
- `breezeway_list_subdepartments`: List subdepartments. Subdepartments of the company (id, name); use subdepartment\_id when creating a task. Cross-company keys must pass reference\_company\_id (the partner's own company id).
- `breezeway_list_supplies`: List supplies. Inventory supplies with stock count, low-stock alert, unit cost and stock status.

### Changes data (6)

- `breezeway_create_task`: Create task. WRITE: create a task at a property (cleaning, inspection, maintenance, safety). Assigned people, and default workers when assign\_default\_workers is true, are notified by Breezeway and the task appears in their schedule. Not idempotent: calling twice creates two tasks. Use breezeway\_list\_properties, \_list\_people, \_list\_templates and \_list\_task\_tags for the ids.
- `breezeway_update_task`: Update task. WRITE: change a task's details (name, department, priority, description, schedule, assignees, tags). Breezeway requires the name on every update: pass the current name to keep it. Only the fields you pass are sent; assignments and tags REPLACE the existing lists. Newly assigned people are notified.
- `breezeway_close_task`: Close task. WRITE: mark a task as finished (closed). It then waits for approval (breezeway\_approve\_task) and can be reopened.
- `breezeway_approve_task`: Approve task. WRITE: move a closed task to Approved. Breezeway only allows this for a task that was closed first.
- `breezeway_reopen_task`: Reopen task. WRITE: reopen a closed task; it goes back to in-progress. With notify\_assignees true, the assignees get a notification that the task was reopened (default false: no notification).
- `breezeway_add_task_comment`: Add task comment. WRITE: add a comment to a task, attributed to a person (company\_people\_id; Breezeway requires it, see breezeway\_list\_people). Comments are visible to the task's staff and may notify them. Not idempotent.

### Your UsefulAPI plan (4)

- `breezeway_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `breezeway_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Breezeway tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `breezeway_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Breezeway (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `breezeway_cancel_subscription`: Cancel the paid plan. Cancel every paid Breezeway subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run breezeway\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Breezeway in Claude or ChatGPT?

See the arrivals and departures for a day. Review the open tasks at one property. Check the supplies that run low. Create an urgent maintenance task at a property. Close a finished task and approve it. Add a comment to a task as a staff member. See [what you can do](https://usefulapi.io/breezeway/#uses) for the details.

### Is this an official Breezeway product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Breezeway. The server calls the Breezeway API with your own Breezeway access, so it sees only the data that your account can see.

### How do I connect Breezeway to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Breezeway by UsefulAPI** and the URL `https://breezeway.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client id** and **Client secret**. Then turn on **Breezeway by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http breezeway https://breezeway.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/breezeway/#connect).

### How do I connect Breezeway to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Breezeway by UsefulAPI** and the URL `https://breezeway.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client id** and **Client secret**. Then install **Breezeway by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Breezeway MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client id** and **Client secret**. See [Before you connect](https://usefulapi.io/breezeway/#setup) for where to find them.

### Do I put my Breezeway key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client id** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Breezeway credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Breezeway API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Breezeway.

### Can the AI change my Breezeway data?

Yes, if you approve it. 6 of the 23 Breezeway tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`breezeway_usage_status` is free). They do not change the limits of the Breezeway API, which still apply. Each subscription covers this Breezeway server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `breezeway_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `breezeway_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `breezeway_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Breezeway tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `breezeway_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Breezeway MCP server page](https://usefulapi.io/breezeway/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
