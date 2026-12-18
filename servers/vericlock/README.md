# VeriClock MCP server

> Read timesheets, employees and payroll; create clock events and payroll items in VeriClock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by VeriClock).

- Server URL: https://vericlock.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vericlock/

## Connect VeriClock to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name VeriClock by UsefulAPI, URL https://vericlock.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=VeriClock%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvericlock.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vericlock https://vericlock.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vericlock@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'VeriClock by UsefulAPI' https://vericlock.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vericlock --url https://vericlock.usefulapi.io/mcp`, then `codex mcp login vericlock`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name VeriClock by UsefulAPI, URL https://vericlock.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name VeriClock by UsefulAPI, URL https://vericlock.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vericlock.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **VeriClock domain**, **API public key**, **API private key**, **Employee email** and **Employee password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the public and private keys under VeriClock → **Settings → API** (an administrator creates them). The domain is the part before `.vericlock.com` in your address. The employee must have the permissions for the actions you need: a clock-in-only employee cannot create jobs or employees. Your keys and password are stored encrypted, used only to call the VeriClock API on your behalf, and never shown to anyone.

## Example requests

- Who clocked in today, and who is still clocked in?
- Show me the timesheet entries for the Sales Team group this week.
- Create a 7.5-hour manual clock event for an employee on Monday.
- List our payroll items and which ones are inactive.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this VeriClock server only.

## Tools (18)

### Read only (10)

- `vericlock_get_employee`: Get an employee. Get one employee by GUID: name, email, status and the group and job links.
- `vericlock_get_group`: Get a group. Get one group (a team of employees) by GUID, with its employee list.
- `vericlock_query_payroll_items`: List payroll items. List payroll items (pay types such as hourly, overtime or salary), by GUID or status.
- `vericlock_query_payroll_rules`: List payroll item rules. List the rules that map a pay type, job, service item, employee or group to a payroll item.
- `vericlock_get_caller_id_access`: Get caller ID access rules. List the caller ID access rules that let a phone number clock employees in and out.
- `vericlock_get_ip_access_rules`: Get IP access rules. List the IP address access rules that limit where clock-ins are allowed.
- `vericlock_query_timesheet`: Search clock events. Search clock events (time sheet entries) in a period, filtered by employee, group or job, with optional approval filter.
- `vericlock_query_timesheet_entries`: List timesheet entries. List timesheet entry objects for a period, optionally for some employees.
- `vericlock_get_timesheet_entry`: Get a clock event. Get one clock event by its instance GUID (not the root GUID).
- `vericlock_get_timesheet_entry_by_root`: Get the active clock event by root GUID. Get the active revision of a clock event from its root GUID.

### Changes data (4)

- `vericlock_create_timesheet_entry`: Create a clock event. Create a clock event for an employee: a start and end (or a duration), with optional job, service item and report. Writes time data.
- `vericlock_create_payroll_item`: Create a payroll item. Create a payroll item (name, pay type and rate multiplier).
- `vericlock_update_payroll_item`: Update a payroll item. Change the set fields of one payroll item. Fields left out are kept. Status can only be active or inactive.
- `vericlock_create_payroll_rule`: Create a payroll item rule. Map a pay type, job, service item, employee and group to a payroll item. Every field is required.

### Your UsefulAPI plan (4)

- `vericlock_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vericlock_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the VeriClock tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vericlock_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for VeriClock (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vericlock_cancel_subscription`: Cancel the paid plan. Cancel every paid VeriClock subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vericlock\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with VeriClock in Claude or ChatGPT?

Search clock events for a period. Review a group's timesheet for a week. Look up one clock event. Add a manual clock event for an employee. Set up payroll items and their rules. Check the clock-in access rules. See [what you can do](https://usefulapi.io/vericlock/#uses) for the details.

### Is this an official VeriClock product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by VeriClock. The server calls the VeriClock API with your own VeriClock access, so it sees only the data that your account can see.

### How do I connect VeriClock to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **VeriClock by UsefulAPI** and the URL `https://vericlock.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **VeriClock domain**, **API public key**, **API private key**, **Employee email** and **Employee password**. Then turn on **VeriClock by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vericlock https://vericlock.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vericlock/#connect).

### How do I connect VeriClock to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **VeriClock by UsefulAPI** and the URL `https://vericlock.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **VeriClock domain**, **API public key**, **API private key**, **Employee email** and **Employee password**. Then install **VeriClock by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted VeriClock MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **VeriClock domain**, **API public key**, **API private key**, **Employee email** and **Employee password**. See [Before you connect](https://usefulapi.io/vericlock/#setup) for where to find them.

### Do I put my VeriClock key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **VeriClock domain**, **API public key**, **API private key**, **Employee email** and **Employee password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my VeriClock credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the VeriClock API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in VeriClock.

### Can the AI change my VeriClock data?

Yes, if you approve it. 4 of the 14 VeriClock tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vericlock_usage_status` is free). They do not change the limits of the VeriClock API, which still apply. Each subscription covers this VeriClock server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vericlock_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vericlock_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vericlock_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a VeriClock tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vericlock_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [VeriClock MCP server page](https://usefulapi.io/vericlock/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
