# Oyster MCP server

> Read team, time off, expenses and invoices; approve or decline time off and expenses in Oyster. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Oyster).

- Server URL: https://oyster.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/oyster/

## Connect Oyster to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Oyster by UsefulAPI, URL https://oyster.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Oyster%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foyster.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http oyster https://oyster.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install oyster@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Oyster by UsefulAPI' https://oyster.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add oyster --url https://oyster.usefulapi.io/mcp`, then `codex mcp login oyster`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Oyster by UsefulAPI, URL https://oyster.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Oyster by UsefulAPI, URL https://oyster.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://oyster.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Oyster account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A **Company Admin** must approve the access. The server reads your data when you ask, and approves or rejects time off and expenses, drafts employments and changes payroll only when you ask it to. You can remove the access any time in Oyster.

## Example requests

- Who is on the team, by country and department?
- Which time off requests are waiting, and how many days does each person have left?
- Show unreviewed expenses from this month and their totals.
- Which Oyster invoices are overdue or waiting for a wire transfer?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Oyster server only.

## Tools (27)

### Read only (16)

- `oyster_get_company`: Get company. The connected Oyster company: id, name, registration number and corporate/billing addresses.
- `oyster_list_team_members`: List team members. List the company's team members (Oyster engagements: EOR employees, contractors, payroll team members) with name, role, type, state, country, start date, department and work email. Private details (date of birth, addresses, phones, salary, tax id) are left out; use oyster\_get\_team\_member for one person.
- `oyster_get_team_member`: Get team member. One team member (engagement) with employment or contract details, department, benefits and terminations. Salary only with include\_compensation; date of birth, addresses, phone numbers and citizenships only with include\_personal\_details. A contractor's tax id is never returned.
- `oyster_list_departments`: List departments. List the company's departments with their description and number of team members.
- `oyster_list_time_off_requests`: List time off requests. List time off requests with person, dates, type, state, reason and comments, optionally for some team members only.
- `oyster_get_time_off_request`: Get time off request. One time off request with dates, day durations, hours, state, type, reason, comments and attachment.
- `oyster_list_time_off_balances`: List time off balances. Time off entitlements per team member, in days: annual entitlement, accrued, carried over, adjusted, taken, available, upcoming and projected balance.
- `oyster_list_public_holidays`: List public holidays. Public holidays between two dates (up to two years ahead) for a country (ISO code, optional subdivision) or for a team member's location.
- `oyster_list_expenses`: List expenses. List team members' expenses with amount, category, dates, review state (UNREVIEWED, APPROVED, DECLINED) and receipt link. Search by name and filter by review state.
- `oyster_get_expense`: Get expense. One expense with amount, receipt amount, category, dates, review state, receipt link and team member.
- `oyster_list_contract_changes`: List contract changes. List contract change requests for all team members (position, compensation, bonus, allowance changes) with state, effective date, requester and the changes.
- `oyster_get_contract_change`: Get contract change. One contract change with the requested changes, state, dates, team member and amendment documents.
- `oyster_list_invoices`: List invoices. List the company's Oyster invoices with type, status, payroll month, issue and due dates, amount, charge (payment) status and payout status. Filter by payroll period, issue date, type, status, charge status or team member.
- `oyster_get_invoice`: Get invoice. One invoice by ID or reference code, with line items, tax, applied credit, charge, payout and document links.
- `oyster_list_time_sheets`: List time sheets. List time sheets with team member, period, cadence, status (PENDING\_SUBMISSION, SUBMITTED, PENDING\_APPROVAL, APPROVED) and worked/time-off totals.
- `oyster_get_time_sheet`: Get time sheet. One time sheet with totals, work summary, time off days and the daily entries.

### Changes data (7)

- `oyster_approve_time_off_request`: Approve time off request. WRITE: approve a pending time off request. Only on the user's explicit request; check the request with oyster\_get\_time\_off\_request first. Needs the manage scope.
- `oyster_reject_time_off_request`: Reject time off request. WRITE: reject a pending time off request with a reason the team member sees. Only on the user's explicit request. Needs the manage scope.
- `oyster_approve_expense`: Approve expense. WRITE: approve an unreviewed expense for reimbursement. Only on the user's explicit request; check it with oyster\_get\_expense first. Needs the manage scope.
- `oyster_decline_expense`: Decline expense. WRITE: decline an unreviewed expense, optionally with a reason the team member sees. Only on the user's explicit request. Needs the manage scope.
- `oyster_draft_employment`: Draft employment. WRITE: create a draft employment for a new team member (legal name, email, nationality, country; optional role, start date and salary). It creates a draft, not a submitted employment. Oyster runs it as an operation and returns an operationKey. Only on the user's explicit request. Needs the manage scope.
- `oyster_create_payroll_change`: Create payroll change. WRITE: add a payroll change (for example a one-time BONUS) for one team member and payroll month. It changes pay. Without confirm true it returns a preview and sends nothing. Oyster rejects an exact repeat within 30 seconds. Only on the user's explicit request. Needs the manage scope.
- `oyster_update_payroll_change`: Update payroll change. WRITE: change the amount of a payroll change. It changes pay. Without confirm true it returns a preview and sends nothing. Only on the user's explicit request. Needs the manage scope.

### Your UsefulAPI plan (4)

- `oyster_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `oyster_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Oyster tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `oyster_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Oyster (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `oyster_cancel_subscription`: Cancel the paid plan. Cancel every paid Oyster subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run oyster\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Oyster in Claude or ChatGPT?

Look up the team and its departments. Review the time off requests and balances. Approve or reject a time off request. Review and decide on expenses. Check the company's Oyster invoices. Find time sheets that wait for approval. See [what you can do](https://usefulapi.io/oyster/#uses) for the details.

### Is this an official Oyster product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Oyster. The server calls the Oyster API with your own Oyster access, so it sees only the data that your account can see.

### How do I connect Oyster to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Oyster by UsefulAPI** and the URL `https://oyster.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Oyster** login page: sign in and approve the access. Then turn on **Oyster by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http oyster https://oyster.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/oyster/#connect).

### How do I connect Oyster to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Oyster by UsefulAPI** and the URL `https://oyster.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Oyster** login page: sign in and approve the access. Then install **Oyster by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Oyster MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An Oyster account. You sign in to Oyster and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Oyster account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Oyster credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Oyster API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Oyster at any time.

### Can the AI change my Oyster data?

Yes, if you approve it. 7 of the 23 Oyster tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`oyster_usage_status` is free). They do not change the limits of the Oyster API, which still apply. Each subscription covers this Oyster server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `oyster_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `oyster_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `oyster_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Oyster tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `oyster_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Oyster MCP server page](https://usefulapi.io/oyster/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
