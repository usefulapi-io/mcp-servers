# Rollbar MCP server

> Read error items, occurrences and deploys; update item status and assignee in Rollbar. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rollbar).

- Server URL: https://rollbar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rollbar/

## Connect Rollbar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rollbar by UsefulAPI, URL https://rollbar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rollbar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frollbar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rollbar https://rollbar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rollbar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rollbar by UsefulAPI' https://rollbar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rollbar --url https://rollbar.usefulapi.io/mcp`, then `codex mcp login rollbar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rollbar by UsefulAPI, URL https://rollbar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rollbar by UsefulAPI, URL https://rollbar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rollbar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rollbar access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Rollbar → **Project Settings → Project Access Tokens** (read scope; add write only if you want status changes). An account access token also works: then fill in the project ID. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which errors are most active in production in the last 24 hours?
- Show me the stack trace of the newest occurrence of item 275123456.
- Mark the checkout error as resolved in version 2.14.3.
- Which deploy came right before this error started?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rollbar server only.

## Tools (19)

### Read only (14)

- `rollbar_list_projects`: List projects. List the projects in the account. Needs an account access token.
- `rollbar_get_project`: Get a project. Get one project: name, status and settings. Uses the configured project ID unless project\_id is given.
- `rollbar_list_environments`: List environments. List the environments of the project (for example production or staging), 20 per page.
- `rollbar_list_items`: List items. List error items (grouped occurrences) with their status, level, environment and counts. 100 per page. Use it to find what is failing.
- `rollbar_get_item`: Get an item. Get one item by its ID: title, status, level, counts and assignee. The ID is the id field of list results, not the project counter in the URL.
- `rollbar_find_item`: Find an item by counter or UUID. Find one item from the project counter (the number in a Rollbar item URL) or an occurrence UUID. Give one of them. Rollbar API: GET /api/1/item/?counter= or ?uuid=.
- `rollbar_list_item_occurrences`: List occurrences of an item. List the occurrences (single error events) of one item, newest first, 20 per page. Use them to read stack traces and request data.
- `rollbar_list_item_events`: List history of an item. List the history of one item: comments, status, level and assignee changes. Pass type to filter, for example item\_status\_history.
- `rollbar_list_deploys`: List deploys. List deploys reported to the project, most recent first, 20 per page. Use it to link errors to releases.
- `rollbar_get_deploy`: Get a deploy. Get one deploy: environment, revision, user and time.
- `rollbar_top_active_items`: Top active items. List the most active items over the last hours, with their occurrence counts. A good first call to find the biggest problems.
- `rollbar_occurrence_counts`: Occurrence counts over time. Count occurrences per time bucket (minute, hour or day, GMT), filtered by level, environment or item.
- `rollbar_list_teams`: List teams. List the teams of the account. Needs an account access token.
- `rollbar_list_users`: List users. List the users of the account with their usernames and emails. Needs an account access token. Give email to look one user up.

### Changes data (1)

- `rollbar_update_item`: Update an item. Change an item: status (active, resolved or muted), level, title, resolved\_in\_version (when resolving) or assignee. Changes what the team sees, so confirm first. Needs a token with the write scope.

### Your UsefulAPI plan (4)

- `rollbar_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rollbar_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rollbar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rollbar_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rollbar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rollbar_cancel_subscription`: Cancel the paid plan. Cancel every paid Rollbar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rollbar\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rollbar in Claude or ChatGPT?

Find the most active errors. Read the stack traces of an error. Link an error to a recent deploy. Mark an error resolved in a version. Review the history of an item. See [what you can do](https://usefulapi.io/rollbar/#uses) for the details.

### Is this an official Rollbar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rollbar. The server calls the Rollbar API with your own Rollbar access, so it sees only the data that your account can see.

### How do I connect Rollbar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rollbar by UsefulAPI** and the URL `https://rollbar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rollbar access token**. Then turn on **Rollbar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rollbar https://rollbar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rollbar/#connect).

### How do I connect Rollbar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rollbar by UsefulAPI** and the URL `https://rollbar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rollbar access token**. Then install **Rollbar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rollbar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rollbar access token**. See [Before you connect](https://usefulapi.io/rollbar/#setup) for where to find it.

### Do I put my Rollbar key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rollbar access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rollbar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rollbar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rollbar.

### Can the AI change my Rollbar data?

Yes, if you approve it. 1 of the 15 Rollbar tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rollbar_usage_status` is free). They do not change the limits of the Rollbar API, which still apply. Each subscription covers this Rollbar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rollbar_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rollbar_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rollbar_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rollbar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rollbar_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rollbar MCP server page](https://usefulapi.io/rollbar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
