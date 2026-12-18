# Paydirt MCP server

> Read, create and update clients, projects and jobs, and log time in Paydirt. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Paydirt).

- Server URL: https://paydirt.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/paydirt/

## Connect Paydirt to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Paydirt by UsefulAPI, URL https://paydirt.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Paydirt%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpaydirt.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http paydirt https://paydirt.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install paydirt@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Paydirt by UsefulAPI' https://paydirt.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add paydirt --url https://paydirt.usefulapi.io/mcp`, then `codex mcp login paydirt`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Paydirt by UsefulAPI, URL https://paydirt.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Paydirt by UsefulAPI, URL https://paydirt.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://paydirt.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paydirt API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Paydirt → **Password Settings**. Your Paydirt user needs full permissions (Team Settings). The key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- List my clients and their hourly rates.
- Log 90 minutes on the Website Build job for today.
- Show all unbilled time logs from last week.
- Create a new client called Bluth Company.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Paydirt server only.

## Tools (20)

### Read only (9)

- `paydirt_list_clients`: List clients. List all clients of the account, with billing details and hourly rates.
- `paydirt_get_client`: Get a client. Get one client by id.
- `paydirt_list_projects`: List projects. List all projects of the account, with their client and completion status.
- `paydirt_get_project`: Get a project. Get one project by id.
- `paydirt_list_jobs`: List jobs. List all jobs of the account, with price, price type, estimate and completion.
- `paydirt_get_job`: Get a job. Get one job by id.
- `paydirt_list_time_logs`: List time logs. List time logs, optionally filtered by date range, user, client, project, job, billable or billed status.
- `paydirt_get_time_log`: Get a time log. Get one time log by id.
- `paydirt_list_users`: List users. List the users of the account (ids, names and emails). Use the ids for user\_id filters.

### Changes data (7)

- `paydirt_create_client`: Create a client. Create a client with a business name.
- `paydirt_update_client`: Update a client. Change the business name of an existing client.
- `paydirt_create_project`: Create a project. Create a project under a client.
- `paydirt_update_project`: Update a project. Rename a project or mark it completed or open.
- `paydirt_create_job`: Create a job. Create a job in a project. price\_type 0 = per hour at the job price, 1 = fixed price, 2 = per hour at each user's rate.
- `paydirt_update_job`: Update a job. Rename a job, move it to another project, or mark it completed or open.
- `paydirt_create_time_log`: Log time. Log time against a job. Give started\_at and ended\_at, or set duration\_only true and give duration (seconds) and date. Defaults to the calling user. Creates a billable record.

### Your UsefulAPI plan (4)

- `paydirt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `paydirt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Paydirt tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `paydirt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Paydirt (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `paydirt_cancel_subscription`: Cancel the paid plan. Cancel every paid Paydirt subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run paydirt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Paydirt in Claude or ChatGPT?

Review clients and their hourly rates. Review unbilled time for a period. Log time against a job. Set up a new client with a project and job. Mark a project or job complete. See [what you can do](https://usefulapi.io/paydirt/#uses) for the details.

### Is this an official Paydirt product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Paydirt. The server calls the Paydirt API with your own Paydirt access, so it sees only the data that your account can see.

### How do I connect Paydirt to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Paydirt by UsefulAPI** and the URL `https://paydirt.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Paydirt API key**. Then turn on **Paydirt by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http paydirt https://paydirt.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/paydirt/#connect).

### How do I connect Paydirt to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Paydirt by UsefulAPI** and the URL `https://paydirt.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Paydirt API key**. Then install **Paydirt by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Paydirt MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Paydirt API key**. See [Before you connect](https://usefulapi.io/paydirt/#setup) for where to find it.

### Do I put my Paydirt key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Paydirt API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Paydirt credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Paydirt API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Paydirt.

### Can the AI change my Paydirt data?

Yes, if you approve it. 7 of the 16 Paydirt tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`paydirt_usage_status` is free). They do not change the limits of the Paydirt API, which still apply. Each subscription covers this Paydirt server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `paydirt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `paydirt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `paydirt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Paydirt tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `paydirt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Paydirt MCP server page](https://usefulapi.io/paydirt/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
