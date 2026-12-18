# Truein MCP server

> Read staff, punches, timesheets, leave and schedules; record punches and leave in Truein. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Truein).

- Server URL: https://truein.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/truein/

## Connect Truein to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Truein by UsefulAPI, URL https://truein.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Truein%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftruein.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http truein https://truein.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install truein@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Truein by UsefulAPI' https://truein.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add truein --url https://truein.usefulapi.io/mcp`, then `codex mcp login truein`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Truein by UsefulAPI, URL https://truein.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Truein by UsefulAPI, URL https://truein.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://truein.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Truein access key ID** and **Truein secret access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in the Truein admin dashboard under the API or integration settings. Optionally paste the **Subscription-key** (API Access Key) too: the staff list, punch pairs and daily attendance log need it. Your keys are used only to call the Truein API on your behalf and to derive a private account id.

## Example requests

- Who clocked in late at our Leeds site this week?
- Show the timesheet summary for March for all staff at site ST0022.
- Which employees have leave requests waiting for approval?
- List spoof-alert punches from the last 7 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Truein server only.

## Tools (24)

### Read only (16)

- `truein_list_employees`: List employees. List staff master records (employee id, name, status, manager). Use status=active to see current staff. Truein GET /apis/ext/attendance/v1.0/getEmployeeDtls.
- `truein_list_punch_pairs`: List punch pairs. List clock-in and clock-out punch pairs for all staff, 1000 records per call. Send lastUid=0 first, then the uid of the last record for the next page. Filters on the clock-in time. Truein GET /apis/ext/attendance/v1.0/inOutDtls.
- `truein_get_daily_attendance_log`: Get daily attendance log. Get the attendance log for one day: who was present, absent or late. Paginated by lastUid (send 0 first). Truein GET /apis/ext/attendance/v1.0/dailyAttendanceLog.
- `truein_get_punch_log`: Get punch log. Get raw punch records (each clock event) for a time window or employee. Paginated by lastUid. Truein GET /ext/v1/time-tracking/getPunchLog.
- `truein_get_timesheet_summary`: Get timesheet summary. Get the hours worked per employee for a date range, optionally with leave split and job-wise totals. Truein GET /ext/v1/timesheet/getTimesheetSummary.
- `truein_get_leave`: Get leave requests. List leave requests with their approval status for a site or employee. Truein GET /ext/v1/leave/getLeave.
- `truein_get_leave_lite`: Get leave-lite requests. List leave-lite requests (short leave) with approval status. Truein GET /ext/v1/leave/getLeaveLite.
- `truein_get_schedule`: Get shift schedule. Get who is scheduled on which shift and job for a date at a site. Paginated. Truein GET /ext/v1/schedule/getSchedule.
- `truein_get_shifts`: List shifts. List shift definitions (code, name, start and end times) for a site. Truein GET /ext/v1/shift/getShifts.
- `truein_get_client_sites`: List client sites. List sites (work locations) with their codes. Truein GET /ext/v1/client-site/getClientSites.
- `truein_get_regions`: List regions. List regions that group sites. Truein GET /ext/v1/region/getRegions.
- `truein_get_public_holidays`: List public holidays. List public holidays for a year or a date. Truein GET /ext/v1/holiday/getPublicHoliday.
- `truein_get_geofencing_locations`: List geofence locations. List the geofenced locations used for GPS attendance at a site. Truein GET /ext/v1/geofencing-location/getGeoFencingLocations.
- `truein_get_spoof_punches`: List spoof alerts. List punches that Truein flagged as possible spoofing (for example a photo held up to the camera). Truein GET /ext/v1/alerts/getSpoofPunches.
- `truein_get_kiosk_devices`: List kiosk devices. List the kiosk (punch device) records for a site. Truein GET /ext/v1/kiosk-device/getKioskDevice.
- `truein_get_punch_checklist_answers`: Get punch checklist answers. Get the answers staff gave to the punch checklist questions for a date. Truein GET /ext/v1/timesheet/getPunchChecklistAnswers.

### Changes data (4)

- `truein_clock_in`: Clock an employee in. WRITE: record a clock-in punch for an employee at a site, at the given time. Truein POST /v1/time-tracking/clockIn. Geofenced sites may reject a punch without a photo or location.
- `truein_clock_out`: Clock an employee out. WRITE: record a clock-out punch for an employee at a site, at the given time. Truein POST /v1/time-tracking/clockOut.
- `truein_request_leave`: Request leave. WRITE: submit a leave-lite request for an employee for the given dates. The request then waits for approval. Truein POST /ext/v1/leave/addLeaveLite.
- `truein_cancel_leave_request`: Cancel a leave request. WRITE: cancel a leave-lite request for an employee on the given dates. Truein POST /ext/v1/leave/cancelLeaveLiteStatus.

### Your UsefulAPI plan (4)

- `truein_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `truein_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Truein tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `truein_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Truein (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `truein_cancel_subscription`: Cancel the paid plan. Cancel every paid Truein subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run truein\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Truein in Claude or ChatGPT?

Find late arrivals on one day. Summarise the hours worked. Review leave waiting for approval. Check spoof alerts. Record a clock punch or leave request. See [what you can do](https://usefulapi.io/truein/#uses) for the details.

### Is this an official Truein product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Truein. The server calls the Truein API with your own Truein access, so it sees only the data that your account can see.

### How do I connect Truein to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Truein by UsefulAPI** and the URL `https://truein.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Truein access key ID** and **Truein secret access key**. Then turn on **Truein by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http truein https://truein.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/truein/#connect).

### How do I connect Truein to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Truein by UsefulAPI** and the URL `https://truein.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Truein access key ID** and **Truein secret access key**. Then install **Truein by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Truein MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Truein access key ID** and **Truein secret access key**. See [Before you connect](https://usefulapi.io/truein/#setup) for where to find them.

### Do I put my Truein key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Truein access key ID** and **Truein secret access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Truein credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Truein API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Truein.

### Can the AI change my Truein data?

Yes, if you approve it. 4 of the 20 Truein tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`truein_usage_status` is free). They do not change the limits of the Truein API, which still apply. Each subscription covers this Truein server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `truein_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `truein_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `truein_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Truein tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `truein_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Truein MCP server page](https://usefulapi.io/truein/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
