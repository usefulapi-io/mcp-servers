# Loket.nl MCP server

> Read employers, employees, absences, payroll administrations and workflows in Loket.nl. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Loket.nl).

- Server URL: https://loket-nl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loket-nl/

## Connect Loket.nl to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Loket.nl by UsefulAPI, URL https://loket-nl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Loket.nl%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floket-nl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loket-nl https://loket-nl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loket-nl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Loket.nl by UsefulAPI' https://loket-nl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loket-nl --url https://loket-nl.usefulapi.io/mcp`, then `codex mcp login loket-nl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Loket.nl by UsefulAPI, URL https://loket-nl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Loket.nl by UsefulAPI, URL https://loket-nl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loket-nl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Loket.nl app's client ID and secret, then sign in with your Loket.nl account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your employer needs its own Loket API client. Loket sets it up for a one-time fee of **EUR 950**, paid by your employer to Loket. Ask Loket for a production API client that uses the redirect URL **https://loket-nl.usefulapi.io/callback**, then enter its client ID and secret on this page. The secret is stored encrypted and is used only to sign you in and refresh your Loket access.

This server reads employers, employees, payroll administrations, absences, workflows and departments. It does not change any data. It can see only what your Loket user can see. You can revoke access any time in Loket.

## Example requests

- Which employees of our company are currently on sick leave?
- List the payroll administrations of my employer and their periods.
- Show the open workflows for leave requests this month.
- Which departments do we have, and what are their codes?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Loket.nl server only.

## Tools (17)

### Read only (13)

- `loket_get_user`: Get current user. Return the Loket user behind the access token: personal details, contact information and role.
- `loket_list_employers`: List employers. List the employers this user can access (companies, with their ids). Start here to get an employer\_id.
- `loket_get_employer`: Get employer. Return one employer: company name, address, chamber of commerce number, legal form and settings.
- `loket_list_payroll_administrations`: List payroll administrations. List the payroll administrations of an employer (their name, period type and start and end date).
- `loket_get_payroll_administration`: Get payroll administration. Return one payroll administration with its address, client number and payroll period type.
- `loket_list_departments`: List departments. List the departments of an employer, with their codes and descriptions.
- `loket_list_national_holidays`: List national holidays. List the national holidays that apply to an employer.
- `loket_list_employees`: List employees. List the employees of an employer: names, employee number and status. Contains personal data.
- `loket_get_employee`: Get employee. Return one employee: personal details, address and contact information. Contains personal data.
- `loket_list_absences`: List absences. List the absences (sick leave, leave and similar) of one employee. Contains health-related data.
- `loket_get_absence`: Get absence. Return one absence with its cause, expected duration and progress. Contains health-related data.
- `loket_list_workflows`: List workflows. List the workflows of an employer (leave requests, contract changes and similar), with status, initiator and dates.
- `loket_get_workflow`: Get workflow. Return one workflow with its status, current task and comments.

### Your UsefulAPI plan (4)

- `loket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Loket.nl tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Loket.nl (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loket_cancel_subscription`: Cancel the paid plan. Cancel every paid Loket.nl subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Loket.nl in Claude or ChatGPT?

Check who is on leave today. Review payroll administrations and their periods. Find an employee and read their contact details. Follow open leave requests and other workflows. Map departments and national holidays for planning. See [what you can do](https://usefulapi.io/loket-nl/#uses) for the details.

### Is this an official Loket.nl product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Loket.nl. The server calls the Loket.nl API with your own Loket.nl access, so it sees only the data that your account can see.

### How do I connect Loket.nl to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Loket.nl by UsefulAPI** and the URL `https://loket-nl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Loket.nl** app's client ID and secret, then sign in and approve the access. Then turn on **Loket.nl by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loket-nl https://loket-nl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loket-nl/#connect).

### How do I connect Loket.nl to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Loket.nl by UsefulAPI** and the URL `https://loket-nl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Loket.nl** app's client ID and secret, then sign in and approve the access. Then install **Loket.nl by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Loket.nl MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Loket.nl API app (see [Before you connect](https://usefulapi.io/loket-nl/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Loket.nl account with API access and your own Loket.nl API app (its client ID and secret). See [Before you connect](https://usefulapi.io/loket-nl/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Loket.nl app's client ID and secret, then sign in with your Loket.nl account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Loket.nl credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Loket.nl API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Loket.nl at any time.

### Can the AI change my Loket.nl data?

All 13 Loket.nl tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loket_usage_status` is free). They do not change the limits of the Loket.nl API, which still apply. Each subscription covers this Loket.nl server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Loket.nl tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Loket.nl MCP server page](https://usefulapi.io/loket-nl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
