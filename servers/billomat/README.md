# Billomat MCP server

> Read Billomat clients, invoices, offers, credit notes, reminders; create clients and draft invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Billomat).

- Server URL: https://billomat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/billomat/

## Connect Billomat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Billomat by UsefulAPI, URL https://billomat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Billomat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbillomat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http billomat https://billomat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install billomat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Billomat by UsefulAPI' https://billomat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add billomat --url https://billomat.usefulapi.io/mcp`, then `codex mcp login billomat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Billomat by UsefulAPI, URL https://billomat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Billomat by UsefulAPI, URL https://billomat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://billomat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billomat id** and **Billomat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The Billomat id is the first part of your Billomat address (`https://**yourcompany**.billomat.net`). Create the key in Billomat → **Einstellungen → Mitarbeiter** → your user (enable API access, then generate the API key). The key acts with that user's rights; a dedicated user makes its activity easy to track. Your key is used only to call the Billomat API on your behalf; it is never shown to anyone.

## Example requests

- Which invoices are overdue right now and for which clients?
- Give me total invoiced revenue per month for this year.
- Which offers are still open and waiting for an answer?
- Create a draft invoice for client Acme Ltd for 5 hours of consulting.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Billomat server only.

## Tools (38)

### Read only (28)

- `billomat_get_current_user`: Get the current user. Show the Billomat user the API key belongs to (name, email, role and rights). Use it to check which rights the key has.
- `billomat_get_company`: Get the own company data. Show the own company data of the Billomat account (name, address, bank details, tax numbers, currency).
- `billomat_list_clients`: List or search clients. List the clients (customers) of the account, filtered by name, number, email, contact person, country, note or tags. Paged.
- `billomat_get_client`: Get a client. Get one client with address, contact person, bank details, payment terms and revenue.
- `billomat_list_articles`: List articles. List the articles (products and services) with prices, units and tax. Paged.
- `billomat_get_article`: Get an article. Get one article with its prices, unit, tax and supplier.
- `billomat_list_suppliers`: List suppliers. List the suppliers of the account, filtered by name, email, contact person, country, note or tags. Paged.
- `billomat_get_supplier`: Get a supplier. Get one supplier with address and bank details.
- `billomat_list_invoices`: List invoices. List invoices (Rechnungen), filtered by client, status (DRAFT, OPEN, PAID, OVERDUE, CANCELED), number, date range, text or tags. Paged; each invoice carries totals and the open amount.
- `billomat_invoice_totals`: Invoice totals by group. Invoice totals grouped by client, status, day, week, month or year (for example group\_by=client,year). Takes the same filters as billomat\_list\_invoices. Read-only.
- `billomat_get_invoice`: Get an invoice. Get one invoice (status, totals, dates, client, payment terms). Its line items come from billomat\_list\_invoice\_items.
- `billomat_list_invoice_items`: List the items of an invoice. List the line items (positions) of one invoice.
- `billomat_list_invoice_payments`: List invoice payments. List the payments that were recorded on invoices (read-only), optionally for one invoice, a date range or payment types.
- `billomat_list_recurring_invoices`: List recurring invoices. List recurring invoices (Abo-Rechnungen): name, cycle (DAILY, WEEKLY, MONTHLY, YEARLY), client and next run. Paged.
- `billomat_list_offers`: List offers. List offers (Angebote), filtered by client, status (DRAFT, OPEN, WON, LOST, CANCELED, CLEARED), number, date range or text. Paged.
- `billomat_get_offer`: Get an offer. Get one offer (status, totals, validity, client).
- `billomat_list_confirmations`: List order confirmations. List order confirmations (Auftragsbestaetigungen), filtered by client, status (DRAFT, COMPLETED, CANCELED, CLEARED), number, date range or text. Paged.
- `billomat_get_confirmation`: Get an order confirmation. Get one order confirmation.
- `billomat_list_delivery_notes`: List delivery notes. List delivery notes (Lieferscheine), filtered by client, status (DRAFT, CREATED), number, date range or text. Paged.
- `billomat_get_delivery_note`: Get a delivery note. Get one delivery note.
- `billomat_list_credit_notes`: List credit notes. List credit notes (Gutschriften), filtered by client, status (DRAFT, OPEN, PAID), date range or text. Paged.
- `billomat_get_credit_note`: Get a credit note. Get one credit note.
- `billomat_list_reminders`: List reminders. List payment reminders (Mahnungen), filtered by client, status (DRAFT, OPEN, OVERDUE, PAID, CANCELED), invoice number, date range or text. Paged.
- `billomat_get_reminder`: Get a reminder. Get one payment reminder.
- `billomat_list_incoming_invoices`: List incoming invoices. List incoming invoices (Eingangsrechnungen, from suppliers), filtered by supplier, status (OPEN, PAID, OVERDUE), number, date range, note or tags. Paged.
- `billomat_get_incoming_invoice`: Get an incoming invoice. Get one incoming invoice with amounts and open amount.
- `billomat_list_taxes`: List tax rates. List the tax rates (Steuersaetze) of the account, with the default one.
- `billomat_list_units`: List units. List the units (Einheiten) used for article and item quantities, optionally filtered by name.

