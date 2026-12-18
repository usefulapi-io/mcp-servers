# Avanti MCP server

> Read employee records, pay statements, pay codes and reports in Avanti. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Avanti).

- Server URL: https://avanti.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/avanti/

## Connect Avanti to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Avanti by UsefulAPI, URL https://avanti.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Avanti%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Favanti.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http avanti https://avanti.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install avanti@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Avanti by UsefulAPI' https://avanti.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add avanti --url https://avanti.usefulapi.io/mcp`, then `codex mcp login avanti`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Avanti by UsefulAPI, URL https://avanti.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Avanti by UsefulAPI, URL https://avanti.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://avanti.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Avanti Self-Service Portal address**, **API client ID**, **API client secret**, **Avanti company database name**, **Avanti API user name** and **Avanti API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your administrator creates the client in Avanti under System Configuration → API Settings → Generate Client, and gives you its **Client ID** and **Client Secret** with the **company database name**. The API user needs Employee Access and view access to each endpoint you use. This server reads data only and never writes.

## Example requests

- Show the last five pay statements for employee 1042.
- What location, position and job status does employee 1042 have?
- Which pay codes does our time and attendance use?
- Run the WageSample report for employees 1000 to 1100 for January 2026.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Avanti server only.

## Tools (14)

### Read only (10)

- `avanti_get_employee_info`: Get employee info. Get the main employee record for one employee number. Read only.
- `avanti_get_personal_info`: Get personal info. Get the personal information of one employee. Read only.
- `avanti_get_job_info`: Get job info. Get the job information of one employee: location, position, employment and job status. Read only.
- `avanti_list_employee_positions`: List employee positions. List the primary and secondary positions of one employee. Only positions active on the employee profile are returned. Read only.
- `avanti_list_pay_statements`: List pay statements. List pay statements with pay totals. Filter by employee number and pay run. Pages are 1 to 100 items. Read only.
- `avanti_get_pay_statement`: Get pay statement. Get the details of one pay statement for one employee and pay run. Read only.
- `avanti_list_pay_codes`: List pay codes. List the pay codes this company uses in time and attendance. Read only.
- `avanti_list_locations`: List locations. List location codes. Location codes also identify departments, zones and units. Read only.
- `avanti_list_job_statuses`: List job statuses. List job statuses, for example casual or contract workers. Read only.
- `avanti_get_report`: Get Reporter report. Get the rows of a web-enabled Report Designer report. Filter by employee range and date range. Read only.

### Your UsefulAPI plan (4)

- `avanti_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `avanti_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Avanti tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `avanti_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Avanti (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `avanti_cancel_subscription`: Cancel the paid plan. Cancel every paid Avanti subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run avanti\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Avanti in Claude or ChatGPT?

Review one employee's record. Review pay statements and their totals. Look up the pay codes, locations and job statuses. Run a Reporter report for a range of employees. See [what you can do](https://usefulapi.io/avanti/#uses) for the details.

### Is this an official Avanti product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Avanti. The server calls the Avanti API with your own Avanti access, so it sees only the data that your account can see.

### How do I connect Avanti to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Avanti by UsefulAPI** and the URL `https://avanti.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Avanti Self-Service Portal address**, **API client ID**, **API client secret**, **Avanti company database name**, **Avanti API user name** and **Avanti API user password**. Then turn on **Avanti by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http avanti https://avanti.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/avanti/#connect).

### How do I connect Avanti to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Avanti by UsefulAPI** and the URL `https://avanti.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Avanti Self-Service Portal address**, **API client ID**, **API client secret**, **Avanti company database name**, **Avanti API user name** and **Avanti API user password**. Then install **Avanti by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Avanti MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Avanti Self-Service Portal address**, **API client ID**, **API client secret**, **Avanti company database name**, **Avanti API user name** and **Avanti API user password**. See [Before you connect](https://usefulapi.io/avanti/#setup) for where to find them.

### Do I put my Avanti key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Avanti Self-Service Portal address**, **API client ID**, **API client secret**, **Avanti company database name**, **Avanti API user name** and **Avanti API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Avanti credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Avanti API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Avanti.

### Can the AI change my Avanti data?

All 10 Avanti tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`avanti_usage_status` is free). They do not change the limits of the Avanti API, which still apply. Each subscription covers this Avanti server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `avanti_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `avanti_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `avanti_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Avanti tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `avanti_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Avanti MCP server page](https://usefulapi.io/avanti/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
