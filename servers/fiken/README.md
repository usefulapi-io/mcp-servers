# Fiken MCP server

> Read invoices, bills, contacts, ledger and bank balances; create drafts and contacts in Fiken. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fiken).

- Server URL: https://fiken.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fiken/

## Connect Fiken to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fiken by UsefulAPI, URL https://fiken.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fiken%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffiken.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fiken https://fiken.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fiken@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fiken by UsefulAPI' https://fiken.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fiken --url https://fiken.usefulapi.io/mcp`, then `codex mcp login fiken`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fiken by UsefulAPI, URL https://fiken.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fiken by UsefulAPI, URL https://fiken.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fiken.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Fiken account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your companies, contacts, invoices, purchases, sales, products, ledger and bank balances. It can create contacts, products, invoice drafts and purchase and sale drafts (saved unpaid), and, only when you ask, book a purchase or sale, issue an invoice from a draft and send an invoice to a customer (these cannot be undone here). It never deletes anything. The company needs Fiken's API module (99 kr per month, ordered in Fiken under Innstillinger). You can revoke access any time in Fiken: Rediger konto, Sikkerhet, Apper du har gitt tilgang til.

## Example requests

- Which invoices are past due and not yet paid?
- Which supplier bills are still unpaid?
- What are my bank balances today?
- Create an invoice draft for a customer with these lines.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fiken server only.

## Tools (39)

### Read only (26)

- `fiken_get_user`: Get the signed-in user. The Fiken user this connection acts as (name and email). A cheap check that the sign-in works.
- `fiken_list_companies`: List companies. The Fiken companies this connection can access, with their slug (needed as companySlug in every other tool), organization number and VAT type. Companies created after you approved access must be added under Fiken \> Rediger konto \> Sikkerhet \> Apper du har gitt tilgang til.
- `fiken_get_company`: Get a company. One company: name, organization number, VAT type, address, accounting start date and whether the API module is active.
- `fiken_list_accounts`: List chart-of-accounts accounts. The bookkeeping accounts (kontoplan) of the current year. Filter with range, e.g. "3000-3999, 1920".
- `fiken_get_account_balances`: Get account balances on a date. Closing balance of every bookkeeping account on a date (amounts in cents).
- `fiken_list_bank_accounts`: List bank accounts. The company's bank accounts as registered in Fiken.
- `fiken_get_bank_balances`: Get bank balances. Bank account balances, optionally on a given date (amounts in cents).
- `fiken_list_contacts`: List contacts (customers and suppliers). Customers and suppliers. Filter by name, organization number, email, customer/supplier flag or modification date. contactId in the result is the id other tools take as customerId/contactId.
- `fiken_get_contact`: Get a contact. One customer or supplier with address, contact persons, notes and account codes.
- `fiken_list_invoices`: List issued invoices. Issued (final) invoices with sale lines, amounts in cents and settled status. Filter by issue date, due date, customer and whether settled.
- `fiken_get_invoice`: Get an invoice. One issued invoice with lines, customer, amounts in cents, settled status and payment/credit-note links.
- `fiken_list_invoice_drafts`: List invoice drafts. Drafts of invoices, offers, order confirmations and credit notes that are not issued yet (a draft has a draftId, an invoice has an invoiceId).
- `fiken_list_credit_notes`: List credit notes. Issued credit notes.
- `fiken_list_offers`: List offers. Issued offers (tilbud).
- `fiken_list_order_confirmations`: List order confirmations. Issued order confirmations.
- `fiken_list_products`: List products. The product register with unit price in cents, income account and VAT type. productId is what an invoice-draft line takes.
- `fiken_get_product`: Get a product. One product.
- `fiken_list_sales`: List sales. Sales registered without an invoice (cash, card, Vipps and other direct sales), with amounts in cents.
- `fiken_get_sale`: Get a sale. One sale with lines, payments and settlement status.
- `fiken_list_purchases`: List purchases (supplier bills and expenses). Purchases and supplier bills with amounts in cents and paid status.
- `fiken_get_purchase`: Get a purchase. One purchase with lines, payments and attachments list.
- `fiken_list_journal_entries`: List journal entries. General-ledger journal entries (bilag) with their postings.
- `fiken_list_transactions`: List transactions. Ledger transactions (one per bookkeeping event) with their entries.
- `fiken_list_projects`: List projects. Projects with number, name and completion status.
- `fiken_list_time_entries`: List time entries. Registered hours (Fiken Timeføring).
- `fiken_list_inbox_documents`: List inbox documents. Documents waiting in the company's inbox (receipts and bills uploaded for bookkeeping).

