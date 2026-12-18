# Abby MCP server

> Read invoices, contacts, suppliers, payments and accounts; create contacts in Abby. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Abby).

- Server URL: https://abby.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/abby/

## Connect Abby to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Abby by UsefulAPI, URL https://abby.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Abby%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fabby.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http abby https://abby.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install abby@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Abby by UsefulAPI' https://abby.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add abby --url https://abby.usefulapi.io/mcp`, then `codex mcp login abby`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Abby by UsefulAPI, URL https://abby.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Abby by UsefulAPI, URL https://abby.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://abby.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abby API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Abby → **Settings → Integrations** → add a key. Abby shows the key only once; it starts with **suk_**. Your key is used only to call the Abby API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are overdue, and who owes us the most?
- Add a contact for Jane Doe with the email jane@example.com.
- Show the payments recorded against one of our overdue invoices.
- List the supplier expenses over 500 EUR from this quarter.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Abby server only.

## Tools (23)

### Read only (18)

- `abby_get_company`: Get company. Return the Abby company, the user the API key belongs to, and the company preferences (including isInTestMode). Good first call.
- `abby_list_documents`: List billing documents. List invoices, estimates, purchase orders, deposits and credit notes, paginated. Filter by customer, organization, search text or late status.
- `abby_get_document`: Get billing document. Return one billing document by id (invoice, estimate, purchase order, deposit or credit note), with its lines and state.
- `abby_list_contacts`: List contacts. List contacts (individual customers), paginated. Search by name or email.
- `abby_get_contact`: Get contact. Return one contact by id.
- `abby_list_organizations`: List organizations. List organizations (business customers) with their details, paginated.
- `abby_get_organization`: Get organization. Return one organization by id, with its billing details and contact count.
- `abby_list_products`: List catalog products. List the products and services in the catalog, paginated.
- `abby_get_product`: Get catalog product. Return one catalog product or service by id (price, unit, VAT code).
- `abby_list_opportunities`: List opportunities. List sales opportunities with the total amount, paginated. Filter by customer or category.
- `abby_get_opportunity`: Get opportunity. Return one sales opportunity by id (name, amount, category, customer).
- `abby_list_tasks`: List tasks. List follow-up tasks, with an optional filter by customer, opportunity or done state. The response has totalItems and data.
- `abby_list_suppliers`: List suppliers. List suppliers (providers), paginated. Search by name.
- `abby_list_purchases`: List purchase register entries. List supplier expenses in the purchase register (livre des achats), paginated, with amount and provider filters.
- `abby_list_received_invoices`: List received supplier invoices. List supplier invoices received through e-invoicing, paginated, with an optional status filter.
- `abby_list_accounting_accounts`: List accounting accounts. List the accounting accounts (chart of accounts) of the company.
- `abby_get_bank_transaction`: Get bank transaction. Return one bank transaction by id, with its label, amount, entries and linked invoices.
- `abby_list_invoice_payments`: List payments of an invoice. List the payments recorded against one invoice, deposit or credit note (amount, method, date, transaction).

### Changes data (1)

- `abby_create_contact`: Create contact. Create one contact (individual customer) in Abby. Creates the record only: no email is sent and no invoice is numbered.

### Your UsefulAPI plan (4)

- `abby_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `abby_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Abby tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `abby_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Abby (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `abby_cancel_subscription`: Cancel the paid plan. Cancel every paid Abby subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run abby\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Abby in Claude or ChatGPT?

Find overdue invoices and their payments. Look up a customer's billing details. Review supplier expenses. Check a bank transaction and the chart of accounts. Add a new customer contact. See [what you can do](https://usefulapi.io/abby/#uses) for the details.

### Is this an official Abby product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Abby. The server calls the Abby API with your own Abby access, so it sees only the data that your account can see.

### How do I connect Abby to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Abby by UsefulAPI** and the URL `https://abby.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Abby API key**. Then turn on **Abby by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http abby https://abby.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/abby/#connect).

### How do I connect Abby to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Abby by UsefulAPI** and the URL `https://abby.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Abby API key**. Then install **Abby by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Abby MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Abby API key**. See [Before you connect](https://usefulapi.io/abby/#setup) for where to find it.

### Do I put my Abby key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Abby API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Abby credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Abby API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Abby.

### Can the AI change my Abby data?

Yes, if you approve it. 1 of the 19 Abby tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`abby_usage_status` is free). They do not change the limits of the Abby API, which still apply. Each subscription covers this Abby server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `abby_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `abby_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `abby_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Abby tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `abby_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Abby MCP server page](https://usefulapi.io/abby/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
