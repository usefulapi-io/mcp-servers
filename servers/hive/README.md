# Hive MCP server

> Read projects, tables and actions; search actions; create, update and comment on actions in Hive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hive).

- Server URL: https://hive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hive/

## Connect Hive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hive by UsefulAPI, URL https://hive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hive https://hive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hive by UsefulAPI' https://hive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hive --url https://hive.usefulapi.io/mcp`, then `codex mcp login hive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hive by UsefulAPI, URL https://hive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hive by UsefulAPI, URL https://hive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Hive → **My profile → API info**: generate a key, then paste it here. Your key is used only to call the Hive API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which actions in our Launch project are overdue?
- Search Hive for actions that mention the Q1 budget and list their assignees.
- Create an action 'Send renewal quote' in the Sales project, due next Friday.
- Show the comments on action 4821 and add a reply that the quote is sent.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hive server only.

## Tools (21)

### Read only (14)

- `hive_list_workspaces`: List workspaces. List the Hive workspaces the API key can access. Call this first to get a workspace id.
- `hive_list_projects`: List projects. List the projects in a workspace. Set archived to true to list archived projects.
- `hive_get_project`: Get a project. Get one project by id, including its dates, color, sharing and budget fields.
- `hive_list_workspace_users`: List workspace members. List the members of a workspace (cursor paginated). Use the user ids in action assignees.
- `hive_list_teams`: List teams. List the teams in a workspace (cursor paginated).
- `hive_list_labels`: List labels. List the labels in a workspace (cursor paginated). Labels tag actions.
- `hive_list_agile_sprints`: List agile sprints. List the agile sprints in a workspace (cursor paginated).
- `hive_list_actions`: List actions. List actions (Hive's tasks) in a workspace, optionally for one project or a deadline range (yyyy-mm-dd). Cursor paginated.
- `hive_search_actions`: Search actions. Search actions by title text in a workspace. Returns an array (not cursor pagination); use limit and skip.
- `hive_get_action`: Get an action. Get one action (task) by id, with its title, status, deadline, assignees and custom fields.
- `hive_list_subactions`: List subactions. List the subactions (child tasks) of one action (cursor paginated).
- `hive_list_action_comments`: List action comments. List the comments on one action (cursor paginated).
- `hive_list_tables`: List tables. List the tables (Hive data tables) in a workspace that the API key can read.
- `hive_list_table_records`: List table records. List the records of one table as flat rows (for reporting). Use offset or the after cursor to page.

### Changes data (3)

- `hive_create_action`: Create an action. Create a new action (task) in a workspace. Give a title; the project, description and assignees are optional.
- `hive_update_action`: Update an action. Change fields of one action. Pass only the fields to change, named as Hive names them (for example title, description, deadline).
- `hive_create_action_comment`: Comment on an action. Add a comment to one action.

### Your UsefulAPI plan (4)

- `hive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hive_cancel_subscription`: Cancel the paid plan. Cancel every paid Hive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hive in Claude or ChatGPT?

List the actions of a project by deadline. Search actions by title. Review the subactions and comments of an action. Find the members and teams of a workspace. Create an action in a project. Comment on an action. See [what you can do](https://usefulapi.io/hive/#uses) for the details.

### Is this an official Hive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hive. The server calls the Hive API with your own Hive access, so it sees only the data that your account can see.

### How do I connect Hive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hive by UsefulAPI** and the URL `https://hive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hive API key**. Then turn on **Hive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hive https://hive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hive/#connect).

### How do I connect Hive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hive by UsefulAPI** and the URL `https://hive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hive API key**. Then install **Hive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hive API key**. See [Before you connect](https://usefulapi.io/hive/#setup) for where to find it.

### Do I put my Hive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hive.

### Can the AI change my Hive data?

Yes, if you approve it. 3 of the 17 Hive tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hive_usage_status` is free). They do not change the limits of the Hive API, which still apply. Each subscription covers this Hive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hive MCP server page](https://usefulapi.io/hive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
