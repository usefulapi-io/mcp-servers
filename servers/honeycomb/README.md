# Honeycomb MCP server

> Run queries, read datasets, SLOs, triggers and boards, and create markers in Honeycomb. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Honeycomb).

- Server URL: https://honeycomb.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/honeycomb/

## Connect Honeycomb to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Honeycomb by UsefulAPI, URL https://honeycomb.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Honeycomb%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhoneycomb.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http honeycomb https://honeycomb.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install honeycomb@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Honeycomb by UsefulAPI' https://honeycomb.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add honeycomb --url https://honeycomb.usefulapi.io/mcp`, then `codex mcp login honeycomb`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Honeycomb by UsefulAPI, URL https://honeycomb.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Honeycomb by UsefulAPI, URL https://honeycomb.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://honeycomb.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Honeycomb data region** and **Configuration Key Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Open your Environment in Honeycomb, open its **API Keys** settings and create a **Configuration Key**. Give it only the permissions you want this server to use. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which datasets in our Honeycomb environment received data in the last day?
- Run a query that counts errors by service over the last hour.
- What are the p99 latency and error rate of checkout-api this week?
- Add a deploy marker for checkout-api v2.4.1 to the production dataset.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Honeycomb server only.

## Tools (20)

### Read only (15)

- `honeycomb_get_auth`: Show the connected key. Show which Configuration Key is connected: its Environment, its Team, and the permissions it holds. Call this first to see what the other tools can do. Honeycomb API: GET /1/auth. Needs no extra permission.
- `honeycomb_list_datasets`: List datasets. List the datasets in the connected Environment with slug, description, last write time and column count. Use a slug in the other tools. Honeycomb API: GET /1/datasets. Needs the Create Datasets permission.
- `honeycomb_get_dataset`: Get a dataset. Get one dataset by slug: name, description, created time, last write time and column count. Honeycomb API: GET /1/datasets/{datasetSlug}. Needs the Create Datasets permission.
- `honeycomb_list_columns`: List columns. List the columns (fields) of a dataset with their type and description. Column names are the values for breakdowns, filters and calculations. Honeycomb API: GET /1/columns/{datasetSlug}. Needs the Manage Queries and Columns permission.
- `honeycomb_get_query`: Get a saved query. Get a saved query spec by id: its time range, calculations, breakdowns, filters and order. Honeycomb API: GET /1/queries/{datasetSlug}/{queryId}. Needs the Manage Queries and Columns permission.
- `honeycomb_run_query`: Run a query. Run a query on one dataset and return its summary rows (add include\_series for the time series). It saves the query, then creates and reads its result, and it stores those query records in the Environment. Limits: 10 runs per minute, and 1 per minute for columns with relational prefixes (root., parent., child., any.). Needs the Manage Queries and Columns and Run Queries permissions. If complete is false, call honeycomb\_get\_query\_result later.
- `honeycomb_get_query_result`: Get a query result. Read a query result by id (from honeycomb\_run\_query). Returns complete false while the query still runs. Honeycomb API: GET /1/query\_results/{datasetSlug}/{queryResultId}. Needs the Manage Queries and Columns and Run Queries permissions.
- `honeycomb_list_triggers`: List triggers. List the alert triggers of a dataset with their names and alert settings. Honeycomb API: GET /1/triggers/{datasetSlug}. Needs the Manage Triggers permission.
- `honeycomb_get_trigger`: Get a trigger. Get one alert trigger by id with its full alert settings. Honeycomb API: GET /1/triggers/{datasetSlug}/{triggerId}. Needs the Manage Triggers permission.
- `honeycomb_list_slos`: List SLOs. List the service level objectives (SLOs) of a dataset with their names and settings. Honeycomb API: GET /1/slos/{datasetSlug}. Needs the Manage SLOs permission.
- `honeycomb_get_slo`: Get an SLO. Get one SLO by id with its settings. Set detailed to add the budget and status figures. Honeycomb API: GET /1/slos/{datasetSlug}/{sloId}. Needs the Manage SLOs permission.
- `honeycomb_list_boards`: List boards. List the boards (saved dashboards) in the connected Environment. Honeycomb API: GET /1/boards. Needs the Manage Public Boards permission.
- `honeycomb_get_board`: Get a board. Get one board by id with its settings and contents. Honeycomb API: GET /1/boards/{boardId}. Needs the Manage Public Boards permission.
- `honeycomb_list_markers`: List markers. List the markers (event annotations such as deploys) of a dataset. Honeycomb API: GET /1/markers/{datasetSlug}. Needs the Manage Markers permission.
- `honeycomb_list_recipients`: List notification recipients. List the notification recipients of the Team. Recipients are team-wide, so this lists them for all Environments. Honeycomb API: GET /1/recipients. Needs the Manage Recipients permission.

### Changes data (1)

- `honeycomb_create_marker`: Create a marker. Create a marker on a dataset graph, for example to show a deploy. Give a message, a type (such as deploy) and an optional time or time range; the default time is now. Honeycomb API: POST /1/markers/{datasetSlug}. Needs the Manage Markers permission.

### Your UsefulAPI plan (4)

- `honeycomb_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `honeycomb_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Honeycomb tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `honeycomb_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Honeycomb (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `honeycomb_cancel_subscription`: Cancel the paid plan. Cancel every paid Honeycomb subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run honeycomb\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Honeycomb in Claude or ChatGPT?

Run a query on a dataset. Check columns before a query. Review triggers and SLOs. Read boards for a service. Mark a deploy on a dataset graph. See [what you can do](https://usefulapi.io/honeycomb/#uses) for the details.

### Is this an official Honeycomb product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Honeycomb. The server calls the Honeycomb API with your own Honeycomb access, so it sees only the data that your account can see.

### How do I connect Honeycomb to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Honeycomb by UsefulAPI** and the URL `https://honeycomb.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Honeycomb data region** and **Configuration Key Token**. Then turn on **Honeycomb by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http honeycomb https://honeycomb.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/honeycomb/#connect).

### How do I connect Honeycomb to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Honeycomb by UsefulAPI** and the URL `https://honeycomb.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Honeycomb data region** and **Configuration Key Token**. Then install **Honeycomb by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Honeycomb MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Honeycomb data region** and **Configuration Key Token**. See [Before you connect](https://usefulapi.io/honeycomb/#setup) for where to find them.

### Do I put my Honeycomb key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Honeycomb data region** and **Configuration Key Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Honeycomb credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Honeycomb API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Honeycomb.

### Can the AI change my Honeycomb data?

Yes, if you approve it. 1 of the 16 Honeycomb tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`honeycomb_usage_status` is free). They do not change the limits of the Honeycomb API, which still apply. Each subscription covers this Honeycomb server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `honeycomb_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `honeycomb_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `honeycomb_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Honeycomb tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `honeycomb_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Honeycomb MCP server page](https://usefulapi.io/honeycomb/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
