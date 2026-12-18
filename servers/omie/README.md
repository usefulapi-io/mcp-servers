# Omie MCP server

> Read customers, sales and service orders, stock and receivables in Omie. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Omie).

- Server URL: https://omie.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/omie/

## Connect Omie to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Omie by UsefulAPI, URL https://omie.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Omie%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fomie.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http omie https://omie.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install omie@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Omie by UsefulAPI' https://omie.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add omie --url https://omie.usefulapi.io/mcp`, then `codex mcp login omie`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Omie by UsefulAPI, URL https://omie.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Omie by UsefulAPI, URL https://omie.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://omie.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **App Key** and **App Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Omie open Meus aplicativos (an administrator is needed), choose your app, and copy the App Key and App Secret. The app needs the Omie API package. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which customers changed in Omie this week?
- Show the sales orders from November and their totals.
- What is the stock position of product 1234 today?
- Which receivables are due in the next 7 days?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Omie server only.

## Tools (16)

### Read only (12)

- `omie_list_companies`: List companies. List the company records in the connected Omie app, with their names and ids. Good first call to confirm which company is connected. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/geral/empresas/ (ListarEmpresas).
- `omie_list_customers`: List customers. List customers and suppliers (clientes e fornecedores) with their codes and tax ids. The date range matches inclusion and change dates; give both dates or neither. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/geral/clientes/ (ListarClientes).
- `omie_get_customer`: Get a customer. Get one customer or supplier by its Omie code (codigo\_cliente\_omie) or its integration code (codigo\_cliente\_integracao). Omie API: POST /api/v1/geral/clientes/ (ConsultarCliente).
- `omie_list_products`: List products. List products and services with their codes, descriptions and status. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/geral/produtos/ (ListarProdutos).
- `omie_get_product`: Get a product. Get one product by its Omie code (codigo\_produto) or its integration code (codigo\_produto\_integracao). Omie API: POST /api/v1/geral/produtos/ (ConsultarProduto).
- `omie_list_sales_orders`: List sales orders. List sales orders (pedidos de venda) with customer, date, stage and totals. The date range matches inclusion and change dates; give both dates or neither. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/produtos/pedido/ (ListarPedidos).
- `omie_get_sales_order`: Get a sales order. Get one sales order by its Omie code (codigo\_pedido), its order number (numero\_pedido) or its integration code (codigo\_pedido\_integracao). Omie API: POST /api/v1/produtos/pedido/ (ConsultarPedido).
- `omie_list_service_orders`: List service orders. List service orders (ordens de serviço) with customer, status, stage and dates. The date range matches inclusion and change dates; give both dates or neither. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/servicos/os/ (ListarOS).
- `omie_get_service_order`: Get a service order. Get one service order by its Omie code (nCodOS) or its integration code (cCodIntOS). Omie API: POST /api/v1/servicos/os/ (ConsultarOS).
- `omie_get_stock_position`: Get stock position. Get the stock position of one product on a date: quantities per stock location. Give the Omie product id (nIdProduto) or the product code shown in Omie (cCodigo). Omie API: POST /api/v1/estoque/resumo/ (ObterEstoqueProduto).
- `omie_search_financial_titles`: Search receivables and payables. Search accounts receivable and payable titles (títulos) by due, issue or customer filters. Read one page at a time and wait for each reply: Omie can refuse parallel calls of the same method. Omie API: POST /api/v1/financas/pesquisartitulos/ (PesquisarLancamentos).
- `omie_get_financial_summary`: Get financial summary. Get the financial summary of the company on a date: bank balances, payables and receivables. Omie API: POST /api/v1/financas/resumo/ (ObterResumoFinancas).

### Your UsefulAPI plan (4)

- `omie_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `omie_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Omie tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `omie_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Omie (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `omie_cancel_subscription`: Cancel the paid plan. Cancel every paid Omie subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run omie\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Omie in Claude or ChatGPT?

Confirm the company and its cash position. Find customers that changed this week. Review sales orders and their totals. Check service orders. Check stock and product records. Follow receivables and payables that fall due. See [what you can do](https://usefulapi.io/omie/#uses) for the details.

### Is this an official Omie product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Omie. The server calls the Omie API with your own Omie access, so it sees only the data that your account can see.

### How do I connect Omie to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Omie by UsefulAPI** and the URL `https://omie.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **App Key** and **App Secret**. Then turn on **Omie by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http omie https://omie.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/omie/#connect).

### How do I connect Omie to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Omie by UsefulAPI** and the URL `https://omie.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **App Key** and **App Secret**. Then install **Omie by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Omie MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **App Key** and **App Secret**. See [Before you connect](https://usefulapi.io/omie/#setup) for where to find them.

### Do I put my Omie key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **App Key** and **App Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Omie credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Omie API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Omie.

### Can the AI change my Omie data?

All 12 Omie tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`omie_usage_status` is free). They do not change the limits of the Omie API, which still apply. Each subscription covers this Omie server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `omie_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `omie_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `omie_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Omie tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `omie_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Omie MCP server page](https://usefulapi.io/omie/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
