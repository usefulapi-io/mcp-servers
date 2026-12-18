# Upsales MCP server

> Read companies, contacts, orders and activities; create companies and activities in Upsales. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Upsales).

- Server URL: https://upsales.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/upsales/

## Connect Upsales to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Upsales by UsefulAPI, URL https://upsales.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Upsales%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupsales.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http upsales https://upsales.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install upsales@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Upsales by UsefulAPI' https://upsales.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add upsales --url https://upsales.usefulapi.io/mcp`, then `codex mcp login upsales`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Upsales by UsefulAPI, URL https://upsales.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Upsales by UsefulAPI, URL https://upsales.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://upsales.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upsales API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Upsales settings (an admin user creates API keys). Your key is used only to call the Upsales API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which companies did we add this month?
- List open orders above 100000 with their stages.
- Show all activities for company 1234 from the last 30 days.
- Create a to-do for user 5 on company 1234 for next Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Upsales server only.

## Tools (23)

### Read only (17)

- `upsales_get_self`: Get the connected user. Return the Upsales user and company that the connected API key belongs to. Call this first to confirm which account is connected.
- `upsales_list_users`: List users. List the Upsales users (sales reps and admins) of the account, with their roles. Use the ids in other tools' filters or in create calls.
- `upsales_list_accounts`: List accounts. List companies (accounts) in Upsales. Use filters such as {"name": "Acme"} or {"regDate": "gte:2026-01-01"}.
- `upsales_get_account`: Get an account. Return one company (account) by its Upsales id, with users, addresses and custom fields.
- `upsales_list_contacts`: List contacts. List contacts (people) in Upsales. Example filters: {"email": "jane@acme.com"} for an exact match, or {"regDate": "gte:2026-01-01"}.
- `upsales_get_contact`: Get a contact. Return one contact (person) by its Upsales id.
- `upsales_list_orders`: List orders. List sales orders (opportunities) in Upsales. Example filters: {"value": "gt:100000"} or {"date": "gte:2026-01-01"}.
- `upsales_get_order`: Get an order. Return one sales order by its Upsales id, with its rows and stage.
- `upsales_list_order_stages`: List order stages. List the order stages (sales pipeline steps) with their ids, so order filters can use them.
- `upsales_list_agreements`: List agreements. List agreements (recurring contracts) in Upsales.
- `upsales_list_projects`: List projects. List projects in Upsales.
- `upsales_list_products`: List products. List products in the Upsales product catalogue with their prices.
- `upsales_list_activities`: List activities. List activities (to-dos, calls, meetings) in Upsales. Example filters: {"date": "gte:2026-11-01"} or {"client.id": "1234"} for one company.
- `upsales_get_activity`: Get an activity. Return one activity by its Upsales id.
- `upsales_list_appointments`: List appointments. List appointments (booked meetings) in Upsales.
- `upsales_list_tickets`: List support tickets. List support tickets in Upsales.
- `upsales_list_custom_fields`: List custom fields. List the custom field definitions for one entity type, with their ids. Use the ids in filters such as custom=eq:\<fieldId\>:\<value\> on the matching list tools.

### Changes data (2)

- `upsales_create_account`: Create an account. Create a company (account) in Upsales. Writes data: check the name first.
- `upsales_create_activity`: Create an activity. Create an activity (to-do or meeting) in Upsales, optionally linked to a company, contacts and users. Writes data.

### Your UsefulAPI plan (4)

- `upsales_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `upsales_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Upsales tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `upsales_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Upsales (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `upsales_cancel_subscription`: Cancel the paid plan. Cancel every paid Upsales subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run upsales\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Upsales in Claude or ChatGPT?

Find companies added this month. Review orders above a value. Read the activity history of one company. Look up a contact by email. Create a to-do for a company. Create a company after a duplicate check. See [what you can do](https://usefulapi.io/upsales/#uses) for the details.

### Is this an official Upsales product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Upsales. The server calls the Upsales API with your own Upsales access, so it sees only the data that your account can see.

### How do I connect Upsales to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Upsales by UsefulAPI** and the URL `https://upsales.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Upsales API key**. Then turn on **Upsales by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http upsales https://upsales.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/upsales/#connect).

### How do I connect Upsales to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Upsales by UsefulAPI** and the URL `https://upsales.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Upsales API key**. Then install **Upsales by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Upsales MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Upsales API key**. See [Before you connect](https://usefulapi.io/upsales/#setup) for where to find it.

### Do I put my Upsales key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upsales API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Upsales credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Upsales API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Upsales.

### Can the AI change my Upsales data?

Yes, if you approve it. 2 of the 19 Upsales tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`upsales_usage_status` is free). They do not change the limits of the Upsales API, which still apply. Each subscription covers this Upsales server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `upsales_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `upsales_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `upsales_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Upsales tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `upsales_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Upsales MCP server page](https://usefulapi.io/upsales/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
