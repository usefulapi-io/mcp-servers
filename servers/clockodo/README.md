# Clockodo MCP server

> Read time entries, customers and projects; book and change time entries in Clockodo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clockodo).

- Server URL: https://clockodo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clockodo/

## Connect Clockodo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clockodo by UsefulAPI, URL https://clockodo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clockodo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclockodo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clockodo https://clockodo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clockodo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clockodo by UsefulAPI' https://clockodo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clockodo --url https://clockodo.usefulapi.io/mcp`, then `codex mcp login clockodo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clockodo by UsefulAPI, URL https://clockodo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clockodo by UsefulAPI, URL https://clockodo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clockodo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clockodo login email** and **Clockodo personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key in Clockodo under **Personal data** (your own account). The key is used only to call the Clockodo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many hours did each co-worker book to the Acme project this month?
- Which time entries are missing a customer or a service?
- Book 1.5 hours of development for Acme on yesterday's date.
- Who has a timer running right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clockodo server only.

## Tools (15)

### Read only (9)

- `clockodo_get_me`: Get the current user. Get the Clockodo co-worker that the API key belongs to: name, email, role and time zone. Good first call to check the login.
- `clockodo_list_users`: List co-workers. List the co-workers (users) that the login can see, with their active state and whether each uses company defaults (for example for target hours).
- `clockodo_list_customers`: List customers. List customers the login can access, with their id, name and billing data. Use the ids in time entries and projects.
- `clockodo_list_projects`: List projects. List projects the login can access, with customer, budget and billing settings.
- `clockodo_list_services`: List services. List the services (activities such as consulting or development) that time can be booked to.
- `clockodo_list_rates`: List hourly rates. List the hourly rates that the account uses to price time.
- `clockodo_list_time_entries`: List time entries. List time entries in a period (UTC). Optional filters: co-worker, customer, project. Page-by-page output: use page to read more.
- `clockodo_get_time_entry`: Get a time entry. Get one time entry by id: period, duration, customer, project, service and text.
- `clockodo_get_running_clock`: Get the running clock. Get the timer that is running now for the login's co-worker, or for another co-worker id.

### Changes data (2)

- `clockodo_create_time_entry`: Create a time entry. Book a time entry for a customer and a service, from time\_since to time\_until (UTC). Not idempotent: a second call books again. A running timer can be stopped by this entry; the reply then has a stopped field.
- `clockodo_update_time_entry`: Update a time entry. Change the period, customer, project, subproject, service, billability or text of an existing time entry. Changing the customer, project or subproject sets billability to the default of the new assignment unless the entry is billed; pass billable to keep or set it.

### Your UsefulAPI plan (4)

- `clockodo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clockodo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clockodo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clockodo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clockodo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clockodo_cancel_subscription`: Cancel the paid plan. Cancel every paid Clockodo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clockodo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clockodo in Claude or ChatGPT?

Total hours per co-worker for a project. Check the customer and service of an entry. See who has a timer running now. Book time for a customer and service. Correct a booked time entry. See [what you can do](https://usefulapi.io/clockodo/#uses) for the details.

### Is this an official Clockodo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clockodo. The server calls the Clockodo API with your own Clockodo access, so it sees only the data that your account can see.

### How do I connect Clockodo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clockodo by UsefulAPI** and the URL `https://clockodo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clockodo login email** and **Clockodo personal API key**. Then turn on **Clockodo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clockodo https://clockodo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clockodo/#connect).

### How do I connect Clockodo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clockodo by UsefulAPI** and the URL `https://clockodo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clockodo login email** and **Clockodo personal API key**. Then install **Clockodo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clockodo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clockodo login email** and **Clockodo personal API key**. See [Before you connect](https://usefulapi.io/clockodo/#setup) for where to find them.

### Do I put my Clockodo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clockodo login email** and **Clockodo personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clockodo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clockodo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clockodo.

### Can the AI change my Clockodo data?

Yes, if you approve it. 2 of the 11 Clockodo tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clockodo_usage_status` is free). They do not change the limits of the Clockodo API, which still apply. Each subscription covers this Clockodo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clockodo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clockodo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clockodo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clockodo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clockodo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clockodo MCP server page](https://usefulapi.io/clockodo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
