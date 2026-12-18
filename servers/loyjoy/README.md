# LoyJoy MCP server

> Read agents and knowledge, search it, create articles, and ask agents in LoyJoy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by LoyJoy).

- Server URL: https://loyjoy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/loyjoy/

## Connect LoyJoy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name LoyJoy by UsefulAPI, URL https://loyjoy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LoyJoy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Floyjoy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http loyjoy https://loyjoy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install loyjoy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'LoyJoy by UsefulAPI' https://loyjoy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add loyjoy --url https://loyjoy.usefulapi.io/mcp`, then `codex mcp login loyjoy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name LoyJoy by UsefulAPI, URL https://loyjoy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name LoyJoy by UsefulAPI, URL https://loyjoy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://loyjoy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LoyJoy API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in cloud.loyjoy.com, tenant settings, tab API. It is tied to your LoyJoy user and tenant: removing your user from the tenant invalidates it. Each tool names the roles it needs. Your token is used only to call the LoyJoy API on your behalf.

## Example requests

- Which agents are in my LoyJoy tenant, and which of them are published?
- Search my LoyJoy knowledge for the opening hours and tell me what it says.
- Create a knowledge article in the 'FAQ' catalog about our returns policy.
- Ask the live 'Live Chat' agent how to reset a password, and show me its answer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this LoyJoy server only.

## Tools (18)

### Read only (10)

- `loyjoy_list_agents`: List agents. List all agents (LoyJoy processes) of the tenant with id, name, folder and state. Roles: owner, editor, processes\_editor or processes\_viewer.
- `loyjoy_get_agent`: Get agent. Get one agent (process) by id: its id and name, read from the latest saved (staging) version. Roles: owner, editor, processes\_editor or processes\_viewer.
- `loyjoy_list_home_views`: List home views. List all home views of the tenant with id and name. Roles: owner, editor, processes\_editor or processes\_viewer.
- `loyjoy_get_home_view`: Get home view. Get one home view by id, with its id and name. Roles: owner, editor, processes\_editor or processes\_viewer.
- `loyjoy_list_catalogs`: List knowledge catalogs. List all knowledge catalogs of the tenant with id, name and updated\_at. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.
- `loyjoy_get_catalog`: Get knowledge catalog. Get one knowledge catalog by id: its metadata only. Its articles come from loyjoy\_list\_articles. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.
- `loyjoy_list_articles`: List articles. List all articles of one knowledge catalog. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.
- `loyjoy_get_article`: Get article. Get one article of a knowledge catalog by id. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.
- `loyjoy_list_knowledge_sources`: List knowledge sources. List all knowledge sources of the tenant, URL and upload kinds, with their folder, type and last indexing time. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.
- `loyjoy_search_knowledge`: Search knowledge. Search the knowledge chunks of the tenant for a query. Returns up to max\_chunks chunks (1 to 100, default 100). The root folder is always searched; subfolders only when listed in folders. Roles: owner, editor, knowledge\_editor, knowledge\_exporter or knowledge\_viewer.

### Changes data (4)

- `loyjoy_start_agent`: Start agent. Start the published version of an agent with optional variables, and return the resulting variables. The agent halts when it expects user input, for example at a Proceed module. Roles: owner or editor.
- `loyjoy_ask_agent`: Ask agent. Send one user message to the published (production) agent in a new single-use conversation, and return its answer. Roles: owner or editor.
- `loyjoy_create_catalog`: Create knowledge catalog. Create a new, empty knowledge catalog with the given name. Each call creates another catalog. Roles: owner, editor or knowledge\_editor.
- `loyjoy_create_article`: Create article. Create an article in a knowledge catalog, in one locale. Writes are limited to one per second per catalog: a faster write returns HTTP 500, so wait about one second between writes to the same catalog. Roles: owner, editor or knowledge\_editor.

### Your UsefulAPI plan (4)

- `loyjoy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `loyjoy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the LoyJoy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `loyjoy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for LoyJoy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `loyjoy_cancel_subscription`: Cancel the paid plan. Cancel every paid LoyJoy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run loyjoy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with LoyJoy in Claude or ChatGPT?

Review agents and home views. Search the knowledge base. Read catalogs and articles. Create a catalog or an article. Ask a published agent a question. See [what you can do](https://usefulapi.io/loyjoy/#uses) for the details.

### Is this an official LoyJoy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by LoyJoy. The server calls the LoyJoy API with your own LoyJoy access, so it sees only the data that your account can see.

### How do I connect LoyJoy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **LoyJoy by UsefulAPI** and the URL `https://loyjoy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **LoyJoy API token**. Then turn on **LoyJoy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http loyjoy https://loyjoy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/loyjoy/#connect).

### How do I connect LoyJoy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **LoyJoy by UsefulAPI** and the URL `https://loyjoy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **LoyJoy API token**. Then install **LoyJoy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted LoyJoy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **LoyJoy API token**. See [Before you connect](https://usefulapi.io/loyjoy/#setup) for where to find it.

### Do I put my LoyJoy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **LoyJoy API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my LoyJoy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the LoyJoy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in LoyJoy.

### Can the AI change my LoyJoy data?

Yes, if you approve it. 4 of the 14 LoyJoy tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`loyjoy_usage_status` is free). They do not change the limits of the LoyJoy API, which still apply. Each subscription covers this LoyJoy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `loyjoy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `loyjoy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `loyjoy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a LoyJoy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `loyjoy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [LoyJoy MCP server page](https://usefulapi.io/loyjoy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
