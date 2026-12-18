# Kolay IK MCP server

> Read employees, leave and payroll; create leave, time records and events in Kolay IK. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kolay IK).

- Server URL: https://kolay-ik.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kolay-ik/

## Connect Kolay IK to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kolay IK by UsefulAPI, URL https://kolay-ik.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kolay%20IK%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkolay-ik.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kolay-ik https://kolay-ik.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kolay-ik@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kolay IK by UsefulAPI' https://kolay-ik.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kolay-ik --url https://kolay-ik.usefulapi.io/mcp`, then `codex mcp login kolay-ik`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kolay IK by UsefulAPI, URL https://kolay-ik.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kolay IK by UsefulAPI, URL https://kolay-ik.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kolay-ik.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kolay IK API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Kolay IK under **Ayarlar → Geliştirici Ayarları → API Token Oluştur**. Give the token only the scopes you need (and an expiry date if you like) and leave the IP allowlist empty. Never paste your Kolay IK password here. HR data is personal data: the token acts with its scopes on your employees' records, and it is used only to call the Kolay IK API on your behalf.

## Example requests

- Who is on leave next week?
- How many days of annual leave does Ayse Yilmaz have left?
- List the overtime records still waiting for approval this month.
- Add a calendar event for the all-hands meeting on Friday at 15:00.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kolay IK server only.

## Tools (34)

### Read only (22)

- `kolayik_get_me`: Get the token's user. The Kolay IK user the API token belongs to: id, name, email, work email. A cheap check that the connection works.
- `kolayik_list_people`: List people. List employees (id, first and last name), 60 per page. By default only active employees; set status to terminated for people who left. Search by name with q. Filter by hire date (active people) or termination date (terminated people). The reply has total, currentPage and lastPage; request the next page with page. POST /v2/person/list (a read).
- `kolayik_get_person`: Get a person. Full profile of one employee: contact data, employment dates, contract, units, compensation and custom data fields. National id numbers and bank numbers are removed.
- `kolayik_get_person_summary`: Get a person summary. Short profile of one employee: name, contact data, current units (company, location, department, position) and manager.
- `kolayik_get_person_leave_balances`: Get leave balances. Leave entitlement of one employee per leave type: earned, used, carried over and unused days.
- `kolayik_list_person_trainings`: List a person's trainings. Trainings assigned to one employee.
- `kolayik_list_person_fields`: List person data fields. The custom data fields a person can have (fieldToken, type, category). Use the fieldToken in kolayik\_update\_person and kolayik\_create\_person.
- `kolayik_list_units`: List organization units. The organization tree: unit types (company, branch, department, position ...) and their items with ids.
- `kolayik_list_approval_processes`: List approval processes. The approval chains configured in the account (leave, expense and similar), with their steps and approvers. Filter by name or by a person in the steps.
- `kolayik_list_leaves`: List leave records. List leave (time off) records, newest data first as the vendor orders them. Filter by status, a date range or one person. Each record has the leave type, dates, person, replacement, status (approved/waiting/rejected) and used days.
- `kolayik_get_leave`: Get a leave record. One leave record with type, dates, return date, comment, person, replacement person, status and used days.
- `kolayik_list_timelogs`: List timelogs. List time records (work hours, overtime) with person, start and end, minutes used, status and type. Filter by person, type, status and date range. The reply has searchCount, totalCount, page and limit. POST /v2/timelog/list (a read).
- `kolayik_get_timelog`: Get a timelog. One time record by id.
- `kolayik_list_transactions`: List transactions. List employee transactions (expenses, advance payments, bonuses, overtime pay, deductions) with amount, currency, status, paid flag and items. Filter by person, type, status, paid and date range. POST /v2/transaction/list (a read).
- `kolayik_get_transaction`: Get a transaction. One transaction (expense, advance, bonus ...) with its items.
- `kolayik_list_expense_categories`: List expense categories. Expense categories of the account (for example taxi, meals), optionally filtered by title or enabled state.
- `kolayik_list_payrolls`: List payroll periods. Payroll runs of a year: id, period, number of employees, payslips created, errors and total employer cost. Needs a token with the payroll:list scope. Use the id with kolayik\_get\_payroll\_sheet.
- `kolayik_get_payroll_sheet`: Get a payroll sheet. The full payroll sheet (carsaf bordro) of one payroll run: every employee's gross, net, tax and insurance columns. This is sensitive salary data of all employees (or the filtered ones). Needs a token with the payroll-sheet:view scope. Filter by name, status, salary period, insurance, tax, expense center or units. POST /v2/payroll-sheet/view/{id} (a read).
- `kolayik_list_events`: List calendar events. List company calendar events (meetings, holidays) with title, start, end and comment. Filter by text and date range. The reply has searchCount, totalCount, page and limit.
- `kolayik_get_event`: Get a calendar event. One calendar event.
- `kolayik_list_trainings`: List trainings. List the trainings defined in the account. Filter by title text. The reply has searchCount, totalCount, page and limit.
- `kolayik_get_training`: Get a training. One training with its details.

