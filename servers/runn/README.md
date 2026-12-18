# Runn MCP server

> Read people, projects and logged time, and create assignments or log time in Runn. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Runn).

- Server URL: https://runn.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/runn/

## Connect Runn to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Runn by UsefulAPI, URL https://runn.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Runn%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frunn.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http runn https://runn.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install runn@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Runn by UsefulAPI' https://runn.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add runn --url https://runn.usefulapi.io/mcp`, then `codex mcp login runn`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Runn by UsefulAPI, URL https://runn.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Runn by UsefulAPI, URL https://runn.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://runn.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Runn API token** and **Runn region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Runn → **Settings → API**. Only account administrators can create tokens. Use a token with **write** scope only if you want the assignment and time-logging tools. Your token is used only to call the Runn API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is over-allocated next week, and on which projects?
- How many billable hours did each person log on the Acme project last month?
- Show every project with a budget that ends this quarter.
- Plan Priya on the Website redesign at 4 hours a day from 1 to 15 December.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Runn server only.

## Tools (17)

### Read only (11)

- `runn_get_me`: Get the Runn account. Return the Runn account that the API token belongs to. Use it first to check the connection.
- `runn_list_people`: List people. List the people (resources) in the Runn account, with team, tags and skills. Filter by email, name or external id.
- `runn_get_person`: Get a person. Return one person by id: name, email, team, tags, skills and custom fields.
- `runn_list_person_leave`: List a person's leave. List the leave (time off) records of one person.
- `runn_list_projects`: List projects. List projects with pricing model, budget, client and manager ids. Archived projects are left out unless include\_archived is true.
- `runn_get_project`: Get a project. Return one project by id: name, status flags, budget, client and manager ids, and tags.
- `runn_list_clients`: List clients. List the clients of the account.
- `runn_list_phases`: List project phases. List project phases (sub-periods of a project) with dates and budgets.
- `runn_list_placeholders`: List placeholders. List placeholders (open roles that are not yet a named person).
- `runn_list_assignments`: List assignments. List planned assignments (who works on which project, in which role, how many minutes per day, between two dates).
- `runn_list_actuals`: List logged time. List actuals: the hours people logged (timesheets), split into billable and nonbillable minutes, per person, project, role and day.

### Changes data (2)

- `runn_create_assignment`: Create an assignment. Plan work: assign one person to one project in one role, for a date range, with minutes per day (max 1440). Creates a new assignment each call; it does not check for overlaps first.
- `runn_log_time`: Log time. Log hours that one person worked on one project, in one role, on one day. Runn adds the minutes to the matching actual or creates one; each call adds more time.

### Your UsefulAPI plan (4)

- `runn_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `runn_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Runn tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `runn_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Runn (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `runn_cancel_subscription`: Cancel the paid plan. Cancel every paid Runn subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run runn\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Runn in Claude or ChatGPT?

Review planned assignments for a date range. Compare planned and logged time. Review projects, budgets and clients. Check a person's profile and leave. Plan an assignment for a person. Log hours worked on a project. See [what you can do](https://usefulapi.io/runn/#uses) for the details.

### Is this an official Runn product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Runn. The server calls the Runn API with your own Runn access, so it sees only the data that your account can see.

### How do I connect Runn to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Runn by UsefulAPI** and the URL `https://runn.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Runn API token** and **Runn region**. Then turn on **Runn by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http runn https://runn.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/runn/#connect).

### How do I connect Runn to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Runn by UsefulAPI** and the URL `https://runn.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Runn API token** and **Runn region**. Then install **Runn by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Runn MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Runn API token** and **Runn region**. See [Before you connect](https://usefulapi.io/runn/#setup) for where to find them.

### Do I put my Runn key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Runn API token** and **Runn region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Runn credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Runn API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Runn.

### Can the AI change my Runn data?

Yes, if you approve it. 2 of the 13 Runn tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`runn_usage_status` is free). They do not change the limits of the Runn API, which still apply. Each subscription covers this Runn server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `runn_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `runn_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `runn_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Runn tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `runn_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Runn MCP server page](https://usefulapi.io/runn/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
