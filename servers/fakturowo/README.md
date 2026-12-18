# Fakturowo MCP server

> Read invoices, clients and products in Fakturowo; create documents and update payment status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fakturowo).

- Server URL: https://fakturowo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fakturowo/

## Connect Fakturowo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fakturowo by UsefulAPI, URL https://fakturowo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fakturowo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffakturowo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fakturowo https://fakturowo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fakturowo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fakturowo by UsefulAPI' https://fakturowo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fakturowo --url https://fakturowo.usefulapi.io/mcp`, then `codex mcp login fakturowo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fakturowo by UsefulAPI, URL https://fakturowo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fakturowo by UsefulAPI, URL https://fakturowo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fakturowo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fakturowo API key (api_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Fakturowo → **Konto** (generate the key there). Fakturowo says the API URL can differ per account: if the URL shown in Konto is not `https://www.fakturowo.pl/api`, copy it into the second field. The API is a paid add-on of your Fakturowo account (one-off activation, Konto → Abonament). The key is used only to call the Fakturowo API on your behalf; it is never shown to anyone.

## Example requests

- List my unpaid invoices from this month.
- Show invoice 818950 with all its line items.
- Issue a VAT invoice to Jan Kowalski for 3 hours of consulting at 200 PLN net, 23% VAT.
- Mark invoice 818950 as paid.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Fakturowo server only.

## Tools (13)

### Read only (7)

- `fakturowo_list_documents`: List documents. List invoices and other documents on the account, 100 per page: id (api\_numer), type, number, issue and sale date, currency, net/VAT/gross value, seller and buyer, payment status, due date and KSeF number. Filter by document type or by seller/buyer tax number. Values are the vendor's own (dates DD-MM-YYYY; dokument\_rodzaj is the type code with a readable name for common types). Fakturowo api\_zadanie=3.
- `fakturowo_get_document`: Get document. One document by its id (api\_numer, from fakturowo\_list\_documents or the id returned when it was created): the header fields and every line item (name, unit, quantity, net/gross price, discount, VAT rate and amount, gross value). Fakturowo api\_zadanie=3 with api\_numer.
- `fakturowo_get_next_document_number`: Get next document number. The running number Fakturowo will give the next document of a type (the sequence counter saved on the account). Nothing is created. Fakturowo api\_zadanie=8.
- `fakturowo_list_clients`: List clients. List the saved clients (contractors), 100 per page: id (api\_numer), name, address, tax number, contact details, account number and notes. PESEL and ID-card numbers are never returned. Fakturowo api\_zadanie=4.
- `fakturowo_get_client`: Get client. One saved client by id (api\_numer, from fakturowo\_list\_clients). PESEL and ID-card numbers are never returned. Fakturowo api\_zadanie=4 with api\_numer.
- `fakturowo_list_products`: List products. List the saved products and services (the catalogue used on documents), 100 per page: id (api\_numer), name, unit, VAT rate, net price, gross value, currency, comment, GTU code and discount. Fakturowo api\_zadanie=6.
- `fakturowo_get_product`: Get product. One saved product by id (api\_numer, from fakturowo\_list\_products). Fakturowo api\_zadanie=6 with api\_numer.

### Changes data (2)

- `fakturowo_create_document`: Create document. WRITE: issue a new document (invoice, proforma, receipt...) on the account. It is saved immediately and takes the next number in its sequence; this tool cannot delete it again, and calling it twice issues two documents. Issue documents one at a time and wait for each reply: Fakturowo says overlapping saves can get the same number when the account's numbering check is off. Needs a buyer and at least one line item; the seller defaults to what the account has saved only if Fakturowo allows that, otherwise pass seller. Returns the new document's id (api\_numer); with public\_links true also a public PDF and preview link (anyone with the link can open the document). Fakturowo api\_zadanie=1.
- `fakturowo_set_document_payment_status`: Set document payment status. WRITE: change the payment status of an existing document (unpaid, paid, partially\_paid) and optionally the amount already paid. Only those fields are sent; Fakturowo edits the document in place. Fakturowo api\_zadanie=1 with api\_numer.

### Your UsefulAPI plan (4)

- `fakturowo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fakturowo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fakturowo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fakturowo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fakturowo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fakturowo_cancel_subscription`: Cancel the paid plan. Cancel every paid Fakturowo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fakturowo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fakturowo in Claude or ChatGPT?

Review invoices and their line items. Look up saved clients and products. Issue a document with the details you provide. Record an invoice payment status. See [what you can do](https://usefulapi.io/fakturowo/#uses) for the details.

### Is this an official Fakturowo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fakturowo. The server calls the Fakturowo API with your own Fakturowo access, so it sees only the data that your account can see.

### How do I connect Fakturowo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fakturowo by UsefulAPI** and the URL `https://fakturowo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fakturowo API key (api_id)**. Then turn on **Fakturowo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fakturowo https://fakturowo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fakturowo/#connect).

### How do I connect Fakturowo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fakturowo by UsefulAPI** and the URL `https://fakturowo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fakturowo API key (api_id)**. Then install **Fakturowo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fakturowo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fakturowo API key (api_id)**. See [Before you connect](https://usefulapi.io/fakturowo/#setup) for where to find it.

### Do I put my Fakturowo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fakturowo API key (api_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fakturowo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fakturowo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fakturowo.

### Can the AI change my Fakturowo data?

Yes, if you approve it. 2 of the 9 Fakturowo tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fakturowo_usage_status` is free). They do not change the limits of the Fakturowo API, which still apply. Each subscription covers this Fakturowo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fakturowo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fakturowo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fakturowo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fakturowo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fakturowo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fakturowo MCP server page](https://usefulapi.io/fakturowo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
