# PlanetScale MCP server

> Read databases, branches and schemas; create branches and deploy requests in PlanetScale. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PlanetScale).

- Server URL: https://planetscale.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/planetscale/

## Connect PlanetScale to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PlanetScale by UsefulAPI, URL https://planetscale.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PlanetScale%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplanetscale.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http planetscale https://planetscale.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install planetscale@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PlanetScale by UsefulAPI' https://planetscale.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add planetscale --url https://planetscale.usefulapi.io/mcp`, then `codex mcp login planetscale`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PlanetScale by UsefulAPI, URL https://planetscale.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PlanetScale by UsefulAPI, URL https://planetscale.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://planetscale.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PlanetScale service token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in PlanetScale → **Settings → Service tokens**. Grant only the organization and database permissions you want the tools to have. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the databases in our organization and show which branches are production.
- Show the open deploy requests for the orders database and what they change.
- Create a branch called add-invoice-index from main and open a deploy request for it.
- Which regions are our databases in, and when was the last backup of the main branch?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PlanetScale server only.

## Tools (17)

### Read only (11)

- `planetscale_list_organizations`: List organizations. List the organizations the service token can see. Start here to find the organization name.
- `planetscale_get_organization`: Get an organization. Get one organization: name, plan and settings.
- `planetscale_list_public_regions`: List public regions. List the PlanetScale regions and their cloud providers.
- `planetscale_list_databases`: List databases. List the databases in an organization, with their state and kind (Postgres or MySQL).
- `planetscale_get_database`: Get a database. Get one database: state, default branch, regions and settings.
- `planetscale_list_branches`: List branches. List the branches of a database, with ready state and whether each is a production branch. GET .../databases/{database}/branches.
- `planetscale_get_branch`: Get a branch. Get one branch: ready state, parent branch, region and access host. GET .../branches/{branch}.
- `planetscale_get_branch_schema`: Get a branch schema. Get the CREATE statements (schema only, no table data) of a branch. GET .../branches/{branch}/schema.
- `planetscale_list_branch_backups`: List branch backups. List the backups of a branch, with state and time. GET .../branches/{branch}/backups.
- `planetscale_list_deploy_requests`: List deploy requests. List schema change deploy requests of a database, with state and branches. GET .../deploy-requests.
- `planetscale_get_deploy_request`: Get a deploy request. Get one deploy request by its number: state, diff summary and deployment status. GET .../deploy-requests/{number}.

### Changes data (2)

- `planetscale_create_branch`: Create a branch. Create a development branch from a parent branch (default main). Creates billable resources; it does not change production. POST .../branches.
- `planetscale_create_deploy_request`: Create a deploy request. Open a deploy request that merges schema changes from a branch into another branch. Opening it does not deploy; a person must review and deploy it. POST .../deploy-requests.

### Your UsefulAPI plan (4)

- `planetscale_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `planetscale_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PlanetScale tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `planetscale_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PlanetScale (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `planetscale_cancel_subscription`: Cancel the paid plan. Cancel every paid PlanetScale subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run planetscale\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PlanetScale in Claude or ChatGPT?

See databases and their branches. Read a branch schema and its backups. Review open deploy requests. Create a development branch. Open a deploy request for review. List regions and branch details. See [what you can do](https://usefulapi.io/planetscale/#uses) for the details.

### Is this an official PlanetScale product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PlanetScale. The server calls the PlanetScale API with your own PlanetScale access, so it sees only the data that your account can see.

### How do I connect PlanetScale to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PlanetScale by UsefulAPI** and the URL `https://planetscale.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PlanetScale service token**. Then turn on **PlanetScale by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http planetscale https://planetscale.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/planetscale/#connect).

### How do I connect PlanetScale to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PlanetScale by UsefulAPI** and the URL `https://planetscale.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PlanetScale service token**. Then install **PlanetScale by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PlanetScale MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PlanetScale service token**. See [Before you connect](https://usefulapi.io/planetscale/#setup) for where to find it.

### Do I put my PlanetScale key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PlanetScale service token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PlanetScale credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PlanetScale API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PlanetScale.

### Can the AI change my PlanetScale data?

Yes, if you approve it. 2 of the 13 PlanetScale tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`planetscale_usage_status` is free). They do not change the limits of the PlanetScale API, which still apply. Each subscription covers this PlanetScale server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `planetscale_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `planetscale_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `planetscale_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PlanetScale tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `planetscale_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PlanetScale MCP server page](https://usefulapi.io/planetscale/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
