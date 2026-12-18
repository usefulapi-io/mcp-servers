# Aladtec MCP server

> Read schedules, open shifts, time off, time clock and payroll reports in Aladtec. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aladtec).

- Server URL: https://aladtec.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aladtec/

## Connect Aladtec to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aladtec by UsefulAPI, URL https://aladtec.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aladtec%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faladtec.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aladtec https://aladtec.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aladtec@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aladtec by UsefulAPI' https://aladtec.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aladtec --url https://aladtec.usefulapi.io/mcp`, then `codex mcp login aladtec`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aladtec by UsefulAPI, URL https://aladtec.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aladtec by UsefulAPI, URL https://aladtec.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aladtec.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aladtec server name**, **System name**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your API address has the form **https://secureN.aladtec.com/\<system\>/api/v2**. Enter secureN and the system name. Aladtec Support issues the client ID and secret for each system (888.749.5550, support@aladtec.com). The client secret gives full read access to your system's data: keep it private. Some member fields and routes return null or an error until Aladtec enables them for the API profile. This server reads data only and never writes.

## Example requests

- Who is scheduled on the night shift next Monday?
- Which open shifts need cover this week?
- Show the time off requests that are still pending.
- Who is clocked in right now, and at which kiosk?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Aladtec server only.

## Tools (28)

### Read only (24)

- `aladtec_list_members`: List members. List members with their Member Database attributes, sorted by last name. Attributes not enabled for the API return null. Read only.
- `aladtec_list_employee_types`: List employee types. List the employee types of the system, for example full time or part time. Read only.
- `aladtec_list_custom_attributes`: List custom attributes. List the custom Member Database attribute definitions. Read only.
- `aladtec_get_availability`: Get member availability. Get the availability of members for a date and time range. Read only.
- `aladtec_list_time_off`: List time off. List time off requests in a range. Approved requests only, unless statuses includes pending. Read only.
- `aladtec_list_schedules`: List schedules. List the schedules of the system, in the order set on the Setup page. Read only.
- `aladtec_list_position_qualifications`: List position qualifications. List the unique position qualifications. Read only.
- `aladtec_list_scheduled_time`: List scheduled time. List scheduled time ranges for a period, with the member and position for each. Read only.
- `aladtec_list_open_time`: List open time. List time ranges where no member is scheduled, for finding shifts that need cover. Up to one month per request. Read only.
- `aladtec_list_members_scheduled_now`: List members scheduled now. List each member scheduled at the time of the request, with the schedule and position. Read only.
- `aladtec_list_schedule_notes`: List schedule notes. List schedule notes by calendar date. Up to one year per request. Read only.
- `aladtec_list_extra_hours`: List extra hours. List extra hours in a past period. Read only.
- `aladtec_list_paycodes`: List paycodes. List the active paycodes that can be applied to time clock time. Read only.
- `aladtec_list_kiosks`: List time clock kiosks. List the active kiosks that members use to clock in and out. Read only.
- `aladtec_list_time_clock_records`: List time clock records. List time clock records in a range. Members still clocked in are left out. Read only.
- `aladtec_list_clocked_in_members`: List clocked-in members. List the members clocked in at the time of the request. Read only.
- `aladtec_list_events`: List events. List events (title, description, location) in a date and time range. Read only.
- `aladtec_list_shift_labels`: List shift labels. List shift labels, such as A/B/C or Red/Gold/Black, for a date range. Read only.
- `aladtec_list_work_groups`: List work groups. List all work groups, which hold the scheduling and overtime rules for members. Read only.
- `aladtec_list_time_types`: List time types. List the unique time types that can be applied to scheduled time. Read only.
- `aladtec_list_accrual_banks`: List accrual banks. List all time off accrual banks. Read only.
- `aladtec_get_accrual_balances`: Get accrual balances. Get the hours in each accrual bank for a list of members. Read only.
- `aladtec_get_configuration`: Get configuration. Get the configuration settings of the system. Read only.
- `aladtec_get_payroll_report`: Get payroll report. Run the payroll report export for a range. Pass next\_token from the previous reply to get the next page. Read only.

### Your UsefulAPI plan (4)

- `aladtec_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aladtec_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aladtec tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aladtec_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aladtec (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aladtec_cancel_subscription`: Cancel the paid plan. Cancel every paid Aladtec subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aladtec\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aladtec in Claude or ChatGPT?

See who is on shift and who is clocked in now. Find open shifts that need cover this week. Review time off requests that are still pending. Prepare payroll from time clock records. Check accrual balances and work group rules. See [what you can do](https://usefulapi.io/aladtec/#uses) for the details.

### Is this an official Aladtec product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aladtec. The server calls the Aladtec API with your own Aladtec access, so it sees only the data that your account can see.

### How do I connect Aladtec to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aladtec by UsefulAPI** and the URL `https://aladtec.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aladtec server name**, **System name**, **Client ID** and **Client secret**. Then turn on **Aladtec by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aladtec https://aladtec.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aladtec/#connect).

### How do I connect Aladtec to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aladtec by UsefulAPI** and the URL `https://aladtec.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aladtec server name**, **System name**, **Client ID** and **Client secret**. Then install **Aladtec by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aladtec MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aladtec server name**, **System name**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/aladtec/#setup) for where to find them.

### Do I put my Aladtec key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aladtec server name**, **System name**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aladtec credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aladtec API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aladtec.

### Can the AI change my Aladtec data?

All 24 Aladtec tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aladtec_usage_status` is free). They do not change the limits of the Aladtec API, which still apply. Each subscription covers this Aladtec server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aladtec_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aladtec_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aladtec_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aladtec tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aladtec_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aladtec MCP server page](https://usefulapi.io/aladtec/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
