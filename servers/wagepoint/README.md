# Wagepoint MCP server

> Read people, time entries and time off; create, approve or reject time entries in Wagepoint. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wagepoint).

- Server URL: https://wagepoint.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wagepoint/

## Connect Wagepoint to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wagepoint by UsefulAPI, URL https://wagepoint.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wagepoint%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwagepoint.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wagepoint https://wagepoint.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wagepoint@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wagepoint by UsefulAPI' https://wagepoint.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wagepoint --url https://wagepoint.usefulapi.io/mcp`, then `codex mcp login wagepoint`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wagepoint by UsefulAPI, URL https://wagepoint.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wagepoint by UsefulAPI, URL https://wagepoint.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wagepoint.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wagepoint API bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your token is used only to call the Wagepoint API on your behalf and to derive a private account id; it is never shown to anyone. Read-only tools need no approval; the time-entry tools change payroll data.

## Example requests

- Which employees have time entries waiting for approval this week?
- Show the time-off balances for everyone in our main company.
- List the pending time-off requests for next month.
- Approve these two time entries from yesterday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wagepoint server only.

## Tools (15)

### Read only (9)

- `wagepoint_list_companies`: List companies. List the Wagepoint companies this token can access, with id, name, company\_code and status. Call this first to get a company\_id.
- `wagepoint_get_company`: Get a company. Get one company by id: name, DBA, company\_code, status, phone number, primary address, locations and created\_at.
- `wagepoint_list_persons`: List people. List the people (employees and contractors) of a company: name, email, person\_type, status, hire\_date and address. Returns page\_info; pass page\_info.after to get the next page while has\_more is true.
- `wagepoint_list_pay_groups`: List pay groups. List the pay groups of a company with id, name and is\_auto\_run.
- `wagepoint_list_time_entries`: List time entries. List time entries for a company in a date window (from\_date to to\_date, both inclusive), optionally for some people or statuses. Each entry has id, person\_id, work\_date, duration, hours, notes and status (pending, edited, approved, paid, rejected).
- `wagepoint_list_time_off_requests`: List time-off requests. List time-off requests for a company in a date window (from\_date to to\_date, both inclusive). Filter by status (pending, approved, rejected, cancelled, modified) or requester.
- `wagepoint_get_time_off_request`: Get a time-off request. Get one time-off request by id, with its policy, status and lines.
- `wagepoint_list_company_time_off_balances`: List company time-off balances. List the time-off balances of every person in a company: policy name, policy type, unlimited flag and current balance (total\_balance\_duration, ISO-8601).
- `wagepoint_list_person_time_off_balances`: List a person's time-off balances. List the time-off balances of one person: policy name, policy type, unlimited flag and current balance (total\_balance\_duration, ISO-8601).

### Changes data (2)

- `wagepoint_create_time_entries`: Create time entries. WRITE: create time entries for people in a company. Each entry needs person\_id and work\_date (yyyy-mm-dd) and a duration (ISO-8601, e.g. PT8H) or hours (decimal, legacy). Affects payroll data. Pass idempotencyKey to make a retry safe.
- `wagepoint_update_time_entry_status`: Approve or reject time entries. WRITE: change the status of time entries: approve, unapprove or reject, for the given time\_entry\_ids. Affects payroll approval. Pass idempotencyKey to make a retry safe.

### Your UsefulAPI plan (4)

- `wagepoint_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wagepoint_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wagepoint tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wagepoint_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wagepoint (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wagepoint_cancel_subscription`: Cancel the paid plan. Cancel every paid Wagepoint subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wagepoint\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wagepoint in Claude or ChatGPT?

Find the company and its people. Review time entries waiting for approval. Check time-off balances. Review pending time-off requests. Approve or reject time entries. Add time entries for one employee. See [what you can do](https://usefulapi.io/wagepoint/#uses) for the details.

### Is this an official Wagepoint product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wagepoint. The server calls the Wagepoint API with your own Wagepoint access, so it sees only the data that your account can see.

### How do I connect Wagepoint to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wagepoint by UsefulAPI** and the URL `https://wagepoint.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wagepoint API bearer token**. Then turn on **Wagepoint by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wagepoint https://wagepoint.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wagepoint/#connect).

### How do I connect Wagepoint to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wagepoint by UsefulAPI** and the URL `https://wagepoint.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wagepoint API bearer token**. Then install **Wagepoint by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wagepoint MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wagepoint API bearer token**. See [Before you connect](https://usefulapi.io/wagepoint/#setup) for where to find it.

### Do I put my Wagepoint key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wagepoint API bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wagepoint credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wagepoint API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wagepoint.

### Can the AI change my Wagepoint data?

Yes, if you approve it. 2 of the 11 Wagepoint tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wagepoint_usage_status` is free). They do not change the limits of the Wagepoint API, which still apply. Each subscription covers this Wagepoint server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wagepoint_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wagepoint_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wagepoint_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wagepoint tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wagepoint_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wagepoint MCP server page](https://usefulapi.io/wagepoint/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
