# Workfeed MCP server

> Review staffing, availability and leave; create or update shifts with confirmation. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Workfeed).

- Server URL: https://workfeed.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/workfeed/

## Connect Workfeed to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Workfeed by UsefulAPI, URL https://workfeed.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Workfeed%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fworkfeed.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http workfeed https://workfeed.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install workfeed@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Workfeed by UsefulAPI' https://workfeed.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add workfeed --url https://workfeed.usefulapi.io/mcp`, then `codex mcp login workfeed`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Workfeed by UsefulAPI, URL https://workfeed.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Workfeed by UsefulAPI, URL https://workfeed.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://workfeed.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workfeed company ID** and **Workfeed API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Requires **Workfeed Pro+**. Generate a dedicated key in **Settings → Integrations → Workfeed API** and copy its company ID. Paste the raw key without Bearer. Workfeed keys have full read/write access; this connector offers only documented reads and confirmed shift changes, with no deletes or employee writes. Scheduling staff fields omit national IDs, banking, tax, wages, emergency contacts and custom fields; free-text leave notes are omitted. Requested workforce/business data passes through UsefulAPI to your selected AI client and its model provider. Revoke this key in Workfeed integration settings to stop vendor access. Usage and billing are per Workfeed company, shared across its keys; rotating a key keeps that identity. This is an independent integration.

## Example requests

- Review next week's staffing and unassigned shifts by department.
- Compare staff availability and overlapping leave before changing the rota.
- Show daily labor costs and revenue for this department.
- Create or update a shift only after I approve the exact changes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Workfeed server only.

## Tools (21)

### Read only (15)

- `workfeed_list_departments`: List departments. Department names and IDs. GET /departments. Unpaginated vendor response, bounded to5000rows and2MiB here.
- `workfeed_list_roles`: List roles. Roles and their department IDs. GET /roles. Unpaginated vendor response, bounded to5000rows and2MiB here.
- `workfeed_list_employees`: List scheduling staff. Scheduling/contact fields only; excludes national IDs, banking, tax, emergency contacts, wages, addresses and custom fields. GET /employees. Unpaginated vendor response, bounded to5000rows and2MiB here.
- `workfeed_get_settings`: Get scheduling settings. Pay-period and shift-break settings. GET /settings. Unpaginated vendor response, bounded to5000rows and2MiB here.
- `workfeed_list_salary_supplements`: List salary supplements. Read supplement definitions, not flex-hour supplements. Duration days are inclusive in company timezone. GET /salary-supplements. Unpaginated vendor response, bounded to5000rows and2MiB here.
- `workfeed_get_employee`: Get scheduling staff member. Read one selected employee. Staff responses exclude payroll identifiers; leave notes are omitted.
- `workfeed_get_shift`: Get a shift. Read one selected shift. Staff responses exclude payroll identifiers; leave notes are omitted.
- `workfeed_get_leave`: Get leave. Read one selected leave. Staff responses exclude payroll identifiers; leave notes are omitted.
- `workfeed_get_availability`: Get availability. Read one selected availability. Staff responses exclude payroll identifiers; leave notes are omitted.
- `workfeed_list_shifts`: List shifts. Read shifts whose start\>=startFrom and start\<startTo (not overlap). Maximum93days per request here. Optional role and department must agree. No vendor pagination parameter is invented.
- `workfeed_list_leaves`: List overlapping leave. Read any leave overlapping from/to, including leave beginning before the range. Max93days here. Free-text leave notes omitted. Repeated employeeIDs/typeIDs filters; includeDeleted defaults true upstream.
- `workfeed_list_availabilities`: List availability. Read contained records: start\>=from AND end\<to, max93days here. End exactly at to is excluded; allow an extra second beyond the last desired end. This differs from leave overlap.
- `workfeed_list_department_days`: List stored department days. Read stored daily notes, manual revenue, extra labor and targets; from inclusive/to exclusive company-zone days, max93days here. Array may include null for unstored days. Calculated labor totals use get\_department\_stats.
- `workfeed_get_department_day`: Get a stored department day. Read one stored daily record; a successful null means no data is stored for that day.
- `workfeed_get_department_stats`: Get department labor and revenue. Calculated per-day laborCost/revenue, with from/to inclusive company-zone days, at most31days. Prefer laborCost here: shift grossPay is0 for monthly-paid staff. laborPercentage null when revenue0 is not0%.

### Changes data (2)

- `workfeed_create_shift`: Create a confirmed shift. Create one shift after the user approves its exact staff, role and times. confirm:true is mandatory. released:true publishes it and cannot be undone through this connector. employeeID:null creates an unassigned shift. No automatic retry; inspect before retrying an uncertain outcome.
- `workfeed_update_shift`: Update a confirmed shift. Update one shift after user review; confirm:true required. Pre-reads current shift, optionally rejects stale expectedUpdateTime, and never changes either original UTC calendar day. Vendor additionally enforces company-date rules. Published shifts cannot be unpublished. No deletes or automatic write retries; inspect uncertain outcomes.

### Your UsefulAPI plan (4)

- `workfeed_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `workfeed_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Workfeed tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `workfeed_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Workfeed (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `workfeed_cancel_subscription`: Cancel the paid plan. Cancel every paid Workfeed subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run workfeed\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Workfeed in Claude or ChatGPT?

Review next week’s staffing. Check availability and overlapping leave. Review daily labor costs and revenue. Create an approved shift. Update an existing shift after review. See [what you can do](https://usefulapi.io/workfeed/#uses) for the details.

### Is this an official Workfeed product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Workfeed. The server calls the Workfeed API with your own Workfeed access, so it sees only the data that your account can see.

### How do I connect Workfeed to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Workfeed by UsefulAPI** and the URL `https://workfeed.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workfeed company ID** and **Workfeed API key**. Then turn on **Workfeed by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http workfeed https://workfeed.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/workfeed/#connect).

### How do I connect Workfeed to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Workfeed by UsefulAPI** and the URL `https://workfeed.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workfeed company ID** and **Workfeed API key**. Then install **Workfeed by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Workfeed MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workfeed company ID** and **Workfeed API key**. See [Before you connect](https://usefulapi.io/workfeed/#setup) for where to find them.

### Do I put my Workfeed key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workfeed company ID** and **Workfeed API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Workfeed credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Workfeed API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Workfeed.

### Can the AI change my Workfeed data?

Yes, if you approve it. 2 of the 17 Workfeed tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`workfeed_usage_status` is free). They do not change the limits of the Workfeed API, which still apply. Each subscription covers this Workfeed server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `workfeed_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `workfeed_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `workfeed_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Workfeed tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `workfeed_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Workfeed MCP server page](https://usefulapi.io/workfeed/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
