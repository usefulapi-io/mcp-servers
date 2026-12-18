# CoachAccountable MCP server

> Read clients, actions and invoices; add clients and actions, send messages in CoachAccountable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CoachAccountable).

- Server URL: https://coachaccountable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/coachaccountable/

## Connect CoachAccountable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CoachAccountable by UsefulAPI, URL https://coachaccountable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CoachAccountable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcoachaccountable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http coachaccountable https://coachaccountable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install coachaccountable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CoachAccountable by UsefulAPI' https://coachaccountable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add coachaccountable --url https://coachaccountable.usefulapi.io/mcp`, then `codex mcp login coachaccountable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CoachAccountable by UsefulAPI, URL https://coachaccountable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CoachAccountable by UsefulAPI, URL https://coachaccountable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://coachaccountable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CoachAccountable API ID** and **CoachAccountable API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the API ID and API key created for your CoachAccountable account for integrations, not your login password. They are sent to the CoachAccountable API on your behalf and are never shown to anyone.

## Example requests

- Which of my clients have an action that is overdue?
- List the metrics and latest data points for one client
- Add a new client under my coach account
- Mark the action 'send the workbook' as done

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CoachAccountable server only.

## Tools (18)

### Read only (10)

- `coachaccountable_account_me`: Get my account. Show the CoachAccountable account that this API key belongs to: name, email and username. Good first call to check the connection. API: Account.me.
- `coachaccountable_list_clients`: List clients. List clients on the account, with name, email, active flag and company. Filter by coach or company. API: Client.getAll.
- `coachaccountable_get_client`: Get a client. Get one client by id: name, email, phone, address, company and login status. API: Client.get.
- `coachaccountable_list_coaches`: List coaches. List the coaches on the account: name, email and active flag. API: Coach.getAll.
- `coachaccountable_list_actions`: List actions. List open actions (to-do items) for a client, or for all clients. Completed, canceled and coach-own actions are left out unless the include flags are true. API: Action.getAll.
- `coachaccountable_list_sessions`: List sessions. List coaching session notes for a client, by date. Session notes can be sensitive. API: Session.getAll.
- `coachaccountable_list_messages`: List messages. List messages between a coach and a client. Returns at most the 500 most recent. API: Message.getAll.
- `coachaccountable_list_appointments`: List appointments. List appointments by coach, client, company or date range. Pending and canceled ones are left out by default. API: Appointment.getAll.
- `coachaccountable_list_invoices`: List invoices. List invoices for a client, a company, or all invoicees. Read-only. API: Invoice.getAll.
- `coachaccountable_list_metrics`: List client metrics. List the metrics (tracked numbers with targets) of one client, with their data points. API: Metric.getAll.

### Changes data (4)

- `coachaccountable_add_client`: Add a client. Add one client to the account under a coach. If a client with this email already exists, the call returns that client's id and adds nothing. No invite email is sent. API: Client.add.
- `coachaccountable_add_action`: Add an action. Add one action (a to-do with a due date and time) for one client. No email is sent unless send\_notification is true. API: Action.add.
- `coachaccountable_mark_action_done`: Mark an action done. Mark one action as complete. Marking an action that is already done changes nothing. API: Action.markDone.
- `coachaccountable_send_message`: Send a message to a client. Save one message to one client and email it to them at once. The email cannot be recalled. API: Message.add.

### Your UsefulAPI plan (4)

- `coachaccountable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `coachaccountable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CoachAccountable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `coachaccountable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CoachAccountable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `coachaccountable_cancel_subscription`: Cancel the paid plan. Cancel every paid CoachAccountable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run coachaccountable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CoachAccountable in Claude or ChatGPT?

Review open actions across clients. Check a client's metrics and invoices. Add a new client under a coach. Add an action or mark one done. Send a message to one client. See [what you can do](https://usefulapi.io/coachaccountable/#uses) for the details.

### Is this an official CoachAccountable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CoachAccountable. The server calls the CoachAccountable API with your own CoachAccountable access, so it sees only the data that your account can see.

### How do I connect CoachAccountable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CoachAccountable by UsefulAPI** and the URL `https://coachaccountable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CoachAccountable API ID** and **CoachAccountable API key**. Then turn on **CoachAccountable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http coachaccountable https://coachaccountable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/coachaccountable/#connect).

### How do I connect CoachAccountable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CoachAccountable by UsefulAPI** and the URL `https://coachaccountable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CoachAccountable API ID** and **CoachAccountable API key**. Then install **CoachAccountable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CoachAccountable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CoachAccountable API ID** and **CoachAccountable API key**. See [Before you connect](https://usefulapi.io/coachaccountable/#setup) for where to find them.

### Do I put my CoachAccountable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CoachAccountable API ID** and **CoachAccountable API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CoachAccountable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CoachAccountable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CoachAccountable.

### Can the AI change my CoachAccountable data?

Yes, if you approve it. 4 of the 14 CoachAccountable tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`coachaccountable_usage_status` is free). They do not change the limits of the CoachAccountable API, which still apply. Each subscription covers this CoachAccountable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `coachaccountable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `coachaccountable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `coachaccountable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CoachAccountable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `coachaccountable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CoachAccountable MCP server page](https://usefulapi.io/coachaccountable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
