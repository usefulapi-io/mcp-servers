# HR Partner MCP server

> Read employees, leave, absences, timesheets, reviews and job listings in HR Partner. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HR Partner).

- Server URL: https://hr-partner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hr-partner/

## Connect HR Partner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HR Partner by UsefulAPI, URL https://hr-partner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HR%20Partner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhr-partner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hr-partner https://hr-partner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hr-partner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HR Partner by UsefulAPI' https://hr-partner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hr-partner --url https://hr-partner.usefulapi.io/mcp`, then `codex mcp login hr-partner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HR Partner by UsefulAPI, URL https://hr-partner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HR Partner by UsefulAPI, URL https://hr-partner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hr-partner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HR Partner company API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In HR Partner go to **Setup → Configure → Integrations**, switch on **API access** (it is off by default) and copy the key. Anyone with the key can read your company data, so keep it secret.

## Example requests

- Who is on leave next week?
- Show the annual leave balances for the Warehouse department.
- Which job listings are published right now?
- List the timesheet entries for employee EMP001 in March.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HR Partner server only.

## Tools (22)

### Read only (18)

- `hrpartner_get_company`: Get company details. Get the basic company record: name, slug, subdomain, subscription status and expiry, employee counts and timezone. Use it to confirm which company the key belongs to.
- `hrpartner_list_employees`: List employees. List employees with name, code, department, location, group, position, employment status and start and finish dates. Personal data: filter by department, location or status where you can.
- `hrpartner_get_employee`: Get an employee. Get one employee by employee code: profile, department, location, position, employment status and dates.
- `hrpartner_list_leave_requests`: List leave requests. List leave requests (time off requested or booked) with dates, type, status and employee. The date filter finds requests that START in the range; it does not return leave that began earlier.
- `hrpartner_get_leave_request`: Get a leave request. Get one leave request by id.
- `hrpartner_list_leave_balances`: List leave balances. List leave balances per employee and leave policy: entitlement, balance, carryover, units and the next reset date.
- `hrpartner_list_absences`: List absences. List absence records: leave taken or added, reason, dates, duration and status. Some records hold health details (sick reason, physician, certificate): filter tightly.
- `hrpartner_list_timesheets`: List timesheets. List timesheet entries: employee, project, date, hours and notes. Filter by employee or date range.
- `hrpartner_list_jobs`: List job listings. List job listings with title, department, location, position, employment status, publish dates and active state.
- `hrpartner_get_job`: Get a job listing. Get one job listing by job id (its slug).
- `hrpartner_list_applicants`: List applicants. Search applicants by name or email. Applicants are personal data (contact details, answers, uploads): search narrowly.
- `hrpartner_get_applicant`: Get an applicant. Get one applicant by applicant id.
- `hrpartner_list_goals`: List goals. List employee and company goals: description, type, due date, completion and status.
- `hrpartner_list_reviews`: List performance reviews. List performance reviews: employee, reviewer, type, date, status and outcome. Performance data is sensitive: filter by employee or date.
- `hrpartner_list_checklists`: List onboarding checklists. List checklist items (for example onboarding or offboarding tasks) per employee, with status and template name.
- `hrpartner_list_training`: List training. List training records per employee: course, type, dates, status and cost. Filter by employee or department.
- `hrpartner_list_company_holidays`: List company holidays. List the company public holidays (dates and names) set up in HR Partner.
- `hrpartner_list_lookup_values`: List lookup values. List the values behind a dropdown in HR Partner, for example departments, absence\_reasons, absence\_statuses, asset\_types, benefit\_types or education\_types. Use these values as filters in other tools.

### Your UsefulAPI plan (4)

- `hrpartner_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hrpartner_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HR Partner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hrpartner_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HR Partner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hrpartner_cancel_subscription`: Cancel the paid plan. Cancel every paid HR Partner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hrpartner\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HR Partner in Claude or ChatGPT?

Check leave requests that start in a date range. Check leave balances before planning time off. Track job listings and applicants. Check timesheet hours for one employee. Review onboarding checklist progress. See [what you can do](https://usefulapi.io/hr-partner/#uses) for the details.

### Is this an official HR Partner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HR Partner. The server calls the HR Partner API with your own HR Partner access, so it sees only the data that your account can see.

### How do I connect HR Partner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HR Partner by UsefulAPI** and the URL `https://hr-partner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HR Partner company API key**. Then turn on **HR Partner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hr-partner https://hr-partner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hr-partner/#connect).

### How do I connect HR Partner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HR Partner by UsefulAPI** and the URL `https://hr-partner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HR Partner company API key**. Then install **HR Partner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HR Partner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HR Partner company API key**. See [Before you connect](https://usefulapi.io/hr-partner/#setup) for where to find it.

### Do I put my HR Partner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HR Partner company API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HR Partner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HR Partner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HR Partner.

### Can the AI change my HR Partner data?

All 18 HR Partner tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hrpartner_usage_status` is free). They do not change the limits of the HR Partner API, which still apply. Each subscription covers this HR Partner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hrpartner_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hrpartner_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hrpartner_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HR Partner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hrpartner_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HR Partner MCP server page](https://usefulapi.io/hr-partner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
