# Clean Smarts MCP server

> Read shifts, hours, issues and inspections; create assignments and time entries in Clean Smarts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clean Smarts).

- Server URL: https://clean-smarts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clean-smarts/

## Connect Clean Smarts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clean Smarts by UsefulAPI, URL https://clean-smarts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clean%20Smarts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclean-smarts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clean-smarts https://clean-smarts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clean-smarts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clean Smarts by UsefulAPI' https://clean-smarts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clean-smarts --url https://clean-smarts.usefulapi.io/mcp`, then `codex mcp login clean-smarts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clean Smarts by UsefulAPI, URL https://clean-smarts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clean Smarts by UsefulAPI, URL https://clean-smarts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clean-smarts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Service account key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Clean Smarts under Company Settings, Security, Service Accounts (Expert plan). Use a service account, not your login password. The key is sent only to the Clean Smarts API on your behalf.

## Example requests

- Which locations have hours over budget this month?
- List the open supply requests for the Harbor office
- Show the check-ins that are still open for user 42 this week
- Create a new location for 12 Main Street, Austin, TX

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clean Smarts server only.

## Tools (39)

### Read only (23)

- `cleansmarts_get_services`: List services. List the service types on the account. Their ids are the description\_id of cleansmarts\_create\_job. API: get\_services.
- `cleansmarts_list_locations`: List locations. List the locations (sites) this key can see, with their ids and addresses. Optionally one parent location or archived ones only. API: get\_user\_orgs.
- `cleansmarts_get_location`: Get a location. Get one location by id: name, address, notes and settings. API: get\_location.
- `cleansmarts_get_location_contracts`: Get contracts of a location. List the contracts attached to one location. API: get\_contracts\_by\_org.
- `cleansmarts_list_users`: List users. List users (staff and customers) with their status, locations and modules. Filter by status, location or group. API: get\_users.
- `cleansmarts_get_user`: Get a user. Get one user by id: name, contact details, language and assigned locations. API: get\_user.
- `cleansmarts_list_jobs`: List jobs. List jobs (recurring work) at a location or group, optionally modified in a date range. API: get\_jobs.
- `cleansmarts_list_shifts`: List shifts. List the shifts (or inspections) of a location for a date. API: get\_shifts\_by\_location.
- `cleansmarts_get_shift`: Get a shift. Get one shift by id on a date. API: get\_shift.
- `cleansmarts_list_assignments`: List assignments. List the assignments (a user on a shift or job for dates). Filter by location or shift. API: get\_assignments.
- `cleansmarts_list_hours_worked`: List hours worked. List the hours worked (check-ins) for a date range, per user or location. API: get\_hours\_worked.
- `cleansmarts_get_pay_period_hours`: Get pay period hours. Get the hours of a pay period for a location or user, with the prior period for comparison. API: get\_hours\_payperiod.
- `cleansmarts_get_budget_to_actual`: Get budget-to-actual hours. Get the budgeted and the worked hours for a date range, per day or week and per user or location. The vendor's own report endpoint. API: get\_hours\_budget\_to\_actual.
- `cleansmarts_get_check_in`: Get a check-in. Get one check-in (time entry) by id: times, user, location, notes and pay code. API: get\_check\_in.
- `cleansmarts_list_issues`: List issues. List the issues (problems reported at a location) with their status and dates. API: get\_issues.
- `cleansmarts_get_issue`: Get an issue. Get one issue by id: status, description, location and attachments. API: get\_issue.
- `cleansmarts_list_completed_inspections`: List completed inspections. List the inspections completed in a date range at a location or group. API: get\_completed\_inspections.
- `cleansmarts_get_inspection`: Get an inspection. Get one inspection by id: its scores, tasks and comments. API: get\_inspection.
- `cleansmarts_get_location_supplies`: Get supplies of a location. List the supplies stocked for one location and job. API: get\_supplies\_by\_location.
- `cleansmarts_list_supply_requests`: List supply requests. List supply requests by status and date range, at a location or group. API: get\_supply\_requests.
- `cleansmarts_get_supply_request`: Get a supply request. Get one supply request by id with its items. API: get\_supply\_request.
- `cleansmarts_list_checklists`: List checklists. List the checklists of one location. API: get\_checklists.
- `cleansmarts_list_messages`: List messages of a location. List the messages sent in one location. Only new messages if only\_new is set. API: get\_messages\_by\_location.