### Changes data (8)

- `kolayik_create_leave`: Create a leave record. WRITE: records leave for an employee and deducts the used days from their balance. The vendor may approve it immediately, and it is visible to the employee and their manager. Find the leave type id in an existing leave record (kolayik\_list\_leaves) or the person's balances (kolayik\_get\_person\_leave\_balances). Not idempotent: a second call creates a second record.
- `kolayik_create_timelog`: Create a timelog. WRITE: adds a time record (work hours or overtime) for an employee. With status approved it counts immediately (overtime may flow into payroll); with waiting it enters the approval process. Not idempotent: a second call creates a second record.
- `kolayik_delete_timelog`: Delete a timelog. WRITE (destructive): permanently deletes one time record. This cannot be undone.
- `kolayik_create_event`: Create a calendar event. WRITE: adds an event to the company calendar, visible to the employees who see it. Not idempotent.
- `kolayik_update_event`: Update a calendar event. WRITE: changes the title, times or comment of a calendar event (the vendor requires title, start and end).
- `kolayik_delete_event`: Delete a calendar event. WRITE (destructive): permanently deletes one calendar event. This cannot be undone.
- `kolayik_create_person`: Create a person. WRITE: adds a new employee (only first and last name are required). Creates a real HR record that may send the person an invitation, depending on the account settings. Not idempotent: calling it twice creates a duplicate. Further data goes in data\_fields (see kolayik\_list\_person\_fields).
- `kolayik_update_person`: Update a person. WRITE: changes basic data of one employee; only the fields you pass change. Pass null for an optional field to clear it. Further data goes in data\_fields (see kolayik\_list\_person\_fields). Changes the HR record immediately.

### Your UsefulAPI plan (4)

- `kolayik_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kolayik_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kolay IK tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kolayik_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kolay IK (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kolayik_cancel_subscription`: Cancel the paid plan. Cancel every paid Kolay IK subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kolayik\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kolay IK in Claude or ChatGPT?

Check who is on leave. Read leave balances for an employee. Review time records waiting for approval. Record leave for an employee. Add a company calendar event. Update an employee's basic data. See [what you can do](https://usefulapi.io/kolay-ik/#uses) for the details.

### Is this an official Kolay IK product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kolay IK. The server calls the Kolay IK API with your own Kolay IK access, so it sees only the data that your account can see.

### How do I connect Kolay IK to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kolay IK by UsefulAPI** and the URL `https://kolay-ik.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kolay IK API token**. Then turn on **Kolay IK by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kolay-ik https://kolay-ik.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kolay-ik/#connect).

### How do I connect Kolay IK to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kolay IK by UsefulAPI** and the URL `https://kolay-ik.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kolay IK API token**. Then install **Kolay IK by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kolay IK MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kolay IK API token**. See [Before you connect](https://usefulapi.io/kolay-ik/#setup) for where to find it.

### Do I put my Kolay IK key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kolay IK API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kolay IK credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kolay IK API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kolay IK.

### Can the AI change my Kolay IK data?

Yes, if you approve it. 8 of the 30 Kolay IK tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kolayik_usage_status` is free). They do not change the limits of the Kolay IK API, which still apply. Each subscription covers this Kolay IK server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kolayik_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kolayik_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kolayik_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kolay IK tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kolayik_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kolay IK MCP server page](https://usefulapi.io/kolay-ik/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
