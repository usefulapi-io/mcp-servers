# RD Station MCP server

> Read CRM deals, contacts and tasks, and write contacts, deals and tasks in RD Station. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RD Station).

- Server URL: https://rd-station.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rd-station/

## Connect RD Station to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RD Station by UsefulAPI, URL https://rd-station.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RD%20Station%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frd-station.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rd-station https://rd-station.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rd-station@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RD Station by UsefulAPI' https://rd-station.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rd-station --url https://rd-station.usefulapi.io/mcp`, then `codex mcp login rd-station`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RD Station by UsefulAPI, URL https://rd-station.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RD Station by UsefulAPI, URL https://rd-station.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rd-station.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RD Station CRM user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use the token of your own CRM user (RD Station CRM: your profile, token section). The CRM API acts with that user's visibility. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are in the negotiation stage, and who owns each one?
- Create a follow-up call task for Monday on the Acme deal.
- Move the Blue Harbour deal to the proposal stage and set its closing date to 2026-12-15.
- Show me the contacts I added this week and their companies.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this RD Station server only.

## Tools (21)

### Read only (12)

- `rdstation_get_current_user`: Get the connected user. Get the CRM user that owns the connected token: name, e-mail, role and teams.
- `rdstation_list_users`: List users. List the users of the CRM account. Optionally only active or only inactive users.
- `rdstation_list_contacts`: List contacts. List contacts. The CRM returns at most the first 10,000 records per request; page through with `page`.
- `rdstation_get_contact`: Get a contact. Get one contact by its id.
- `rdstation_list_deals`: List deals. List deals (negociações). The CRM returns at most the first 10,000 records per request.
- `rdstation_get_deal`: Get a deal. Get one deal (negociação) by its id.
- `rdstation_list_pipelines`: List pipelines. List the sales pipelines (funis de vendas). Use their ids to filter deals and stages.
- `rdstation_list_stages`: List stages. List the stages (etapas) of the deal pipelines, optionally of one pipeline.
- `rdstation_list_organizations`: List companies. List companies (organizations) of the CRM account.
- `rdstation_list_tasks`: List tasks. List tasks (tarefas), optionally by deal, owner, done state, type or date range.
- `rdstation_list_activities`: List activities. List activities (atividades, the timeline of a deal or of the account) by type and date range.
- `rdstation_list_custom_fields`: List custom fields. List the custom fields of the account and their ids, so you can read or set them on records.

### Changes data (5)

- `rdstation_create_contact`: Create a contact. Create a contact. Writes a new record to the CRM.
- `rdstation_update_contact`: Update a contact. Change the given fields of one contact. Fields you leave out are not sent.
- `rdstation_create_deal`: Create a deal. Create a deal in a stage of a pipeline. Writes a new record to the CRM.
- `rdstation_update_deal`: Update a deal. Change the given fields of one deal, for example move it to another stage or mark it won or lost. Fields you leave out are not sent.
- `rdstation_create_task`: Create a task. Create a task (tarefa), for example a follow-up call on a deal. Writes a new record to the CRM.

### Your UsefulAPI plan (4)

- `rdstation_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rdstation_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RD Station tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rdstation_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RD Station (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rdstation_cancel_subscription`: Cancel the paid plan. Cancel every paid RD Station subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rdstation\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RD Station in Claude or ChatGPT?

Review deals by pipeline stage. Move a deal to another stage. Plan follow-up tasks. Review the activity history. Add a contact from a new lead. See [what you can do](https://usefulapi.io/rd-station/#uses) for the details.

### Is this an official RD Station product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RD Station. The server calls the RD Station API with your own RD Station access, so it sees only the data that your account can see.

### How do I connect RD Station to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RD Station by UsefulAPI** and the URL `https://rd-station.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RD Station CRM user token**. Then turn on **RD Station by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rd-station https://rd-station.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rd-station/#connect).

### How do I connect RD Station to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RD Station by UsefulAPI** and the URL `https://rd-station.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RD Station CRM user token**. Then install **RD Station by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RD Station MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RD Station CRM user token**. See [Before you connect](https://usefulapi.io/rd-station/#setup) for where to find it.

### Do I put my RD Station key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RD Station CRM user token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RD Station credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RD Station API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RD Station.

### Can the AI change my RD Station data?

Yes, if you approve it. 5 of the 17 RD Station tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rdstation_usage_status` is free). They do not change the limits of the RD Station API, which still apply. Each subscription covers this RD Station server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rdstation_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rdstation_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rdstation_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RD Station tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rdstation_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RD Station MCP server page](https://usefulapi.io/rd-station/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
