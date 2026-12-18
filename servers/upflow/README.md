# Upflow MCP server

> Read customers, invoices, payments, refunds and collection actions in Upflow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Upflow).

- Server URL: https://upflow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/upflow/

## Connect Upflow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Upflow by UsefulAPI, URL https://upflow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Upflow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fupflow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http upflow https://upflow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install upflow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Upflow by UsefulAPI' https://upflow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add upflow --url https://upflow.usefulapi.io/mcp`, then `codex mcp login upflow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Upflow by UsefulAPI, URL https://upflow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Upflow by UsefulAPI, URL https://upflow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://upflow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upflow API key** and **Upflow API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create both in Upflow under **Organization settings → Apps → API**. A key pair covers one organization. Your key and secret are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Who are our top 5 debtors by outstanding balance?
- Which invoices are overdue by more than 60 days?
- How much did we collect from payments this month?
- Show the open collection actions assigned to me and their due dates.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Upflow server only.

## Tools (22)

### Read only (18)

- `upflow_list_customers`: List customers. List customers with balances, amount due and dunning plan. Use it to find the debtors.
- `upflow_get_customer`: Get a customer. Get one customer with its address, balance and dunning plan.
- `upflow_list_customer_contacts`: List customer contacts. List the contacts of one customer (accounting, payer and other positions).
- `upflow_list_customer_account_managers`: List customer account managers. List the users assigned to one customer as account managers.
- `upflow_list_invoices`: List invoices. List invoices with state (DUE, OVERDUE, PAID, WRITTEN\_OFF, DISPUTED), amounts and due dates. Filter by customer or state.
- `upflow_get_invoice`: Get an invoice. Get one invoice with its payments, allocations and state.
- `upflow_list_payments`: List payments. List payments with amounts, dates, the customer and the invoices they cover.
- `upflow_get_payment`: Get a payment. Get one payment with the invoices it is linked to.
- `upflow_list_credit_notes`: List credit notes. List credit notes with amounts and the invoices they are linked to.
- `upflow_get_credit_note`: Get a credit note. Get one credit note with its allocations.
- `upflow_list_refunds`: List refunds. List refunds with amounts and the payments or credit notes they are linked to.
- `upflow_get_refund`: Get a refund. Get one refund with its linked payments and credit notes.
- `upflow_list_actions`: List collection actions. List collection actions (reminders, calls, letters and tasks) with their state, due date and customer.
- `upflow_list_notes`: List notes. List collection notes on customers, users or invoices.
- `upflow_list_dunning_plans`: List dunning plans. List the dunning plans (collection workflows) of the organization.
- `upflow_list_users`: List users. List the users of the organization, for example to find an account manager or an action owner.
- `upflow_list_bank_accounts`: List bank accounts. List the bank accounts of the organization used to match incoming payments.
- `upflow_list_custom_fields`: List custom fields. List the custom fields defined for customers, invoices and contacts.

### Your UsefulAPI plan (4)

- `upflow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `upflow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Upflow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `upflow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Upflow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `upflow_cancel_subscription`: Cancel the paid plan. Cancel every paid Upflow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run upflow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Upflow in Claude or ChatGPT?

Find the largest overdue debtors. Match incoming payments to invoices. Review credit notes and refunds. Follow collection actions and notes. Prepare a call with a customer. See [what you can do](https://usefulapi.io/upflow/#uses) for the details.

### Is this an official Upflow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Upflow. The server calls the Upflow API with your own Upflow access, so it sees only the data that your account can see.

### How do I connect Upflow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Upflow by UsefulAPI** and the URL `https://upflow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Upflow API key** and **Upflow API secret**. Then turn on **Upflow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http upflow https://upflow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/upflow/#connect).

### How do I connect Upflow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Upflow by UsefulAPI** and the URL `https://upflow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Upflow API key** and **Upflow API secret**. Then install **Upflow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Upflow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Upflow API key** and **Upflow API secret**. See [Before you connect](https://usefulapi.io/upflow/#setup) for where to find them.

### Do I put my Upflow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Upflow API key** and **Upflow API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Upflow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Upflow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Upflow.

### Can the AI change my Upflow data?

All 18 Upflow tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`upflow_usage_status` is free). They do not change the limits of the Upflow API, which still apply. Each subscription covers this Upflow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `upflow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `upflow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `upflow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Upflow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `upflow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Upflow MCP server page](https://usefulapi.io/upflow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
