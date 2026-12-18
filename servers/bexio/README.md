# bexio MCP server

> Read bexio contacts, invoices, quotes, bills, projects and journal; log time, draft invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by bexio).

- Server URL: https://bexio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bexio/

## Connect bexio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name bexio by UsefulAPI, URL https://bexio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=bexio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbexio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bexio https://bexio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bexio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'bexio by UsefulAPI' https://bexio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bexio --url https://bexio.usefulapi.io/mcp`, then `codex mcp login bexio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name bexio by UsefulAPI, URL https://bexio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name bexio by UsefulAPI, URL https://bexio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bexio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your bexio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your contacts, invoices, quotes, orders, items, projects, timesheets, supplier bills, chart of accounts, journal, taxes and bank accounts. It can create contacts, contact notes, timesheet entries and **draft** invoices when you ask it to; it never issues, sends, books, changes or deletes anything. It can do only what your bexio user is allowed to do. You can revoke access any time in bexio (Settings → Apps).

## Example requests

- Which sales invoices are still open, and which of them are overdue?
- Which supplier bills are due this month, and how much is still to pay?
- Show last month's journal bookings on the bank account.
- Log 2 hours of consulting on the website project for today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this bexio server only.

## Tools (32)

### Read only (24)

- `bexio_get_company_profile`: Get company profile. The bexio company's profile: name, address, legal form, VAT (MWST) and UID numbers, contact details. Each bexio account has one profile.
- `bexio_get_current_user`: Get current user. The signed-in bexio user (id, name, email, superadmin/accountant flags). Its id is the default user\_id of new records.
- `bexio_list_users`: List users. The company's bexio users (id, name, email). Use an id as user\_id or owner of contacts, documents and timesheets.
- `bexio_list_contacts`: List contacts. List or search contacts (customers, suppliers, persons, companies). Without filters it pages through all contacts; with filters it uses bexio's contact search (all filters must match). name\_1 is the company name or a person's last name, name\_2 a person's first name.
- `bexio_get_contact`: Get contact. One contact with its address, emails, phones, language, groups and remarks.
- `bexio_list_invoices`: List invoices. List or search sales invoices (number, contact, totals, open amount, dates, status). Statuses: draft, pending (issued, open), paid, partial (partially paid), canceled, unpaid (overdue reminder state). Without filters it pages through all invoices; with filters all must match.
- `bexio_get_invoice`: Get invoice. One invoice with its positions (line items), taxes, totals, received payments and remaining amount.
- `bexio_list_invoice_payments`: List invoice payments. The payments recorded on one invoice (date, amount, bank account, cash discount).
- `bexio_list_quotes`: List quotes. List or search quotes (Offerten): number, contact, totals, validity, status (draft, pending, confirmed, declined). With filters all must match.
- `bexio_get_quote`: Get quote. One quote with its positions, taxes and totals.
- `bexio_list_orders`: List orders. List or search sales orders (Aufträge): number, contact, totals, recurring flag, status (pending, done, partial, canceled). With filters all must match.
- `bexio_get_order`: Get order. One sales order with its positions, taxes and totals.
- `bexio_list_articles`: List items. List or search items / products (Artikel): code, name, sale and purchase price, tax, unit, stock levels. Use an id as article\_id in a draft invoice.
- `bexio_list_projects`: List projects. List or search projects: number, name, contact, state, type, dates, budget. With filters all must match.
- `bexio_get_project`: Get project. One project with its contact, state, type, dates, invoicing and budget settings.
- `bexio_list_timesheets`: List timesheets. List or search time tracking entries: date, duration, text, user, contact, project, business activity, billable flag. With filters all must match.
- `bexio_list_business_activities`: List business activities. Business activities (Tätigkeiten) for time tracking: id, name, billable default, hourly rate. A timesheet needs one.
- `bexio_list_accounts`: List accounts. The chart of accounts: account number, name, type (1 earning, 2 expenditure, 3 active/asset, 4 passive/liability, 5 complete/closing), default tax, active/locked flags.
- `bexio_list_journal`: List journal entries. Accounting journal bookings: date, debit and credit account ids, description, amount, currency, base-currency amount, and the source document (ref\_class, ref\_id).
- `bexio_list_taxes`: List taxes. VAT (MWST) tax codes: id, code, rate, type (sales\_tax, pre\_tax, ...), validity. For a draft invoice use an active sales tax (types sales\_tax, scope active).
- `bexio_list_bank_accounts`: List bank accounts. The company's bank accounts shown in bexio banking: name, bank, IBAN / QR-IBAN, currency, linked ledger account, QR-invoice mode.
- `bexio_list_currencies`: List currencies. Currencies set up in bexio (id, code such as CHF or EUR, rounding), optionally with the exchange rate valid on a date. Use an id as currency\_id.
- `bexio_list_business_years`: List business years. Accounting business (fiscal) years: start, end, status (open, locked, closed).
- `bexio_list_bills`: List supplier bills. Supplier bills (Kreditoren / purchase bills): document number, vendor, title, status, gross/net, pending amount, bill and due date, overdue flag. status: DRAFTS, TODO (booked, not fully paid), PAID, OVERDUE.

### Changes data (4)

- `bexio_create_contact`: Create contact. WRITE: create a new contact (company or person) in bexio. Nothing existing is changed. For a person, name is the last name and first\_name the first name. Owner and responsible user default to the signed-in user.
- `bexio_create_note`: Create note. WRITE: add a note (call log, meeting minutes, follow-up) to a contact and/or project in bexio. Nothing existing is changed.
- `bexio_create_timesheet`: Create timesheet entry. WRITE: log time in bexio: either date + duration (HH:MM), or start + end. Needs a business activity (bexio\_list\_business\_activities). Nothing existing is changed.
- `bexio_create_draft_invoice`: Create draft invoice. WRITE: create a DRAFT invoice in bexio for a contact, with custom, item (article) and text lines. It is never issued, sent or booked: the user reviews and issues it in bexio. Taxes must be active sales taxes (bexio\_list\_taxes with types sales\_tax, scope active).

### Your UsefulAPI plan (4)

- `bexio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bexio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the bexio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bexio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for bexio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bexio_cancel_subscription`: Cancel the paid plan. Cancel every paid bexio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bexio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with bexio in Claude or ChatGPT?

Find open and overdue sales invoices. Check supplier bills that are due. Review journal bookings and the chart of accounts. Look up contacts, quotes and orders. Log time on a project. Add a contact or note, or draft an invoice. See [what you can do](https://usefulapi.io/bexio/#uses) for the details.

### Is this an official bexio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by bexio. The server calls the bexio API with your own bexio access, so it sees only the data that your account can see.

### How do I connect bexio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **bexio by UsefulAPI** and the URL `https://bexio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **bexio** login page: sign in and approve the access. Then turn on **bexio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bexio https://bexio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bexio/#connect).

### How do I connect bexio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **bexio by UsefulAPI** and the URL `https://bexio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **bexio** login page: sign in and approve the access. Then install **bexio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted bexio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A bexio account. You sign in to bexio and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your bexio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my bexio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the bexio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in bexio at any time.

### Can the AI change my bexio data?

Yes, if you approve it. 4 of the 28 bexio tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bexio_usage_status` is free). They do not change the limits of the bexio API, which still apply. Each subscription covers this bexio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bexio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bexio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bexio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a bexio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bexio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [bexio MCP server page](https://usefulapi.io/bexio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
