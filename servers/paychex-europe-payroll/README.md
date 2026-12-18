# Paychex Europe Payroll MCP server

> Read companies, employees, contracts, salaries and absences in Paychex Europe Payroll. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paychex Europe Payroll).

- Server URL: https://paychex-europe-payroll.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paychex-europe-payroll/

## Connect Paychex Europe Payroll to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paychex Europe Payroll by UsefulAPI, URL https://paychex-europe-payroll.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paychex%20Europe%20Payroll%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaychex-europe-payroll.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paychex-europe-payroll https://paychex-europe-payroll.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paychex-europe-payroll@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paychex Europe Payroll by UsefulAPI' https://paychex-europe-payroll.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paychex-europe-payroll --url https://paychex-europe-payroll.usefulapi.io/mcp`, then `codex mcp login paychex-europe-payroll`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paychex Europe Payroll by UsefulAPI, URL https://paychex-europe-payroll.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paychex Europe Payroll by UsefulAPI, URL https://paychex-europe-payroll.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paychex-europe-payroll.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paychex API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Paychex support must first enable the API for your account. Then create the key in the Paychex Payroll app under **Unternehmen → Einstellungen → Integration → API-Zugangsdaten**. Keys last up to one year. Your key is used only to call your own Paychex account and is never shown to anyone.

## Example requests

- List the employees of our German company whose names start with Schmidt.
- What was the gross salary of employee 4711 in June 2026?
- Which absences are recorded for this employee this year?
- Show the contract dates and occupation of this employee for 2026-06.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paychex Europe Payroll server only.

## Tools (12)

### Read only (8)

- `paychex_list_companies`: List companies. List the companies this API key may read, one page at a time. Read only.
- `paychex_get_company`: Get company. Get one company with its legal and address data. Read only.
- `paychex_list_employees`: List employees. List the employees of a company, one page at a time, with an optional name search. Returns personal data. Read only.
- `paychex_get_employee`: Get employee. Get one employee: name, birth data, contact and social insurance data. Returns personal data. Read only.
- `paychex_get_employee_contract`: Get employee contract. Get the contract of an employee for one month: start and end dates, employment type, occupation. Read only.
- `paychex_get_employee_salary`: Get employee salary. Get the salary of an employee for one month: salary type, gross salary, hourly rate. Returns pay data. Read only.
- `paychex_list_employee_salary_components`: List employee salary components. List the salary components (pay items) of an employee. Returns pay data. Read only.
- `paychex_list_employee_absences`: List employee absences. List the absences of an employee (leave, sickness, maternity), one page at a time. Read only.

### Your UsefulAPI plan (4)

- `paychex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paychex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paychex Europe Payroll tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paychex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paychex Europe Payroll (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paychex_cancel_subscription`: Cancel the paid plan. Cancel every paid Paychex Europe Payroll subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paychex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paychex Europe Payroll in Claude or ChatGPT?

Find an employee and read the personal record. Check the contract of an employee for one month. Review the salary of an employee for one month. List the absences of an employee. Read the company data before a payroll check. See [what you can do](https://usefulapi.io/paychex-europe-payroll/#uses) for the details.

### Is this an official Paychex Europe Payroll product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paychex Europe Payroll. The server calls the Paychex Europe Payroll API with your own Paychex Europe Payroll access, so it sees only the data that your account can see.

### How do I connect Paychex Europe Payroll to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paychex Europe Payroll by UsefulAPI** and the URL `https://paychex-europe-payroll.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paychex API key**. Then turn on **Paychex Europe Payroll by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paychex-europe-payroll https://paychex-europe-payroll.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paychex-europe-payroll/#connect).

### How do I connect Paychex Europe Payroll to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paychex Europe Payroll by UsefulAPI** and the URL `https://paychex-europe-payroll.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paychex API key**. Then install **Paychex Europe Payroll by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paychex Europe Payroll MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paychex API key**. See [Before you connect](https://usefulapi.io/paychex-europe-payroll/#setup) for where to find it.

### Do I put my Paychex Europe Payroll key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paychex API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paychex Europe Payroll credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paychex Europe Payroll API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paychex Europe Payroll.

### Can the AI change my Paychex Europe Payroll data?

All 8 Paychex Europe Payroll tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paychex_usage_status` is free). They do not change the limits of the Paychex Europe Payroll API, which still apply. Each subscription covers this Paychex Europe Payroll server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paychex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paychex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paychex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paychex Europe Payroll tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paychex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paychex Europe Payroll MCP server page](https://usefulapi.io/paychex-europe-payroll/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
