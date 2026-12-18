# BambooHR MCP server

> Read employee records, time off, saved reports and applicants in BambooHR. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BambooHR).

- Server URL: https://bamboohr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bamboohr/

## Connect BambooHR to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BambooHR by UsefulAPI, URL https://bamboohr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BambooHR%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbamboohr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bamboohr https://bamboohr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bamboohr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BambooHR by UsefulAPI' https://bamboohr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bamboohr --url https://bamboohr.usefulapi.io/mcp`, then `codex mcp login bamboohr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BambooHR by UsefulAPI, URL https://bamboohr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BambooHR by UsefulAPI, URL https://bamboohr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bamboohr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **BambooHR subdomain (the part before .bamboohr.com)**, then sign in with your BambooHR account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your employee directory, employee records, time off, saved reports and applicant tracking data. It changes BambooHR data only when you approve or deny a time-off request. Your company must approve this integration before you connect. Your BambooHR admin can revoke access at any time.

## Example requests

- Who is out of the office next week?
- Show the job title and department of employee 4.
- How many vacation days does employee 12 have left until the end of the year?
- Which applicants applied for the Account Executive job?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BambooHR server only.

## Tools (17)

### Read only (11)

- `bamboohr_get_company`: Get company. Get the BambooHR company connected to this login: id, name, subdomain and API base URL.
- `bamboohr_get_employees_directory`: Get employee directory. List the employee directory: names, job titles, departments, locations and photos.
- `bamboohr_get_employee`: Get employee. Get one employee's fields. Pass fields to choose the values returned (for example firstName,lastName,jobTitle).
- `bamboohr_get_employee_table`: Get employee table. Get the rows of one employee table, for example jobInfo. Some tables need extra scopes; a 403 names the missing access.
- `bamboohr_list_fields`: List employee fields. List the employee field definitions of the company. Use these names in bamboohr\_get\_employee.
- `bamboohr_list_time_off_types`: List time-off types. List the time-off types of the company, for example vacation or sick leave.
- `bamboohr_list_time_off_requests`: List time-off requests. List time-off requests whose dates fall between start and end. Filter by employee, status or type.
- `bamboohr_list_whos_out`: List who is out. List the employees who have time off inside a date range.
- `bamboohr_get_time_off_balance`: Get time-off balance. Get one employee's time-off balance up to an end date.
- `bamboohr_get_report`: Get saved report. Run a saved company report by id and return its rows as JSON. The report's own filters apply.
- `bamboohr_list_job_applications`: List job applications. List applicant tracking applications, optionally for one job or matching a search. Needs access to applicant tracking.

### Changes data (2)

- `bamboohr_approve_time_off_request`: Approve time-off request. WRITE: approve one time-off request as its approver. The request stays requested while other approvers must still act. Ask the user before approving.
- `bamboohr_deny_time_off_request`: Deny time-off request. WRITE: deny one time-off request. A denial is final and ends the approval chain. Ask the user before denying.

### Your UsefulAPI plan (4)

- `bamboohr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bamboohr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BambooHR tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bamboohr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BambooHR (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bamboohr_cancel_subscription`: Cancel the paid plan. Cancel every paid BambooHR subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bamboohr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BambooHR in Claude or ChatGPT?

See who is out of the office. Check an employee's time-off balance. Read an employee's job record. Run a saved company report. Review applicants for a job. See [what you can do](https://usefulapi.io/bamboohr/#uses) for the details.

### Is this an official BambooHR product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BambooHR. The server calls the BambooHR API with your own BambooHR access, so it sees only the data that your account can see.

### How do I connect BambooHR to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BambooHR by UsefulAPI** and the URL `https://bamboohr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BambooHR subdomain (the part before .bamboohr.com)**, then sign in to **BambooHR** and approve the access. Then turn on **BambooHR by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bamboohr https://bamboohr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bamboohr/#connect).

### How do I connect BambooHR to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BambooHR by UsefulAPI** and the URL `https://bamboohr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BambooHR subdomain (the part before .bamboohr.com)**, then sign in to **BambooHR** and approve the access. Then install **BambooHR by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BambooHR MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A BambooHR account. You sign in to BambooHR and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **BambooHR subdomain (the part before .bamboohr.com)**, then sign in with your BambooHR account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BambooHR credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BambooHR API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in BambooHR at any time.

### Can the AI change my BambooHR data?

Yes, if you approve it. 2 of the 13 BambooHR tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bamboohr_usage_status` is free). They do not change the limits of the BambooHR API, which still apply. Each subscription covers this BambooHR server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bamboohr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bamboohr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bamboohr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BambooHR tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bamboohr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BambooHR MCP server page](https://usefulapi.io/bamboohr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