### Changes data (12)

- `cleansmarts_create_user`: Create a user. Create one user on the account (one record). Set is\_customer for a customer login. The vendor decides what it sends to the new user. API: create\_user.
- `cleansmarts_create_job`: Create a job. Create one job (recurring work) at a location. description\_id is the service id from cleansmarts\_get\_services. API: create\_job.
- `cleansmarts_create_assignment`: Create an assignment. Assign one user to one location (and optionally a shift or job) for a date range. One record. API: create\_assignment.
- `cleansmarts_remove_assignment`: Remove a user from a shift. Remove one user's assignment to one shift for a date range. This cannot be undone with this server. API: remove\_assigned\_user\_schedule.
- `cleansmarts_create_time_entry`: Create a time entry. Create one time entry (a web check-in) for a user at a location. One record. API: create\_check\_in\_web.
- `cleansmarts_update_check_in`: Update a check-in. Change one check-in: its time, notes or pay code. Send only the fields to change. API: update\_check\_in.
- `cleansmarts_remove_check_in`: Remove a check-in. Remove one check-in (time entry) by id. This cannot be undone with this server. API: remove\_check\_in.
- `cleansmarts_update_issue`: Update an issue status. Set the status of one issue at a location. One record. API: update\_issue.
- `cleansmarts_update_supply_request`: Update a supply request. Change the status, PO number or notes of one supply request. One record. API: update\_supply\_request.
- `cleansmarts_create_checklist`: Create a checklist. Create one checklist with a description. One record. API: create\_checklist.
- `cleansmarts_create_location`: Create a location. Create one location (site) with its address. One record. API: create\_org.
- `cleansmarts_update_location`: Update a location. Change the name, address or cleaner notes of one location. Send only the fields to change. One record. API: update\_org.

### Your UsefulAPI plan (4)

- `cleansmarts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cleansmarts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clean Smarts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cleansmarts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clean Smarts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cleansmarts_cancel_subscription`: Cancel the paid plan. Cancel every paid Clean Smarts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cleansmarts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clean Smarts in Claude or ChatGPT?

Compare budgeted and worked hours. Review open issues and supply requests. Update an issue or a supply request. Assign a user to a shift. Add a time entry or correct a check-in. See [what you can do](https://usefulapi.io/clean-smarts/#uses) for the details.

### Is this an official Clean Smarts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clean Smarts. The server calls the Clean Smarts API with your own Clean Smarts access, so it sees only the data that your account can see.

### How do I connect Clean Smarts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clean Smarts by UsefulAPI** and the URL `https://clean-smarts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Service account key**. Then turn on **Clean Smarts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clean-smarts https://clean-smarts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clean-smarts/#connect).

### How do I connect Clean Smarts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clean Smarts by UsefulAPI** and the URL `https://clean-smarts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Service account key**. Then install **Clean Smarts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clean Smarts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Service account key**. See [Before you connect](https://usefulapi.io/clean-smarts/#setup) for where to find it.

### Do I put my Clean Smarts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Service account key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clean Smarts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clean Smarts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clean Smarts.

### Can the AI change my Clean Smarts data?

Yes, if you approve it. 12 of the 35 Clean Smarts tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cleansmarts_usage_status` is free). They do not change the limits of the Clean Smarts API, which still apply. Each subscription covers this Clean Smarts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cleansmarts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cleansmarts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cleansmarts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clean Smarts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cleansmarts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clean Smarts MCP server page](https://usefulapi.io/clean-smarts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
