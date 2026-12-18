# CentreCareOS MCP server

> Read students, parents, attendance, invoices, rooms and daily reports in CentreCareOS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CentreCareOS).

- Server URL: https://centrecareos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/centrecareos/

## Connect CentreCareOS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CentreCareOS by UsefulAPI, URL https://centrecareos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CentreCareOS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcentrecareos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http centrecareos https://centrecareos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install centrecareos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CentreCareOS by UsefulAPI' https://centrecareos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add centrecareos --url https://centrecareos.usefulapi.io/mcp`, then `codex mcp login centrecareos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CentreCareOS by UsefulAPI, URL https://centrecareos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CentreCareOS by UsefulAPI, URL https://centrecareos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://centrecareos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key id** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in CentreCareOS under **API Settings** (Enterprise plan). Give the key read scopes only. The secret is shown once. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Who is checked in at our center today?
- Which invoices are still pending, and for which families?
- How many children are in each room compared with the room capacity?
- Show the daily report summary for yesterday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CentreCareOS server only.

## Tools (28)

### Read only (24)

- `centrecareos_list_students`: List students. List all children (students) of your school with enrollment status. Needs the students:read scope. Read-only.
- `centrecareos_list_parents`: List parents. List parent and guardian records of your school. Needs the parents:read scope. Read-only.
- `centrecareos_list_rooms`: List rooms. List classrooms with capacity and assigned staff. Needs the rooms:read scope. Read-only.
- `centrecareos_list_staff`: List staff. List staff members of your school. Needs the staff:read scope. Read-only.
- `centrecareos_list_billing_plans`: List billing plans. List billing plans and plan metadata. Needs the billing:read scope. Read-only.
- `centrecareos_list_student_billing_plans`: List student plan assignments. List active billing plan assignments per student. Needs the billing:read scope. Read-only.
- `centrecareos_list_billing_students`: List billing summary by student. List billing summary rows, one per student. Needs the billing:read scope. Read-only.
- `centrecareos_billing_overview`: Billing overview. Get billing overview metrics of the school. Needs the billing:read scope. Read-only.
- `centrecareos_list_waitlist`: List waitlist. List waitlist entries (admissions intake). Needs the waitlist:read scope. Read-only.
- `centrecareos_list_calendar_events`: List calendar events. List school calendar events. Needs the calendar:read scope. Read-only.
- `centrecareos_list_menus`: List menus. List menus and meal plans. Needs the menus:read scope. Read-only.
- `centrecareos_list_incident_reports`: List incident reports. List incident reports. Needs the incidents:read scope. Read-only.
- `centrecareos_list_forms`: List forms. List form definitions. Needs the forms:read scope. Read-only.
- `centrecareos_get_school`: Get school profile. Get the school profile. Needs the school:read scope. Read-only.
- `centrecareos_get_student`: Get student. Get one student record by id. Needs the students:read scope. Read-only.
- `centrecareos_get_parent`: Get parent. Get one parent with the linked students. Needs the parents:read scope. Read-only.
- `centrecareos_get_room`: Get room. Get one room with student and staff assignments. Needs the rooms:read scope. Read-only.
- `centrecareos_get_staff_member`: Get staff member. Get details of one staff member. Needs the staff:read scope. Read-only.
- `centrecareos_get_attendance_record`: Get attendance record. Get one attendance record. Needs the attendance:read scope. Read-only.
- `centrecareos_get_invoice`: Get invoice. Get one invoice with its payment history. Needs the billing:read scope. Read-only.
- `centrecareos_list_attendance`: List attendance. List check-in and check-out records. Filter by date (yyyy-mm-dd). Needs the attendance:read scope. Read-only.
- `centrecareos_list_invoices`: List invoices. List invoices. Filter by status or student. Needs the billing:read scope. Read-only.
- `centrecareos_list_payments`: List payments. List payment records. Filter by invoice. Needs the billing:read scope. Read-only.
- `centrecareos_daily_report_summary`: Daily report summary. Get the daily report summary of a day (yyyy-mm-dd). Needs the daily\_reports:read scope. Read-only.

### Your UsefulAPI plan (4)

- `centrecareos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `centrecareos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CentreCareOS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `centrecareos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CentreCareOS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `centrecareos_cancel_subscription`: Cancel the paid plan. Cancel every paid CentreCareOS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run centrecareos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CentreCareOS in Claude or ChatGPT?

See who is checked in today. Find pending invoices by family. Compare room headcount with capacity. Read the daily report summary. Review the admissions waitlist. Check incident reports and the calendar. See [what you can do](https://usefulapi.io/centrecareos/#uses) for the details.

### Is this an official CentreCareOS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CentreCareOS. The server calls the CentreCareOS API with your own CentreCareOS access, so it sees only the data that your account can see.

### How do I connect CentreCareOS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CentreCareOS by UsefulAPI** and the URL `https://centrecareos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key id** and **API secret**. Then turn on **CentreCareOS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http centrecareos https://centrecareos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/centrecareos/#connect).

### How do I connect CentreCareOS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CentreCareOS by UsefulAPI** and the URL `https://centrecareos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key id** and **API secret**. Then install **CentreCareOS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CentreCareOS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key id** and **API secret**. See [Before you connect](https://usefulapi.io/centrecareos/#setup) for where to find them.

### Do I put my CentreCareOS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key id** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CentreCareOS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CentreCareOS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CentreCareOS.

### Can the AI change my CentreCareOS data?

All 24 CentreCareOS tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`centrecareos_usage_status` is free). They do not change the limits of the CentreCareOS API, which still apply. Each subscription covers this CentreCareOS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `centrecareos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `centrecareos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `centrecareos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CentreCareOS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `centrecareos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CentreCareOS MCP server page](https://usefulapi.io/centrecareos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
