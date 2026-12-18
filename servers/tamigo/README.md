# Tamigo MCP server

> Read Tamigo departments, employees, shifts, absences and opening hours; register attendance. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tamigo).

- Server URL: https://tamigo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tamigo/

## Connect Tamigo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tamigo by UsefulAPI, URL https://tamigo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tamigo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftamigo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tamigo https://tamigo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tamigo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tamigo by UsefulAPI' https://tamigo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tamigo --url https://tamigo.usefulapi.io/mcp`, then `codex mcp login tamigo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tamigo by UsefulAPI, URL https://tamigo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tamigo by UsefulAPI, URL https://tamigo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tamigo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application name** and **Application key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Tamigo administrator creates the key in Tamigo under **Configuration → Web Services (API)**: enter a name, then choose **Create Key**. The key is tied to your company; the web-services API may need to be enabled in your Tamigo package. Your key is used only to call the Tamigo API on your behalf; it is never shown to anyone.

## Example requests

- Which departments do we have in Tamigo, and what are their keys?
- Show planned vs worked hours per employee for last week.
- Who is absent next week and is it approved?
- List all employees with their roles and contract hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tamigo server only.

## Tools (12)

### Read only (6)

- `tamigo_list_departments`: List departments. List all departments (shops, restaurants, units) of the company: DepartmentId (a GUID, used by other tools), DepartmentKey (the POS key set in Tamigo), Name, IsDefault and ParentDepartmentId.
- `tamigo_list_employees`: List employees. List all employees of the company (basic): EmployeeId, Name, Email, IsPlanner, PosKey (the employee key used by the attendance tool) and DepartmentRoles. For contract, wage and absence-balance details use tamigo\_list\_employee\_details.
- `tamigo_list_employee_details`: List employee details. Detailed employee records, 500 per page in alphabetical order: contact data, roles per department, home department, contract hours, wage type and history, absence balances, competencies, custom columns, notes and availability. Bank details and ID numbers are never returned. Large pages are returned in slices: pass the reply's next\_page and next\_offset to continue.
- `tamigo_list_shifts`: List shifts (original, planned, worked). Per employee and day, the original rota, the planned (current) rota and the worked (timesheet) hours for a date range, with department, employee POS key, email and wage number. Use it for payroll checks, hours worked vs planned and who worked when. Shift values are hours.
- `tamigo_list_absences`: List absences. All absences (holiday, sickness, leave) that overlap a date range: employee, department, absence type, start and end, and whether it is approved or rejected.
- `tamigo_get_opening_hours`: Get opening hours. Normal and special opening hours per department for a date range.

### Changes data (2)

- `tamigo_register_attendance`: Register check-ins / check-outs. WRITE: register check-in and check-out times in the Tamigo timesheet, for one or many employees (the same call a POS system makes). Each entry names a department key and an employee key (the POS keys set in Tamigo under Configuration -\> Departments / POS Keys; they are shown by tamigo\_list\_departments and tamigo\_list\_employees) and EITHER a check\_in\_time OR a check\_out\_time, in chronological order per employee. A break is registered by giving the same activity\_name (for example Lunch, SmallBreak) on its check-in and its check-out. Tamigo may round the times by the company's rules, and the reply echoes the times actually registered. This changes worked hours and wages: it is not undone by repeating it, so confirm the entries first.
- `tamigo_upload_daily_revenue`: Upload daily revenue. WRITE: import daily revenue per department into Tamigo (the same call a cash-register system makes), used for revenue-based planning and KPIs. Each row is a department key (the POS key set in Tamigo), a date and a revenue amount (a plain number with a dot as decimal separator). A date that already has revenue for that department may be overwritten by Tamigo, so confirm the rows first.

### Your UsefulAPI plan (4)

- `tamigo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tamigo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tamigo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tamigo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tamigo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tamigo_cancel_subscription`: Cancel the paid plan. Cancel every paid Tamigo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tamigo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tamigo in Claude or ChatGPT?

Compare planned and worked hours. See who is absent and if it is approved. List employees with roles and contract hours. Check departments and opening hours. Register attendance or upload daily revenue. See [what you can do](https://usefulapi.io/tamigo/#uses) for the details.

### Is this an official Tamigo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tamigo. The server calls the Tamigo API with your own Tamigo access, so it sees only the data that your account can see.

### How do I connect Tamigo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tamigo by UsefulAPI** and the URL `https://tamigo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application name** and **Application key**. Then turn on **Tamigo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tamigo https://tamigo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tamigo/#connect).

### How do I connect Tamigo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tamigo by UsefulAPI** and the URL `https://tamigo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application name** and **Application key**. Then install **Tamigo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tamigo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application name** and **Application key**. See [Before you connect](https://usefulapi.io/tamigo/#setup) for where to find them.

### Do I put my Tamigo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application name** and **Application key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tamigo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tamigo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tamigo.

### Can the AI change my Tamigo data?

Yes, if you approve it. 2 of the 8 Tamigo tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tamigo_usage_status` is free). They do not change the limits of the Tamigo API, which still apply. Each subscription covers this Tamigo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tamigo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tamigo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tamigo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tamigo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tamigo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tamigo MCP server page](https://usefulapi.io/tamigo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