### Changes data (6)

- `billomat_create_client`: Create a client. WRITE: create a new client (customer) in Billomat. Billomat assigns the client number. Nothing is sent to the client. Check billomat\_list\_clients first to avoid duplicates.
- `billomat_update_client`: Update a client. WRITE: change fields of an existing client (only the fields you pass are changed; everything else stays). Read the client first with billomat\_get\_client. Nothing is sent to the client.
- `billomat_create_article`: Create an article. WRITE: create a new article (product or service) with a price. Billomat assigns the article number.
- `billomat_create_draft_invoice`: Create a draft invoice. WRITE: create an invoice as a DRAFT (Entwurf) for a client, with optional line items. The invoice is NOT completed, has no number yet and is NOT sent; review and complete it in Billomat. Nothing is charged.
- `billomat_add_invoice_item`: Add an item to a draft invoice. WRITE: add one line item to an invoice that is still a DRAFT (Billomat refuses it for any other status). Does not complete or send the invoice.
- `billomat_create_draft_offer`: Create a draft offer. WRITE: create an offer (Angebot) as a DRAFT for a client, with optional line items. The offer is NOT completed, has no number yet and is NOT sent; review and complete it in Billomat.

### Your UsefulAPI plan (4)

- `billomat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `billomat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Billomat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `billomat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Billomat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `billomat_cancel_subscription`: Cancel the paid plan. Cancel every paid Billomat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run billomat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Billomat in Claude or ChatGPT?

Find overdue or open invoices and the clients behind them. Total your invoiced revenue by month or client. Check which offers are still open. Review supplier invoices you still have to pay. Add a client, then prepare a draft invoice or offer. See [what you can do](https://usefulapi.io/billomat/#uses) for the details.

### Is this an official Billomat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Billomat. The server calls the Billomat API with your own Billomat access, so it sees only the data that your account can see.

### How do I connect Billomat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Billomat by UsefulAPI** and the URL `https://billomat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Billomat id** and **Billomat API key**. Then turn on **Billomat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http billomat https://billomat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/billomat/#connect).

### How do I connect Billomat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Billomat by UsefulAPI** and the URL `https://billomat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Billomat id** and **Billomat API key**. Then install **Billomat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Billomat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Billomat id** and **Billomat API key**. See [Before you connect](https://usefulapi.io/billomat/#setup) for where to find them.

### Do I put my Billomat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billomat id** and **Billomat API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Billomat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Billomat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Billomat.

### Can the AI change my Billomat data?

Yes, if you approve it. 6 of the 34 Billomat tools can create or change data. The other 28 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`billomat_usage_status` is free). They do not change the limits of the Billomat API, which still apply. Each subscription covers this Billomat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `billomat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `billomat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `billomat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Billomat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `billomat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Billomat MCP server page](https://usefulapi.io/billomat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
