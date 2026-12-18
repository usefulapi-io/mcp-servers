# AgencyAnalytics MCP server

> List clients and rankings, and create or update clients, users and backlinks in AgencyAnalytics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AgencyAnalytics).

- Server URL: https://agencyanalytics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agencyanalytics/

## Connect AgencyAnalytics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AgencyAnalytics by UsefulAPI, URL https://agencyanalytics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AgencyAnalytics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagencyanalytics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agencyanalytics https://agencyanalytics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agencyanalytics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AgencyAnalytics by UsefulAPI' https://agencyanalytics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agencyanalytics --url https://agencyanalytics.usefulapi.io/mcp`, then `codex mcp login agencyanalytics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AgencyAnalytics by UsefulAPI, URL https://agencyanalytics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AgencyAnalytics by UsefulAPI, URL https://agencyanalytics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agencyanalytics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyAnalytics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in AgencyAnalytics → **Settings → API**. Only the account Admin can see the key. Use the key itself, not a cURL token from the API playground. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our clients have the most keywords in the top 3 this month?
- List all users on our account and their roles.
- Add a new client called Acme Dental with the URL acme-dental.com.
- Show the backlinks we track for the Acme Dental client.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AgencyAnalytics server only.

## Tools (20)

### Read only (8)

- `agencyanalytics_list_clients`: List clients. List the agency's clients (campaigns) with the fields you ask for. Good first call to find a client\_id. API: asset campaign, operation read.
- `agencyanalytics_get_client`: Get a client. Get one client (campaign) by its id. API: asset campaign, operation read, filter id.
- `agencyanalytics_list_users`: List users. List users on the account with the fields you ask for (for example role, status, campaign\_access). API: asset user, operation read.
- `agencyanalytics_get_user`: Get a user. Get one user by id. API: asset user, operation read, filter id.
- `agencyanalytics_list_keywords`: List keywords. List the tracked keywords of one client, with their id. API: asset keyword, operation read, filter campaign\_id.
- `agencyanalytics_get_keyword_rankings`: Get keyword rankings. Read keyword rankings for one client. API: asset keyword-rankings, operation read, filter campaign\_id.
- `agencyanalytics_get_client_rankings`: Get client rankings. Read the ranking history of one client over time. API: asset campaign-rankings, operation read, filter campaign\_id.
- `agencyanalytics_list_backlinks`: List backlinks. List Backlink Manager records, optionally for one client. API: asset backlink, operation read.

### Changes data (8)

- `agencyanalytics_create_client`: Create a client. Create a client (campaign) from the given fields, for example company and url. Creates live account data. API: asset campaign, operation create.
- `agencyanalytics_update_client`: Update a client. Change fields on one client (campaign) by id. Changes live account data. API: asset campaign, operation update.
- `agencyanalytics_create_user`: Create a user. Create a user from the given fields, for example email, first\_name, last\_name, role. Creates live account data. API: asset user, operation create.
- `agencyanalytics_update_user`: Update a user. Change fields on one user by id. Changes live account data. API: asset user, operation update.
- `agencyanalytics_create_backlink`: Create a backlink. Add a backlink record to Backlink Manager from the given fields (for example campaign\_id, url, target\_url). Creates live data. API: asset backlink, operation create.
- `agencyanalytics_update_backlink`: Update a backlink. Change fields on one Backlink Manager record by id. Changes live data. API: asset backlink, operation update.
- `agencyanalytics_create_competitor`: Create a competitor. Add a competitor to a client from the given fields (for example campaign\_id, url). Creates live data. API: asset competitor, operation create.
- `agencyanalytics_create_tag`: Create a tag. Create a tag from the given fields (for example name). Creates live account data. API: asset tag, operation create.

### Your UsefulAPI plan (4)

- `agencyanalytics_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agencyanalytics_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AgencyAnalytics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agencyanalytics_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AgencyAnalytics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agencyanalytics_cancel_subscription`: Cancel the paid plan. Cancel every paid AgencyAnalytics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agencyanalytics\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AgencyAnalytics in Claude or ChatGPT?

Compare clients by keyword rankings. Review tracked keywords of a client. Add a new client with a competitor. Track a backlink for a client. Review account users and their roles. See [what you can do](https://usefulapi.io/agencyanalytics/#uses) for the details.

### Is this an official AgencyAnalytics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AgencyAnalytics. The server calls the AgencyAnalytics API with your own AgencyAnalytics access, so it sees only the data that your account can see.

### How do I connect AgencyAnalytics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AgencyAnalytics by UsefulAPI** and the URL `https://agencyanalytics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AgencyAnalytics API key**. Then turn on **AgencyAnalytics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agencyanalytics https://agencyanalytics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agencyanalytics/#connect).

### How do I connect AgencyAnalytics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AgencyAnalytics by UsefulAPI** and the URL `https://agencyanalytics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AgencyAnalytics API key**. Then install **AgencyAnalytics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AgencyAnalytics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AgencyAnalytics API key**. See [Before you connect](https://usefulapi.io/agencyanalytics/#setup) for where to find it.

### Do I put my AgencyAnalytics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyAnalytics API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AgencyAnalytics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AgencyAnalytics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AgencyAnalytics.

### Can the AI change my AgencyAnalytics data?

Yes, if you approve it. 8 of the 16 AgencyAnalytics tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agencyanalytics_usage_status` is free). They do not change the limits of the AgencyAnalytics API, which still apply. Each subscription covers this AgencyAnalytics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agencyanalytics_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agencyanalytics_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agencyanalytics_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AgencyAnalytics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agencyanalytics_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AgencyAnalytics MCP server page](https://usefulapi.io/agencyanalytics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
