# Lekker Accounting MCP server

> Read invoices, clients, expenses and payments; add clients and expenses in Lekker Accounting. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lekker Accounting).

- Server URL: https://lekker-accounting.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lekker-accounting/

## Connect Lekker Accounting to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lekker Accounting by UsefulAPI, URL https://lekker-accounting.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lekker%20Accounting%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flekker-accounting.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lekker-accounting https://lekker-accounting.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lekker-accounting@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lekker Accounting by UsefulAPI' https://lekker-accounting.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lekker-accounting --url https://lekker-accounting.usefulapi.io/mcp`, then `codex mcp login lekker-accounting`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lekker Accounting by UsefulAPI, URL https://lekker-accounting.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lekker Accounting by UsefulAPI, URL https://lekker-accounting.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lekker-accounting.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lekker Accounting personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Lekker Accounting → **Settings → Claude**. Choose **read only** if the assistant should not create or change records. The token acts for your user in one workspace; it is used only to call the API for you and is never shown to anyone.

## Example requests

- Which invoices are overdue, and who owes us the most?
- Show the unpaid invoices for client Mokoena Consulting this year.
- Add a client called Thandi Mokoena with the email accounts@mokoena.example.
- What expenses did we record in October, grouped by category?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lekker Accounting server only.

## Tools (21)

### Read only (14)

- `lekkeraccounting_whoami`: Show the connected workspace. Show the user and workspace this token acts for, the token's abilities, the user's permissions and the invoice allowance left this month. Good first call.
- `lekkeraccounting_list_clients`: List clients. List clients (the people and businesses the workspace invoices), newest first. Search matches first name, last name, company name or email.
- `lekkeraccounting_get_client`: Get a client. Get one client with its contact, VAT number and address.
- `lekkeraccounting_list_products`: List products. List products and services with unit price and tax rate.
- `lekkeraccounting_list_invoices`: List invoices. List invoices with status, dates and totals. Status: 0 Draft, 1 Unpaid, 2 Paid, 3 Partially Paid, 4 Overdue. The response also shows the invoice allowance left this month.
- `lekkeraccounting_get_invoice`: Get an invoice. Get one invoice with its client, line items, totals, status and due date.
- `lekkeraccounting_list_quotes`: List quotes. List quotes. Status: 0 Draft, 1 Converted, 2 Pending.
- `lekkeraccounting_list_payments`: List payments. List payments recorded against invoices. New payments start unapproved. Filter by invoice, approval state or payment date.
- `lekkeraccounting_list_purchase_orders`: List purchase orders. List purchase orders to suppliers. Status: 0 Draft, 1 Sent, 2 Confirmed, 3 Received, 5 Cancelled.
- `lekkeraccounting_list_expenses`: List expenses. List expenses (supplier costs) by date, category or search text.
- `lekkeraccounting_get_expense`: Get an expense. Get one expense with its supplier, amounts, tax, category and status.
- `lekkeraccounting_list_currencies`: List currencies. List the currencies enabled for the workspace, with their ids.
- `lekkeraccounting_list_expense_categories`: List expense categories. List the expense categories with their ids.
- `lekkeraccounting_list_banking_details`: List banking details. List the workspace's banking details (the bank accounts shown on invoices).

### Changes data (3)

- `lekkeraccounting_create_client`: Create a client (write). WRITE: create a client in the workspace. Needs a write token. Only first and last name are required.
- `lekkeraccounting_update_client`: Update a client (write). WRITE: change the given fields of a client. The current record is read first and merged, so fields you do not pass keep their values. Needs a write token. GET then PUT /clients/{id}.
- `lekkeraccounting_create_expense`: Create an expense (write). WRITE: record a supplier expense. Amounts are numbers; send the net amount, the tax and the total. Needs a write token.

### Your UsefulAPI plan (4)

- `lekkeraccounting_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lekkeraccounting_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lekker Accounting tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lekkeraccounting_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lekker Accounting (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lekkeraccounting_cancel_subscription`: Cancel the paid plan. Cancel every paid Lekker Accounting subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lekkeraccounting\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lekker Accounting in Claude or ChatGPT?

Review overdue and unpaid invoices. Review payments received. Track expenses by category. Find, add or update a client. Record a supplier expense. Check quotes and purchase orders. See [what you can do](https://usefulapi.io/lekker-accounting/#uses) for the details.

### Is this an official Lekker Accounting product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lekker Accounting. The server calls the Lekker Accounting API with your own Lekker Accounting access, so it sees only the data that your account can see.

### How do I connect Lekker Accounting to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lekker Accounting by UsefulAPI** and the URL `https://lekker-accounting.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lekker Accounting personal access token**. Then turn on **Lekker Accounting by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lekker-accounting https://lekker-accounting.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lekker-accounting/#connect).

### How do I connect Lekker Accounting to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lekker Accounting by UsefulAPI** and the URL `https://lekker-accounting.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lekker Accounting personal access token**. Then install **Lekker Accounting by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lekker Accounting MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lekker Accounting personal access token**. See [Before you connect](https://usefulapi.io/lekker-accounting/#setup) for where to find it.

### Do I put my Lekker Accounting key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lekker Accounting personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lekker Accounting credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lekker Accounting API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lekker Accounting.

### Can the AI change my Lekker Accounting data?

Yes, if you approve it. 3 of the 17 Lekker Accounting tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lekkeraccounting_usage_status` is free). They do not change the limits of the Lekker Accounting API, which still apply. Each subscription covers this Lekker Accounting server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lekkeraccounting_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lekkeraccounting_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lekkeraccounting_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lekker Accounting tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lekkeraccounting_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lekker Accounting MCP server page](https://usefulapi.io/lekker-accounting/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