### Changes data (9)

- `fiken_create_contact`: Create a contact. Create a customer and/or supplier contact. Set customer=true to invoice it later. The new contactId comes back in `id`.
- `fiken_create_product`: Create a product. Add a product or service to the product register, for use on invoice lines. incomeAccount is a revenue account such as 3000 (see fiken\_list\_accounts).
- `fiken_create_invoice_draft`: Create an invoice draft. Create a DRAFT of an invoice, offer or order confirmation. A draft is not issued, not booked and not sent; it can be edited or deleted in Fiken. The draft's id comes back in `id`. To issue it use fiken\_issue\_invoice\_from\_draft (type invoice only). Amounts are integers in cents.
- `fiken_issue_invoice_from_draft`: Issue an invoice from a draft (IRREVERSIBLE). IRREVERSIBLE. Turns an invoice draft into a real invoice: it gets the next invoice number and is booked in the ledger (accounts receivable and revenue, VAT). An issued invoice cannot be deleted, only corrected with a credit note. It is NOT sent to the customer: use fiken\_send\_invoice for that. Only call this when the user has clearly asked to issue this exact draft.
- `fiken_send_invoice`: Send an invoice to the customer (IRREVERSIBLE). IRREVERSIBLE. Delivers an issued invoice to the customer by email, EHF, eFaktura, SMS or physical letter (a letter costs extra and goes to Norwegian addresses only). A sent message cannot be recalled and Fiken records the invoice as sent. Only call this when the user has clearly asked to send this exact invoice to this recipient. method lists delivery channels in priority order; Fiken uses the first one that works.
- `fiken_create_purchase_draft`: Create a purchase draft. WRITE: Create a DRAFT purchase (supplier bill or cash purchase). It is saved UNPAID, because this server registers no payments. The draft is not booked; fiken\_create\_purchase books it. The draft id comes back in `id`. Ask the user before creating or booking.
- `fiken_create_purchase`: Book a purchase draft. WRITE: Book a purchase draft as a purchase in the ledger (supplier debt and expense, with VAT). Ask the user before booking. This server cannot delete a booked purchase; Fiken can. The new purchase id comes back in `id`.
- `fiken_create_sale_draft`: Create a sale draft. WRITE: Create a DRAFT sale without an invoice. It is saved UNPAID, because this server registers no payments. The draft is not booked; fiken\_create\_sale books it. The draft id comes back in `id`. Ask the user before creating or booking.
- `fiken_create_sale`: Book a sale draft. WRITE: Book a sale draft as a sale in the ledger (revenue, with VAT). Ask the user before booking. This server cannot delete a booked sale; Fiken can. The new sale id comes back in `id`.

### Your UsefulAPI plan (4)

- `fiken_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fiken_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fiken tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fiken_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fiken (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fiken_cancel_subscription`: Cancel the paid plan. Cancel every paid Fiken subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fiken\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fiken in Claude or ChatGPT?

Find overdue customer invoices. Review unpaid supplier bills. Check bank and account balances on a date. Look up a customer and the sales history. Prepare an invoice draft for a customer. Add a new customer and a product. See [what you can do](https://usefulapi.io/fiken/#uses) for the details.

### Is this an official Fiken product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fiken. The server calls the Fiken API with your own Fiken access, so it sees only the data that your account can see.

### How do I connect Fiken to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fiken by UsefulAPI** and the URL `https://fiken.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Fiken** login page: sign in and approve the access. Then turn on **Fiken by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fiken https://fiken.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fiken/#connect).

### How do I connect Fiken to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fiken by UsefulAPI** and the URL `https://fiken.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Fiken** login page: sign in and approve the access. Then install **Fiken by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fiken MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Fiken account. You sign in to Fiken and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Fiken account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fiken credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fiken API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Fiken at any time.

### Can the AI change my Fiken data?

Yes, if you approve it. 9 of the 35 Fiken tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fiken_usage_status` is free). They do not change the limits of the Fiken API, which still apply. Each subscription covers this Fiken server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fiken_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fiken_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fiken_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fiken tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fiken_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fiken MCP server page](https://usefulapi.io/fiken/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
