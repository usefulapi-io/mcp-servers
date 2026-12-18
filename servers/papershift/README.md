# Papershift MCP server

> Read Papershift absences, vacation, time tracking and shifts; request and review absences. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Papershift).

- Server URL: https://papershift.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/papershift/

## Connect Papershift to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Papershift by UsefulAPI, URL https://papershift.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Papershift%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpapershift.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http papershift https://papershift.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install papershift@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Papershift by UsefulAPI' https://papershift.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add papershift --url https://papershift.usefulapi.io/mcp`, then `codex mcp login papershift`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Papershift by UsefulAPI, URL https://papershift.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Papershift by UsefulAPI, URL https://papershift.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://papershift.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Papershift API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Papershift → gear icon → **Account settings → API** (Account Admin only; the paid Papershift API add-on must be active). New keys can read and write; edit the key's permissions to make it read-only if you only want to look things up. Your key is used only to call the Papershift API on your behalf; it is never shown to anyone.

## Example requests

- Who is absent next week, and which absence requests are still pending?
- How many vacation days does Anna have left this year?
- Show last week's tracked hours for the Berlin location.
- Approve Ben's vacation request for 3-7 November.
- List the open shifts for tomorrow and who is assigned to them.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Papershift server only.

## Tools (30)

### Read only (20)

- `papershift_get_account`: Get account. The Papershift account this API key belongs to (id and name). A quick way to check the connection.
- `papershift_list_locations`: List locations. List all locations (sites/companies inside the account) with id, name and status. Most other tools need a location id from here.
- `papershift_get_location`: Get location. One location by id.
- `papershift_list_working_areas`: List working areas. List working areas (departments/stations shifts are planned in), optionally for one location. Use the ids for shifts and time trackings.
- `papershift_list_users`: List employees. List employees (users) with name, email, status, contract basics and their location, working-area and tag ids. Filter by location, working area or tag. 25 per page.
- `papershift_get_user`: Get employee. One employee by id: contact data, status, locations, working areas, tags and profile fields.
- `papershift_list_tags`: List tags. List the tags of a location (labels on shifts, time trackings and employees).
- `papershift_list_absence_types`: List absence types. List the absence types of a location (vacation, sick leave, ...) with id, title and rules. Use the ids to create absences.
- `papershift_list_absences`: List absences. List absences (vacation, sick leave, ...) that fall between two dates, optionally for one employee or location. Shows type title, times, hours, vacation days and whether it is confirmed. 25 per page.
- `papershift_get_absence`: Get absence. One absence by id, with its status, confirmation, hours and vacation days.
- `papershift_list_vacation_entitlements`: List vacation entitlements. An employee's vacation entitlements (planned days, spent days, expiry, carry-over) for the given period. Use it to answer 'how many vacation days does X have left'. 25 per page.
- `papershift_list_time_trackings`: List time trackings. List worked-time entries (clock-ins) from a start date, optionally to an end date and for one employee. Shows start, end, break time, location, employee and whether confirmed. 25 per page.
- `papershift_get_time_tracking`: Get time tracking. One worked-time entry by id, with its breaks, tags and break total.
- `papershift_list_evaluations`: List evaluations (daily hours). An employee's daily evaluations: target, planned and actual hours, vacation and compensation per day. Use it for overtime and balance questions. 25 per page.
- `papershift_list_target_hours`: List target hours. An employee's contractual target hours (weekly/monthly rhythm and hours per weekday) over time. 25 per page.
- `papershift_list_payrolls`: List payrolls. An employee's payroll entries (paid hours, salary, bonus, time-account start/end per period). Sensitive pay data. 25 per page.
- `papershift_list_shifts`: List shifts. List planned shifts of a location between two dates, optionally for one working area or tags. Shows start, end, number of employees needed, note and visibility. Assigned employees: papershift\_list\_shift\_assignments. 25 per page.
- `papershift_get_shift`: Get shift. One shift by id.
- `papershift_list_shift_assignments`: List shift assignments. Who is assigned to a shift and who has applied for it (user id and name).
- `papershift_list_availabilities`: List availabilities. The times an employee has marked as available between two dates. 25 per page.

### Changes data (6)

- `papershift_create_absence`: Create absence. WRITE: record an absence (vacation, sick leave, ...) for an employee. Get the absence type id from papershift\_list\_absence\_types and the user id from papershift\_list\_users. Whether it counts immediately or waits for approval depends on the absence type and the account's approval rules; the employee may be notified. Papershift calculates the paid hours and vacation days.
- `papershift_review_absence`: Confirm, reject or reset an absence. WRITE: decide on an absence request. action 'confirm' approves it (it then counts against vacation days and the plan), 'reject' declines it, 'reset' puts a decided absence back to pending. The employee is typically notified of the decision. Find ids with papershift\_list\_absences.
- `papershift_create_time_tracking`: Create time tracking. WRITE: add a worked-time entry for an employee after the fact (start, end and break minutes) in a location and working area. It changes the employee's recorded hours and balance. Ids from papershift\_list\_locations, papershift\_list\_working\_areas and papershift\_list\_users.
- `papershift_confirm_time_tracking`: Confirm time tracking. WRITE: confirm (approve) a worked-time entry so it counts as final for payroll and balances. Find ids with papershift\_list\_time\_trackings.
- `papershift_create_shift`: Create shift. WRITE: plan a new shift in a location and working area for a number of employees. Set visible to true only if employees should see it right away (default: left to the account's setting). Assign people afterwards with papershift\_assign\_user\_to\_shift.
- `papershift_assign_user_to_shift`: Assign employee to shift. WRITE: put an employee on a shift (or, with application true, record them as having applied for it). The employee is typically notified of the assignment. An already assigned user is re-assigned. Returns the shift's assigned and applied users.

### Your UsefulAPI plan (4)

- `papershift_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `papershift_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Papershift tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `papershift_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Papershift (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `papershift_cancel_subscription`: Cancel the paid plan. Cancel every paid Papershift subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run papershift\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Papershift in Claude or ChatGPT?

See who is absent and how many vacation days are left. Review tracked hours and overtime. Check planned shifts and who is assigned. Record an absence or decide on a request. Add or confirm worked time. Plan a shift and assign employees. See [what you can do](https://usefulapi.io/papershift/#uses) for the details.

### Is this an official Papershift product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Papershift. The server calls the Papershift API with your own Papershift access, so it sees only the data that your account can see.

### How do I connect Papershift to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Papershift by UsefulAPI** and the URL `https://papershift.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Papershift API key**. Then turn on **Papershift by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http papershift https://papershift.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/papershift/#connect).

### How do I connect Papershift to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Papershift by UsefulAPI** and the URL `https://papershift.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Papershift API key**. Then install **Papershift by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Papershift MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Papershift API key**. See [Before you connect](https://usefulapi.io/papershift/#setup) for where to find it.

### Do I put my Papershift key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Papershift API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Papershift credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Papershift API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Papershift.

### Can the AI change my Papershift data?

Yes, if you approve it. 6 of the 26 Papershift tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`papershift_usage_status` is free). They do not change the limits of the Papershift API, which still apply. Each subscription covers this Papershift server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `papershift_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `papershift_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `papershift_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Papershift tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `papershift_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Papershift MCP server page](https://usefulapi.io/papershift/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
