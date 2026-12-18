# Rydoo MCP server

> Read expenses, users, branches, groups, projects and trips in Rydoo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rydoo).

- Server URL: https://rydoo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rydoo/

## Connect Rydoo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rydoo by UsefulAPI, URL https://rydoo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rydoo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frydoo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rydoo https://rydoo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rydoo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rydoo by UsefulAPI' https://rydoo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rydoo --url https://rydoo.usefulapi.io/mcp`, then `codex mcp login rydoo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rydoo by UsefulAPI, URL https://rydoo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rydoo by UsefulAPI, URL https://rydoo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rydoo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An API manager creates the client in Rydoo under **Admin → API credentials**. Rydoo must enable API access for your account first. The client secret is shown once: save it when you create the client. Delete the client in Rydoo to end access.

## Example requests

- Which expenses were exported this month, and for which branch?
- Show the expenses of one user that were exported this quarter.
- List the groups and projects we can book expenses against.
- Find the user with this email address and show their profile.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rydoo server only.

## Tools (14)

### Read only (10)

- `rydoo_list_exported_expenses`: List exported expenses. List expenses exported from Rydoo, with optional filters by export date, branch, trip, user or group. Cursor paging: for the next page, repeat the same filters and set startingAfter to the id of the last expense on this page. Rydoo API: GET /v3/expenses/exported. Scope: expenses:read.
- `rydoo_get_expense`: Get an expense. Get one expense by its id, with its amounts, status and parties. Rydoo API: GET /v3/expenses/{id}. Scope: expenses:read.
- `rydoo_search_users`: Search users. Search the users of the company by text, email or name. Rydoo API: GET /v2/users. Scope: users:read.
- `rydoo_get_user`: Get a user. Get one user profile by id. Rydoo API: GET /v2/users/{id}. Scope: users:read.
- `rydoo_list_branches`: List branches. List the legal-entity branches of the company. Rydoo API: GET /v2/branches. Scope: structure:read.
- `rydoo_list_groups`: List groups. List the departments (groups) of the company, optionally for one branch. Rydoo API: GET /v2/groups. Scope: structure:read.
- `rydoo_list_projects`: List projects. List the projects of the company. Rydoo API: GET /v2/projects. Scope: fields:read.
- `rydoo_list_categories`: List expense categories. List the expense categories of the company, optionally for one branch or parent category. Rydoo API: GET /v2/categories. Scope: fields:read.
- `rydoo_list_custom_fields`: List custom fields. List the custom fields used in the company. Rydoo API: GET /v2/customfields. Scope: fields:read.
- `rydoo_list_trips`: List trips. List the trips (travel) of the company, optionally filtered by status. Rydoo API: GET /v2/trips. Not in the scope table: a 403 means the client lacks the scope.

### Your UsefulAPI plan (4)

- `rydoo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rydoo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rydoo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rydoo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rydoo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rydoo_cancel_subscription`: Cancel the paid plan. Cancel every paid Rydoo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rydoo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rydoo in Claude or ChatGPT?

Review expenses exported in a period. Find a user and read their profile. Check groups, projects and categories. Review branches, custom fields and trips. See [what you can do](https://usefulapi.io/rydoo/#uses) for the details.

### Is this an official Rydoo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rydoo. The server calls the Rydoo API with your own Rydoo access, so it sees only the data that your account can see.

### How do I connect Rydoo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rydoo by UsefulAPI** and the URL `https://rydoo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API client ID** and **API client secret**. Then turn on **Rydoo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rydoo https://rydoo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rydoo/#connect).

### How do I connect Rydoo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rydoo by UsefulAPI** and the URL `https://rydoo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API client ID** and **API client secret**. Then install **Rydoo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rydoo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API client ID** and **API client secret**. See [Before you connect](https://usefulapi.io/rydoo/#setup) for where to find them.

### Do I put my Rydoo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API client ID** and **API client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rydoo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rydoo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rydoo.

### Can the AI change my Rydoo data?

All 10 Rydoo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rydoo_usage_status` is free). They do not change the limits of the Rydoo API, which still apply. Each subscription covers this Rydoo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rydoo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rydoo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rydoo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rydoo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rydoo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rydoo MCP server page](https://usefulapi.io/rydoo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
