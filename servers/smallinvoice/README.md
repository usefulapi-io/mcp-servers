# smallinvoice MCP server

> Read smallinvoice contacts, invoices, offers, projects and hours; create contacts and invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by smallinvoice).

- Server URL: https://smallinvoice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smallinvoice/

## Connect smallinvoice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name smallinvoice by UsefulAPI, URL https://smallinvoice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=smallinvoice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmallinvoice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smallinvoice https://smallinvoice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smallinvoice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'smallinvoice by UsefulAPI' https://smallinvoice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smallinvoice --url https://smallinvoice.usefulapi.io/mcp`, then `codex mcp login smallinvoice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name smallinvoice by UsefulAPI, URL https://smallinvoice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name smallinvoice by UsefulAPI, URL https://smallinvoice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smallinvoice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the client yourself in smallinvoice: **Home → Users → API V2**, new client, grant type **Client credentials**, and tick the scopes you want to give the assistant (contact, invoice, offer, order confirmation, delivery note, catalog, configuration, project, working hours, effort, activity, cost unit). Create a client just for this connection, so you can delete it there at any time. The secret is used only to get smallinvoice access tokens and call the API on your behalf; it is never shown to anyone. Documents and contacts contain your customers' personal data.

## Example requests

- Which invoices are still open, and who owes me the most?
- Show all invoices for the contact ACME GmbH from this year.
- How many hours did we book on each project last month?
- Create a new contact for Muster AG in Bern and draft an invoice for 3 hours of consulting at CHF 150.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this smallinvoice server only.

## Tools (31)

### Read only (25)

- `smallinvoice_get_owner`: Get the account owner. The smallinvoice account the API client belongs to (the owner's id and details). A cheap check that the connection works.
- `smallinvoice_list_contacts`: List contacts. List contacts (customers and suppliers): name, type (company or person), relation, e-mail, currency. Add with=main\_address for the address. Needs the "contact" scope. GET /contacts. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_contact`: Get a contact. One contact by id, with its fields. Add with=main\_address for the main address. Needs the "contact" scope.
- `smallinvoice_list_contact_addresses`: List a contact's addresses. All addresses of one contact. Needs the "contact" scope.
- `smallinvoice_list_contact_people`: List a contact's people. The contact persons of one company contact. Needs the "contact" scope.
- `smallinvoice_list_contact_groups`: List contact groups. List the contact groups. Needs the "contact" scope. GET /contacts/configuration/groups. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_invoices`: List invoices. List invoices: number, contact, dates, total, currency, status. Filter by contact\_id or a JSON filter. Needs the "invoice" scope. GET /receivables/invoices. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_invoice`: Get an invoice. One invoice by id with its positions, totals and status. Needs the "invoice" scope.
- `smallinvoice_list_invoice_payments`: List payments of an invoice. The payments recorded on one invoice. Needs the "invoice" scope.
- `smallinvoice_list_offers`: List offers. List offers (quotes). Filter by contact\_id or a JSON filter. Needs the "offer" scope. GET /receivables/offers. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_offer`: Get an offer. One offer (quote) by id with its positions and totals. Needs the "offer" scope.
- `smallinvoice_list_order_confirmations`: List order confirmations. List order confirmations. Filter by contact\_id or a JSON filter. Needs the "order\_confirmation" scope. GET /receivables/order-confirmations. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_order_confirmation`: Get an order confirmation. One order confirmation by id. Needs the "order\_confirmation" scope.
- `smallinvoice_list_delivery_notes`: List delivery notes. List delivery notes. Filter by contact\_id or a JSON filter. Needs the "delivery\_note" scope. GET /receivables/delivery-notes. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_delivery_note`: Get a delivery note. One delivery note by id. Needs the "delivery\_note" scope.
- `smallinvoice_list_products`: List catalog products. List the catalog's products (articles). Needs the "catalog" scope. GET /catalog/products. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_services`: List catalog services. List the catalog's services. Needs the "catalog" scope. GET /catalog/services. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_units`: List units. List the units (piece, hour, ...) with their ids, which an invoice position's unit\_id refers to. Needs the "configuration" scope. GET /catalog/configuration/units. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_bank_accounts`: List bank accounts. List the account's bank accounts (as printed on documents). Needs the "configuration" scope. GET /configuration/bank-accounts. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_projects`: List projects. List projects. Needs the "project" scope. GET /reporting/projects. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_get_project`: Get a project. One project by id. Needs the "project" scope.
- `smallinvoice_list_working_hours`: List working hours. List recorded working hours (time tracking entries). Needs the "working\_hours" scope. GET /reporting/working-hours. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_efforts`: List efforts. List efforts (expenses and services recorded against projects). Needs the "effort" scope. GET /reporting/efforts. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_activities`: List activities. List activities (the kinds of work that hours are booked on). Needs the "activity" scope. GET /reporting/activities. Returns count, total, next\_offset (pass it as offset for the next page) and the items.
- `smallinvoice_list_cost_units`: List cost units. List cost units. Needs the "cost\_unit" scope. GET /reporting/cost-units. Returns count, total, next\_offset (pass it as offset for the next page) and the items.

### Changes data (2)

- `smallinvoice_create_contact`: Create a contact. WRITE: creates a new company contact (customer) in smallinvoice, with its main address. Needs the "contact" scope. POST /contacts. Nothing is sent to anyone. Private persons are not supported here (smallinvoice needs more fields for them): create those in smallinvoice. Check smallinvoice\_list\_contacts first so you do not create a duplicate.
- `smallinvoice_create_invoice`: Create an invoice. WRITE: creates a new invoice for a contact. Needs the "invoice" scope. POST /receivables/invoices. It is only created: it is NOT sent by e-mail or post and its status is not changed; the user reviews it in smallinvoice. Not idempotent: calling it twice creates two invoices. Use smallinvoice\_list\_contacts / smallinvoice\_list\_units first for the ids.

### Your UsefulAPI plan (4)

- `smallinvoice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smallinvoice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the smallinvoice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smallinvoice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for smallinvoice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smallinvoice_cancel_subscription`: Cancel the paid plan. Cancel every paid smallinvoice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smallinvoice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with smallinvoice in Claude or ChatGPT?

Check the invoices of a customer. Review offers and order confirmations. Find a customer or supplier. Review hours and efforts per project. Add a customer company. Create an invoice for a customer. See [what you can do](https://usefulapi.io/smallinvoice/#uses) for the details.

### Is this an official smallinvoice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by smallinvoice. The server calls the smallinvoice API with your own smallinvoice access, so it sees only the data that your account can see.

### How do I connect smallinvoice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **smallinvoice by UsefulAPI** and the URL `https://smallinvoice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **smallinvoice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smallinvoice https://smallinvoice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smallinvoice/#connect).

### How do I connect smallinvoice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **smallinvoice by UsefulAPI** and the URL `https://smallinvoice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **smallinvoice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted smallinvoice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/smallinvoice/#setup) for where to find them.

### Do I put my smallinvoice key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my smallinvoice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the smallinvoice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in smallinvoice.

### Can the AI change my smallinvoice data?

Yes, if you approve it. 2 of the 27 smallinvoice tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smallinvoice_usage_status` is free). They do not change the limits of the smallinvoice API, which still apply. Each subscription covers this smallinvoice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smallinvoice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smallinvoice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smallinvoice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a smallinvoice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smallinvoice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [smallinvoice MCP server page](https://usefulapi.io/smallinvoice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
