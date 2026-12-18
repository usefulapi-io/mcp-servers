# inFakt MCP server

> Read invoices, clients and products; create clients and products, mark invoices paid in inFakt. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by inFakt).

- Server URL: https://infakt.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/infakt/

## Connect inFakt to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name inFakt by UsefulAPI, URL https://infakt.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=inFakt%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finfakt.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http infakt https://infakt.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install infakt@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'inFakt by UsefulAPI' https://infakt.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add infakt --url https://infakt.usefulapi.io/mcp`, then `codex mcp login infakt`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name inFakt by UsefulAPI, URL https://infakt.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name inFakt by UsefulAPI, URL https://infakt.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://infakt.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **inFakt API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in inFakt under **Settings → Other options → API**. Give it at least one read scope: account read for account details, invoices read for clients, products and invoices. Creating clients and products and marking invoices paid need invoices write. Your key is used only to call the inFakt API on your behalf; it is never shown to anyone.

## Example requests

- List my 10 most recent invoices with their number, date and gross amount.
- Show me the unpaid invoices from November and their invoice dates.
- Find the client with NIP 5260250274 and show their details.
- Create a client in Warsaw for Example Sp. z o.o. and tell me its id.
- What number will the next VAT invoice get?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this inFakt server only.

## Tools (17)

### Read only (10)

- `infakt_get_account_details`: Get account details. Get the inFakt account behind the API key: company, owner, current plan, document limits and accounting settings. Needs the account read scope.
- `infakt_list_bank_accounts`: List bank accounts. List the seller's bank accounts printed on invoices (GET /bank\_accounts.json). Needs the invoices read scope.
- `infakt_list_vat_rates`: List VAT rates. List the VAT rate symbols that products and invoice lines accept (GET /vat\_rates.json). Use a symbol from here as `tax_symbol` when creating a product.
- `infakt_list_clients`: List clients. List the buyers (clients) on the account, with optional filters on company name, NIP (tax id) and e-mail (GET /clients.json). Needs the invoices read scope.
- `infakt_get_client`: Get client. Get one client by its numeric id or uuid (GET /clients/{id}.json). Needs the invoices read scope.
- `infakt_list_products`: List products. List the products and services that invoice lines can reuse, with optional filters on name and PKWiU code (GET /products.json). Needs the invoices read scope.
- `infakt_get_product`: Get product. Get one product by its numeric id or uuid (GET /products/{id}.json). Needs the invoices read scope.
- `infakt_list_invoices`: List invoices. List sales VAT invoices with optional filters: number, status, kind, client NIP, invoice date range, or only unpaid ones (GET /invoices.json). Corrections are not included; they have their own list. Needs the invoices read scope.
- `infakt_get_invoice`: Get invoice. Get one sales VAT invoice by its numeric id or uuid, with its lines, client and totals (GET /invoices/{id}.json). Corrections are not returned here. Needs the invoices read scope.
- `infakt_get_next_invoice_number`: Get next invoice number. Get the number the next invoice of a kind will receive (GET /invoices/next\_number.json). Read only: it does not reserve the number. Needs the invoices read scope.

### Changes data (3)

- `infakt_create_client`: Create client. Create one client (buyer) on the account (POST /clients.json). Needs the invoices write scope. Only the city is required by the API here; the API checks the rest and rejects bad data. Plan limits can refuse it (HTTP 403).
- `infakt_create_product`: Create product. Create one product or service (POST /products.json). Needs the invoices write scope. The API does not compute prices: unsent prices are saved as 0. Amounts are integers in grosze (12300 = 123,00 PLN). Names must be unique.
- `infakt_mark_invoice_paid`: Mark invoice as paid. Mark one sales VAT invoice as paid (POST /invoices/{id}/paid.json). Sets the paid date you give (yyyy-mm-dd). Needs the invoices write scope. A closed accounting period returns HTTP 422; this tool does not confirm corrections.

### Your UsefulAPI plan (4)

- `infakt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `infakt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the inFakt tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `infakt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for inFakt (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `infakt_cancel_subscription`: Cancel the paid plan. Cancel every paid inFakt subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run infakt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with inFakt in Claude or ChatGPT?

Review unpaid invoices from one month. Find a client by tax number. Check the next invoice number before issuing. Add a client and a product. Mark an invoice paid on its payment date. See [what you can do](https://usefulapi.io/infakt/#uses) for the details.

### Is this an official inFakt product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by inFakt. The server calls the inFakt API with your own inFakt access, so it sees only the data that your account can see.

### How do I connect inFakt to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **inFakt by UsefulAPI** and the URL `https://infakt.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **inFakt API key** and **Environment**. Then turn on **inFakt by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http infakt https://infakt.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/infakt/#connect).

### How do I connect inFakt to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **inFakt by UsefulAPI** and the URL `https://infakt.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **inFakt API key** and **Environment**. Then install **inFakt by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted inFakt MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **inFakt API key** and **Environment**. See [Before you connect](https://usefulapi.io/infakt/#setup) for where to find them.

### Do I put my inFakt key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **inFakt API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my inFakt credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the inFakt API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in inFakt.

### Can the AI change my inFakt data?

Yes, if you approve it. 3 of the 13 inFakt tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`infakt_usage_status` is free). They do not change the limits of the inFakt API, which still apply. Each subscription covers this inFakt server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `infakt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `infakt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `infakt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a inFakt tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `infakt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [inFakt MCP server page](https://usefulapi.io/infakt/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
