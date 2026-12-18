# Turso MCP server

> Read databases and usage, run read-only SQL, and create databases and tokens in Turso. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Turso).

- Server URL: https://turso.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/turso/

## Connect Turso to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Turso by UsefulAPI, URL https://turso.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Turso%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fturso.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http turso https://turso.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install turso@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Turso by UsefulAPI' https://turso.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add turso --url https://turso.usefulapi.io/mcp`, then `codex mcp login turso`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Turso by UsefulAPI, URL https://turso.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Turso by UsefulAPI, URL https://turso.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://turso.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization slug** and **Turso API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Mint the token with **turso auth api-tokens mint \<name\> --org \<org\>**, or in the Turso dashboard. Turso treats the token like a password: it is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our databases use the most rows read this month?
- List the databases in the default group and their hostnames.
- Run SELECT count(\*) FROM orders WHERE status = 'open' on the shop database.
- Create a read-only token for the reporting database that expires in 30 minutes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Turso server only.

## Tools (20)

### Read only (14)

- `turso_get_current_user`: Get the current user. Show the user who owns the API token.
- `turso_get_organization`: Get the organization. Show the details of the organization.
- `turso_get_organization_subscription`: Get the subscription. Show the organization's current subscription plan and its details.
- `turso_get_organization_usage`: Get organization usage. Show the organization's billing-cycle usage: rows read and written, and total storage.
- `turso_list_organization_members`: List organization members. List the members of the organization and their roles.
- `turso_list_locations`: List locations. List the regions where a Turso group can run databases.
- `turso_list_groups`: List groups. List the groups in the organization. A group holds databases in one or more regions.
- `turso_get_group`: Get a group. Show one group.
- `turso_list_databases`: List databases. List the databases in the organization with their names, hostnames and groups. Optionally filter by group.
- `turso_get_database`: Get a database. Show one database: its name, database id, hostname and block flags.
- `turso_get_database_configuration`: Get database configuration. Show a database's settings: size limit, blocked reads and writes, delete protection and allowed IPs. Turso API: GET .../databases/{databaseName}/configuration.
- `turso_list_database_instances`: List database instances. List the instances of one database: the primary and the replicas in each region of its group. Turso API: GET .../databases/{databaseName}/instances.
- `turso_get_database_usage`: Get database usage. Show rows read and written and storage size for one database, per instance and in total. Dates default to the current calendar month. Turso API: GET .../databases/{databaseName}/usage.
- `turso_query_database`: Run a read-only SQL query. Run one SQL statement against a database and return the columns and rows. Turso enforces read-only: writes are rejected. Each call mints a read-only database token that expires after 30 minutes. Uses the libSQL HTTP API (POST https://\<hostname\>/v2/pipeline).

### Changes data (2)

- `turso_create_database`: Create a database. Create an empty database in an existing group. The name is lowercase letters, digits and dashes. Creating a database can start billing.
- `turso_create_database_token`: Create a database token. Mint a token for one database. Read-only is the default. The returned JWT is a secret: treat it like a password. Turso API: POST .../databases/{databaseName}/auth/tokens.

### Your UsefulAPI plan (4)

- `turso_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `turso_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Turso tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `turso_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Turso (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `turso_cancel_subscription`: Cancel the paid plan. Cancel every paid Turso subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run turso\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Turso in Claude or ChatGPT?

Check which databases use the most rows. List databases and their hostnames. Run a read-only SQL query. Review groups, locations and database instances. Create a database in an existing group. Mint a read-only database token. See [what you can do](https://usefulapi.io/turso/#uses) for the details.

### Is this an official Turso product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Turso. The server calls the Turso API with your own Turso access, so it sees only the data that your account can see.

### How do I connect Turso to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Turso by UsefulAPI** and the URL `https://turso.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Organization slug** and **Turso API token**. Then turn on **Turso by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http turso https://turso.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/turso/#connect).

### How do I connect Turso to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Turso by UsefulAPI** and the URL `https://turso.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Organization slug** and **Turso API token**. Then install **Turso by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Turso MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Organization slug** and **Turso API token**. See [Before you connect](https://usefulapi.io/turso/#setup) for where to find them.

### Do I put my Turso key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization slug** and **Turso API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Turso credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Turso API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Turso.

### Can the AI change my Turso data?

Yes, if you approve it. 2 of the 16 Turso tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`turso_usage_status` is free). They do not change the limits of the Turso API, which still apply. Each subscription covers this Turso server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `turso_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `turso_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `turso_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Turso tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `turso_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Turso MCP server page](https://usefulapi.io/turso/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
