# Weel MCP server

> Read users, transactions, budgets, balances, custom fields and tax rates in Weel. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Weel).

- Server URL: https://weels.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/weels/

## Connect Weel to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Weel by UsefulAPI, URL https://weels.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Weel%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fweels.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http weels https://weels.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install weels@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Weel by UsefulAPI' https://weels.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add weels --url https://weels.usefulapi.io/mcp`, then `codex mcp login weels`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Weel by UsefulAPI, URL https://weels.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Weel by UsefulAPI, URL https://weels.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://weels.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weel API key** and **Business ID (client_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Weel → **Settings → API → Create New API Key**. The Business ID is the numeric `client_id` of the business that issued the key. Your key is used only to call the Weel API on your behalf.

## Example requests

- Which card transactions still need an expense completed?
- What is the current balance in each currency?
- List the budgets and how many members each one has.
- Show all transactions cleared in the last 7 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Weel server only.

## Tools (28)

### Read only (24)

- `weel_list_users`: List users. List the active employees of the business.
- `weel_get_user`: Get a user. Get one employee by id, with role and delegation settings.
- `weel_list_user_budget_members`: List budgets for a user. List the budgets a user is a member of.
- `weel_list_invites`: List invites. List pending and accepted user invites (cancelled ones are excluded).
- `weel_list_roles`: List roles. List the roles that can be assigned to users in the business.
- `weel_list_transactions`: List transactions. List card and reimbursement transactions, newest first, with optional date, status and expense-completion filters. Purchases have negative amounts.
- `weel_get_transaction`: Get a transaction. Get one transaction by id, including GST (same sign as amount).
- `weel_list_budgets`: List budgets. List budgets and subscriptions, with optional type and member-limit filters.
- `weel_get_budget`: Get a budget. Get one budget's settings and available amount.
- `weel_list_budget_members`: List budget members. List the users invited to a budget.
- `weel_get_budget_member`: Get a budget member. Get one budget member, including its reset amount when the budget has member limits.
- `weel_list_budget_owners`: List budget owners. List the owners of a budget.
- `weel_list_budget_topups`: List budget top-ups. List the top-ups (available-amount changes) of a budget.
- `weel_list_budget_member_topups`: List budget member top-ups. List the top-ups of one budget member.
- `weel_list_statements`: List statements. List account balance statements for a date range.
- `weel_get_balances`: Get account balances. Get the real-time balance for each currency of the business.
- `weel_list_custom_fields`: List custom fields. List the custom fields of the business (tags for expenses).
- `weel_get_custom_field`: Get a custom field. Get one custom field by id.
- `weel_list_custom_field_options`: List custom field options. List the options of a LIST custom field, including disabled ones.
- `weel_list_custom_field_budgets`: List budgets linked to a custom field. List the budgets that have this custom field assigned.
- `weel_list_accounting_codes`: List accounting codes. List the GL (general ledger) accounting codes of the business.
- `weel_list_categories`: List expense categories. List expense categories, system and custom. Set custom to true for custom ones only.
- `weel_list_tax_rates`: List tax rates. List the tax rates configured for the business (read-only).
- `weel_get_tax_rate`: Get a tax rate. Get one tax rate by id.

### Your UsefulAPI plan (4)

- `weel_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `weel_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Weel tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `weel_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Weel (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `weel_cancel_subscription`: Cancel the paid plan. Cancel every paid Weel subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run weel\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Weel in Claude or ChatGPT?

Find card transactions that still need an expense. Check balances in each currency. Review budgets and their members. Check which budgets a user belongs to. Map expenses to tags and accounting codes. See [what you can do](https://usefulapi.io/weels/#uses) for the details.

### Is this an official Weel product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Weel. The server calls the Weel API with your own Weel access, so it sees only the data that your account can see.

### How do I connect Weel to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Weel by UsefulAPI** and the URL `https://weels.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Weel API key** and **Business ID (client_id)**. Then turn on **Weel by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http weels https://weels.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/weels/#connect).

### How do I connect Weel to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Weel by UsefulAPI** and the URL `https://weels.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Weel API key** and **Business ID (client_id)**. Then install **Weel by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Weel MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Weel API key** and **Business ID (client_id)**. See [Before you connect](https://usefulapi.io/weels/#setup) for where to find them.

### Do I put my Weel key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weel API key** and **Business ID (client_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Weel credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Weel API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Weel.

### Can the AI change my Weel data?

All 24 Weel tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`weel_usage_status` is free). They do not change the limits of the Weel API, which still apply. Each subscription covers this Weel server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `weel_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `weel_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `weel_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Weel tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `weel_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Weel MCP server page](https://usefulapi.io/weels/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
