# Maqplan ERP MCP server

> Read customers, products, sales orders, invoices, NF-e and financial entries in Maqplan ERP. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Maqplan ERP).

- Server URL: https://erp-saas-maqplan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/erp-saas-maqplan/

## Connect Maqplan ERP to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Maqplan ERP by UsefulAPI, URL https://erp-saas-maqplan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Maqplan%20ERP%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ferp-saas-maqplan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http erp-saas-maqplan https://erp-saas-maqplan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install erp-saas-maqplan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Maqplan ERP by UsefulAPI' https://erp-saas-maqplan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add erp-saas-maqplan --url https://erp-saas-maqplan.usefulapi.io/mcp`, then `codex mcp login erp-saas-maqplan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Maqplan ERP by UsefulAPI, URL https://erp-saas-maqplan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Maqplan ERP by UsefulAPI, URL https://erp-saas-maqplan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://erp-saas-maqplan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Maqplan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the ERP: **API Keys** screen, or ask Maqplan support. Each key belongs to one company and one branch, and it sets the scope of every call. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the first 20 customers of our ERP company.
- Show sales order 1234 with its details.
- Show the newest invoices in our ERP, latest first.
- Show the stock balances of product 42.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Maqplan ERP server only.

## Tools (26)

### Read only (22)

- `maqplan_get_company`: Get the company. Get the ERP company that the API key belongs to.
- `maqplan_list_branches`: List branches. List branches (filiais) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_branch`: Get a branch. Get one branch (filial) by id, with all its fields.
- `maqplan_list_customers`: List customers. List customers (clientes) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_customer`: Get a customer. Get one customer (cliente) by id, with all its fields.
- `maqplan_list_people`: List people. List people (pessoas: customers, suppliers, carriers) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_person`: Get a person. Get one person (pessoa) by id, with all its fields.
- `maqplan_list_products`: List products. List products (produtos) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_product`: Get a product. Get one product (produto) by id, with all its fields.
- `maqplan_list_stock_balances`: List stock balances. List stock balances per product (estoque por produto) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_list_sales_orders`: List sales orders. List sales orders (pedidos de venda) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_sales_order`: Get a sales order. Get one sales order (pedido de venda) by id, with all its fields.
- `maqplan_list_invoices`: List invoices. List invoices and charges (faturas) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_invoice`: Get an invoice. Get one invoice (fatura) by id, with all its fields.
- `maqplan_list_sellers`: List sellers. List sellers (vendedores) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_list_fiscal_operations`: List fiscal operations. List fiscal operation natures (naturezas de operação) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_list_nfe`: List NF-e. List electronic invoices (NF-e) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_nfe`: Get an NF-e. Get one electronic invoice (NF-e) by id, with all its fields.
- `maqplan_list_financial_entries`: List financial entries. List financial entries (lançamentos financeiros) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_get_financial_entry`: Get a financial entry. Get one financial entry (lançamento financeiro) by id, with all its fields.
- `maqplan_list_payment_methods`: List payment methods. List payment methods (formas de pagamento) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.
- `maqplan_list_chart_of_accounts`: List chart of accounts. List chart of accounts entries (plano de contas) of the ERP company and branch that the API key belongs to. Filter with where, order, limit and skip.

### Your UsefulAPI plan (4)

- `maqplan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `maqplan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Maqplan ERP tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `maqplan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Maqplan ERP (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `maqplan_cancel_subscription`: Cancel the paid plan. Cancel every paid Maqplan ERP subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run maqplan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Maqplan ERP in Claude or ChatGPT?

Review sales orders and invoices with their customer. Check stock before you promise a delivery. Read the electronic invoices (NF-e) of the company. Review financial entries against the chart of accounts. Review branches and sellers of the ERP company. See [what you can do](https://usefulapi.io/erp-saas-maqplan/#uses) for the details.

### Is this an official Maqplan ERP product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Maqplan ERP. The server calls the Maqplan ERP API with your own Maqplan ERP access, so it sees only the data that your account can see.

### How do I connect Maqplan ERP to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Maqplan ERP by UsefulAPI** and the URL `https://erp-saas-maqplan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Maqplan API key**. Then turn on **Maqplan ERP by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http erp-saas-maqplan https://erp-saas-maqplan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/erp-saas-maqplan/#connect).

### How do I connect Maqplan ERP to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Maqplan ERP by UsefulAPI** and the URL `https://erp-saas-maqplan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Maqplan API key**. Then install **Maqplan ERP by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Maqplan ERP MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Maqplan API key**. See [Before you connect](https://usefulapi.io/erp-saas-maqplan/#setup) for where to find it.

### Do I put my Maqplan ERP key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Maqplan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Maqplan ERP credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Maqplan ERP API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Maqplan ERP.

### Can the AI change my Maqplan ERP data?

All 22 Maqplan ERP tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`maqplan_usage_status` is free). They do not change the limits of the Maqplan ERP API, which still apply. Each subscription covers this Maqplan ERP server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `maqplan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `maqplan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `maqplan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Maqplan ERP tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `maqplan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Maqplan ERP MCP server page](https://usefulapi.io/erp-saas-maqplan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
