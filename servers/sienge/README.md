# Sienge MCP server

> Read customers, sales contracts, receivables, purchase orders and units; create customers in Sienge. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sienge).

- Server URL: https://sienge.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sienge/

## Connect Sienge to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sienge by UsefulAPI, URL https://sienge.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sienge%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsienge.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sienge https://sienge.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sienge@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sienge by UsefulAPI' https://sienge.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sienge --url https://sienge.usefulapi.io/mcp`, then `codex mcp login sienge`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sienge by UsefulAPI, URL https://sienge.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sienge by UsefulAPI, URL https://sienge.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sienge.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sienge subdomain**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the first part of your Sienge address (`https://**yourcompany**.sienge.com.br`). Create the API user in the **Painel de Integrações** of your Sienge account and give it access only to the data you need. Sienge limits requests per minute and per day by your API package; a limit answer is passed on to your AI client. This server reads data and creates customers. It does not delete, cancel or post anything. Requested data passes to your chosen AI client and its LLM provider. Disable the API user in Sienge to stop access.

## Example requests

- Which customers were added to Sienge this month?
- Show the open receivable bills and their installments for customer 45.
- Which purchase orders are still pending delivery?
- Create a customer, a legal person named Acme Ltda with CNPJ 12345678000195.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sienge server only.

## Tools (21)

### Read only (16)

- `sienge_list_customers`: List customers. List the customers of the Sienge account, ordered by id. Filter by CPF or CNPJ, enterprise, or create and change dates.
- `sienge_get_customer`: Get a customer. Show one customer with its phones, addresses, agents, procurators, spouse and family income.
- `sienge_list_companies`: List companies. List the companies (business units) of the Sienge account, ordered by id.
- `sienge_list_enterprises`: List enterprises. List the enterprises (construction projects) of the account. Filter by company or type.
- `sienge_list_creditors`: List creditors. List the creditors (suppliers and other payees), filtered by CPF, CNPJ or name.
- `sienge_get_creditor`: Get a creditor. Show one creditor with its contacts, phones, address, bank data and tax classification.
- `sienge_list_sales_contracts`: List sales contracts. List sales contracts, filtered by customer, company, enterprise, unit, number or dates.
- `sienge_get_sales_contract`: Get a sales contract. Show one sales contract with its customers, units, payment conditions, brokers and commissions.
- `sienge_list_receivable_bills`: List receivable bills. List the receivable bills (accounts receivable titles) of one customer.
- `sienge_list_receivable_installments`: List receivable installments. List the installments (parcelas) of one receivable bill with due dates and amounts.
- `sienge_list_purchase_orders`: List purchase orders. List purchase orders by order date, status, approval, supplier or building.
- `sienge_get_purchase_order`: Get a purchase order. Show one purchase order: status, supplier, building, totals and payment condition.
- `sienge_list_purchase_invoices`: List purchase invoices. List purchase invoices (notas fiscais de compra) by issue period, company, supplier, document or number.
- `sienge_list_units`: List units. List the real-estate units (imóveis) of the account, ordered by id descending.
- `sienge_get_unit`: Get a unit. Show one unit with its enterprise, areas, address, evaluations and groupings.
- `sienge_list_departments`: List departments. List the departments of the account, optionally filtered by name or active state.

### Changes data (1)

- `sienge_create_customer`: Create a customer. Create a customer: a natural person (personType F, needs cpf and sex) or a legal person (personType J, needs cnpj). POST /customers. The call is never retried: check sienge\_list\_customers before you create the same customer again.

### Your UsefulAPI plan (4)

- `sienge_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sienge_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sienge tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sienge_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sienge (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sienge_cancel_subscription`: Cancel the paid plan. Cancel every paid Sienge subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sienge\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sienge in Claude or ChatGPT?

Find customers added this month. Review the receivable bills of a customer. Read the sales contracts of an enterprise. Track purchase orders that wait for delivery. Create a customer record. See [what you can do](https://usefulapi.io/sienge/#uses) for the details.

### Is this an official Sienge product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sienge. The server calls the Sienge API with your own Sienge access, so it sees only the data that your account can see.

### How do I connect Sienge to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sienge by UsefulAPI** and the URL `https://sienge.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sienge subdomain**, **API user name** and **API user password**. Then turn on **Sienge by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sienge https://sienge.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sienge/#connect).

### How do I connect Sienge to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sienge by UsefulAPI** and the URL `https://sienge.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sienge subdomain**, **API user name** and **API user password**. Then install **Sienge by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sienge MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sienge subdomain**, **API user name** and **API user password**. See [Before you connect](https://usefulapi.io/sienge/#setup) for where to find them.

### Do I put my Sienge key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sienge subdomain**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sienge credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sienge API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sienge.

### Can the AI change my Sienge data?

Yes, if you approve it. 1 of the 17 Sienge tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sienge_usage_status` is free). They do not change the limits of the Sienge API, which still apply. Each subscription covers this Sienge server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sienge_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sienge_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sienge_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sienge tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sienge_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sienge MCP server page](https://usefulapi.io/sienge/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
