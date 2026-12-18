# Billy MCP server

> Read Billy invoices, bills, contacts, products and postings; create contacts and draft invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Billy).

- Server URL: https://billy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/billy/

## Connect Billy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Billy by UsefulAPI, URL https://billy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Billy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbilly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http billy https://billy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install billy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Billy by UsefulAPI' https://billy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add billy --url https://billy.usefulapi.io/mcp`, then `codex mcp login billy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Billy by UsefulAPI, URL https://billy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Billy by UsefulAPI, URL https://billy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://billy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billy access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Billy ([mit.billy.dk](https://mit.billy.dk)) under **Settings → Access tokens** → Create access token, then copy it with the magnifier icon. A token belongs to one company; connect once per company. Your token is used only to call the Billy API on your behalf and can be deleted in Billy at any time.

## Example requests

- Which customer invoices are still unpaid and past their due date?
- What did we invoice in total last month?
- Show me all supplier bills from this quarter that are still waiting for approval.
- Create a new customer called Acme Ltd with the email billing@acme-example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Billy server only.

## Tools (19)

### Read only (13)

- `billy_get_organization`: Get the company. The Billy company the access token belongs to: id, name, address, registration (CVR) number, base currency, VAT settings, fiscal year, default payment terms, invoice numbering, default accounts. Good first call.
- `billy_list_contacts`: List contacts. List customers and suppliers: name, type, address, CVR/registration number, EAN, payment terms, customer/supplier flags. The API has no documented search filter, so `search` is applied to the returned page only (case-insensitive on name, contact number and registration number); page on with next\_page to look further. Paged.
- `billy_get_contact`: Get a contact. One contact by id, with its contact persons (names and e-mail addresses).
- `billy_list_invoices`: List invoices. List sales invoices and credit notes (newest first by default): number, date, due date, state (draft/approved/voided), amount, tax, balance, isPaid, contactId, currency. Filter by state, customer, number, date, period, paid status or free text. Paged.
- `billy_get_invoice`: Get an invoice. One invoice by id with its lines (product, description, quantity, unit price, amount, tax) and its payment associations.
- `billy_list_bills`: List bills (supplier invoices). List bills (purchase invoices from suppliers): supplier, dates, state (draft/approved/voided), amount, balance, isPaid, supplier invoice number. Filter by state, supplier, dates or paid status. Paged.
- `billy_get_bill`: Get a bill. One supplier bill by id with its lines.
- `billy_list_products`: List products. List products and services usable as invoice lines: name, product number, description, sales account, archived flag. The API has no documented search filter, so `search` is applied to the returned page only (name, productNo). Paged.
- `billy_get_product`: Get a product. One product by id with its unit prices per currency.
- `billy_list_accounts`: List accounts (chart of accounts). The chart of accounts: account number, name, group, nature, VAT rate, bank-account flag and bank details (IBAN, bank name) of bank accounts. With is\_bank\_account=true this lists the bank accounts whose ids billy\_list\_bank\_lines needs. Paged.
- `billy_list_tax_rates`: List tax (VAT) rates. The company's VAT rates: name, rate (as a fraction, 0.25 = 25 percent), whether it applies to sales or purchases, active flag. Paged.
- `billy_list_bank_lines`: List bank lines. List the bank-statement lines of ONE bank account (read only; nothing is matched or reconciled): date, description, amount, side (debit/credit), reconciled flag, receipt state. Get the account id from billy\_list\_accounts with is\_bank\_account=true. Paged.
- `billy_list_postings`: List ledger postings. List ledger postings (the bookkeeping entries): date, text, account, amount, side (debit/credit), currency, voided flag. Filter by account, date or period. Read only. Paged.

### Changes data (2)

- `billy_create_contact`: Create a contact. WRITE: create ONE new contact (customer and/or supplier) in the company's Billy account. It does not check for duplicates (call billy\_list\_contacts first) and nothing is sent to the contact. Not idempotent: a repeat call creates a second contact.
- `billy_create_draft_invoice`: Create a draft invoice. WRITE: create ONE invoice in the DRAFT state for an existing contact. The invoice is NOT approved, booked, numbered into the ledger or sent: the user reviews it in Billy and approves and sends it there. The invoice number is assigned by Billy. No payment is created. Not idempotent: a repeat call creates a second draft. POST /invoices with state=draft.

### Your UsefulAPI plan (4)

- `billy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `billy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Billy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `billy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Billy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `billy_cancel_subscription`: Cancel the paid plan. Cancel every paid Billy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run billy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Billy in Claude or ChatGPT?

Find unpaid invoices past their due date. Total what you invoiced in a period. Review supplier bills waiting for approval. Check bank lines and ledger postings. Add a customer and a draft invoice. See [what you can do](https://usefulapi.io/billy/#uses) for the details.

### Is this an official Billy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Billy. The server calls the Billy API with your own Billy access, so it sees only the data that your account can see.

### How do I connect Billy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Billy by UsefulAPI** and the URL `https://billy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Billy access token**. Then turn on **Billy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http billy https://billy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/billy/#connect).

### How do I connect Billy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Billy by UsefulAPI** and the URL `https://billy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Billy access token**. Then install **Billy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Billy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Billy access token**. See [Before you connect](https://usefulapi.io/billy/#setup) for where to find it.

### Do I put my Billy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Billy access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Billy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Billy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Billy.

### Can the AI change my Billy data?

Yes, if you approve it. 2 of the 15 Billy tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`billy_usage_status` is free). They do not change the limits of the Billy API, which still apply. Each subscription covers this Billy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `billy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `billy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `billy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Billy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `billy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Billy MCP server page](https://usefulapi.io/billy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
