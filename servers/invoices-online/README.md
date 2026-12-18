# Invoices Online MCP server

> Read clients, balances, invoices and jobcard status; create clients in Invoices Online. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Invoices Online).

- Server URL: https://invoices-online.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/invoices-online/

## Connect Invoices Online to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Invoices Online by UsefulAPI, URL https://invoices-online.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Invoices%20Online%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finvoices-online.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http invoices-online https://invoices-online.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install invoices-online@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Invoices Online by UsefulAPI' https://invoices-online.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add invoices-online --url https://invoices-online.usefulapi.io/mcp`, then `codex mcp login invoices-online`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Invoices Online by UsefulAPI, URL https://invoices-online.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Invoices Online by UsefulAPI, URL https://invoices-online.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://invoices-online.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoices Online API username** and **Invoices Online API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in Invoices Online under **Settings → API Access** (invoicing mode). Copy both values exactly as shown. They are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- List our clients whose balance is above zero.
- Show the invoices and payments for client 12 in March 2026.
- Which jobcards are still open, and what is the status of jobcard 245?
- Add a new client called Harbour Foods with the email accounts@harbourfoods.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Invoices Online server only.

## Tools (17)

### Read only (12)

- `invoicesonline_get_business`: Get business. Get the id and name of the Invoices Online business this API login belongs to. Read only. Endpoint: getBusinessName.php.
- `invoicesonline_list_clients`: List clients. List every client of the business: name, contact, email, VAT number, addresses, active flag, balance and opening balance. Read only. Endpoint: getClients\_JSON.php.
- `invoicesonline_get_client`: Get a client. Get one client by client\_id: contact details, active flag, current balance and opening balance. Read only. Endpoint: getClientDetails\_JSON.php.
- `invoicesonline_find_client_id`: Find a client id. Look up the client\_id from the invoice name, email and branch name. Read only. Endpoint: GetClientID.php. Returns the id, or the vendor's error text when no client matches.
- `invoicesonline_get_client_history`: Get client history. List a client's invoices, credit notes, pro-forma invoices, payments and payouts with totals and line items, plus the current and opening balance. Read only. Endpoint: getClientHistory\_JSON.php.
- `invoicesonline_list_client_documents`: List client documents. List one client's documents of one type (invoices, quotes, credit notes, jobcards, and so on). Read only. Endpoint: getDocumentsByType\_JSON.php.
- `invoicesonline_list_suppliers`: List suppliers. List every supplier of the business with contact details, active flag, balance and opening balance. Read only. Endpoint: getSuppliers\_JSON.php.
- `invoicesonline_get_supplier`: Get a supplier. Get one supplier by supplier\_id: contact details, active flag, balance and opening balance. Read only. Endpoint: getSupplierDetails\_JSON.php.
- `invoicesonline_list_inventory_items`: List inventory items. List the inventory and stock items keyed by product code. Read only. Endpoint: InventoryItems.php.
- `invoicesonline_list_inventory_categories`: List inventory categories. List the inventory categories keyed by category id. Read only. Endpoint: InventoryCategories.php.
- `invoicesonline_get_document_status_ids`: List document status ids. List the status ids and their names for one document type. Read only. Endpoint: getDocumentStatusIDs.php.
- `invoicesonline_get_document_status`: Get a jobcard status. Get the current status name and status id of one jobcard by its number. Read only. Endpoint: getDocumentStatus.php. Only jobcard is supported.

### Changes data (1)

- `invoicesonline_create_client`: Create a client. Create a client in the business. Writes data. Only the invoice name and email are required. If the API finds a matching client, it returns that client's id and creates no duplicate. Endpoint: NewClient.php. Sends no email.

### Your UsefulAPI plan (4)

- `invoicesonline_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `invoicesonline_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Invoices Online tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `invoicesonline_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Invoices Online (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `invoicesonline_cancel_subscription`: Cancel the paid plan. Cancel every paid Invoices Online subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run invoicesonline\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Invoices Online in Claude or ChatGPT?

Check client balances. Review a client's invoices and payments. Track jobcard status. Look up suppliers and inventory. Add a new client. See [what you can do](https://usefulapi.io/invoices-online/#uses) for the details.

### Is this an official Invoices Online product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Invoices Online. The server calls the Invoices Online API with your own Invoices Online access, so it sees only the data that your account can see.

### How do I connect Invoices Online to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Invoices Online by UsefulAPI** and the URL `https://invoices-online.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Invoices Online API username** and **Invoices Online API password**. Then turn on **Invoices Online by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http invoices-online https://invoices-online.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/invoices-online/#connect).

### How do I connect Invoices Online to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Invoices Online by UsefulAPI** and the URL `https://invoices-online.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Invoices Online API username** and **Invoices Online API password**. Then install **Invoices Online by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Invoices Online MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Invoices Online API username** and **Invoices Online API password**. See [Before you connect](https://usefulapi.io/invoices-online/#setup) for where to find them.

### Do I put my Invoices Online key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoices Online API username** and **Invoices Online API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Invoices Online credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Invoices Online API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Invoices Online.

### Can the AI change my Invoices Online data?

Yes, if you approve it. 1 of the 13 Invoices Online tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`invoicesonline_usage_status` is free). They do not change the limits of the Invoices Online API, which still apply. Each subscription covers this Invoices Online server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `invoicesonline_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `invoicesonline_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `invoicesonline_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Invoices Online tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `invoicesonline_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Invoices Online MCP server page](https://usefulapi.io/invoices-online/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
