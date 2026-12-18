# Lexware Office MCP server

> Read Lexware Office contacts, articles, invoices and vouchers; create contacts and draft invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lexware Office).

- Server URL: https://lexware-office.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lexware-office/

## Connect Lexware Office to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lexware Office by UsefulAPI, URL https://lexware-office.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lexware%20Office%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flexware-office.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lexware-office https://lexware-office.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lexware-office@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lexware Office by UsefulAPI' https://lexware-office.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lexware-office --url https://lexware-office.usefulapi.io/mcp`, then `codex mcp login lexware-office`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lexware Office by UsefulAPI, URL https://lexware-office.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lexware Office by UsefulAPI, URL https://lexware-office.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lexware-office.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lexware Office API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in Lexware Office → **Erweiterungen → Public API** ([app.lexware.de/addons/public-api](https://app.lexware.de/addons/public-api)); the Public API needs the **XL** plan. Give the key all permissions for every tool to work. Your key is used only to call the Lexware API on your behalf; it is never shown to anyone.

## Example requests

- Show me all my customers whose name starts with Acme.
- Which invoices are open and not yet paid?
- List my articles and services with their prices.
- Create a new customer contact for Acme GmbH in Berlin.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Lexware Office server only.

## Tools (25)

### Read only (18)

- `lexware_get_profile`: Get the company profile. The connected Lexware Office organization: organizationId, company name, the user who created the API key, tax type (net/gross/vatfree), small-business flag (Kleinunternehmer), distance-sales principle and the plan's business features (INVOICING, INVOICING\_PRO, BOOKKEEPING). Good first call.
- `lexware_list_contacts`: List or search contacts. List customers and vendors, optionally filtered (filters combine with AND). name and email match as case-insensitive substrings (at least 3 characters; \_ and % are wildcards). Paged: pass next\_page as page.
- `lexware_list_articles`: List articles. List articles (products and services usable as invoice line items), with price, tax rate and unit. Optional exact filters by article number, GTIN or type. Paged: pass next\_page as page.
- `lexware_list_vouchers`: List vouchers (invoices, quotations, receipts...). Search the voucher list: metadata (id, type, status, number, dates, contact, total and open amount) of sales documents (invoice, quotation, creditnote, orderconfirmation, deliverynote, downpaymentinvoice) and bookkeeping vouchers (salesinvoice, salescreditnote, purchaseinvoice, purchasecreditnote). Omit voucher\_types / voucher\_statuses for all. Then fetch details with the matching get tool (invoice → lexware\_get\_invoice, quotation → lexware\_get\_quotation, creditnote → lexware\_get\_credit\_note, orderconfirmation → lexware\_get\_order\_confirmation, deliverynote → lexware\_get\_delivery\_note, downpaymentinvoice → lexware\_get\_down\_payment\_invoice, the four bookkeeping types → lexware\_get\_bookkeeping\_voucher). Dates are yyyy-mm-dd, whole days in German time. Up to 10,000 results can be paged through; narrow the dates for more.
- `lexware_get_invoice`: Get an invoice. Get one invoice by id: status (draft/open/paid/voided), line items, totals, tax amounts, payment and shipping conditions, related vouchers. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_quotation`: Get a quotation. Get one quotation by id: status (draft/open/accepted/rejected), expiration date, line items, totals. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_credit_note`: Get a credit note. Get one credit note by id: status, line items, totals, related invoice. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_order_confirmation`: Get an order confirmation. Get one order confirmation by id: status, line items, totals, delivery terms. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_delivery_note`: Get a delivery note. Get one delivery note by id: status, line items, shipping conditions. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_down_payment_invoice`: Get a down payment invoice. Get one down payment invoice (Abschlagsrechnung) by id: status, amounts, related closing invoice. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_dunning`: Get a dunning. Get one dunning (payment reminder) by id: status, the dunned invoice in relatedVouchers, line items, totals. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_bookkeeping_voucher`: Get a bookkeeping voucher. Get one bookkeeping voucher (salesinvoice, salescreditnote, purchaseinvoice or purchasecreditnote from the voucher list) by id: status, voucher items with posting category ids, tax amounts, contact, file ids. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_article`: Get an article. Get one article (product or service) by id: title, type, article number, GTIN, unit, net/gross price and tax rate.
- `lexware_get_contact`: Get a contact. Get one contact (customer and/or vendor) by id: customer/vendor numbers, company or person, contact persons, addresses, emails, phones, note. Includes lexwareAppUrl, a link that opens it in Lexware Office.
- `lexware_get_payments`: Get a voucher's payments. Payment status of an invoice, credit note, down payment invoice or bookkeeping voucher: open amount, payment status (balanced/openRevenue/openExpense), paid date and the payment items (bank transactions, cash, credit notes, Skonto). Not available for quotations or drafts: for those it returns paymentInformation none, not an error.
- `lexware_list_countries`: List countries. Countries known to Lexware Office with their code, English and German name and tax classification (de, intraCommunity, thirdPartyCountry).
- `lexware_list_payment_conditions`: List payment conditions. The payment conditions configured in Lexware Office (days until due, early-payment discount, label template, which is the organization default).
- `lexware_list_posting_categories`: List posting categories. Bookkeeping posting categories (id, name, group, income or outgo, whether a contact is required and split tax rates are allowed), used by bookkeeping vouchers' categoryId. Optionally only income or outgo. Paged: pass next\_offset as offset. count and total are the number of matching categories; returned is the number on this page.

### Changes data (3)

- `lexware_create_contact`: Create a contact. WRITE: creates a new customer and/or vendor in Lexware Office (Lexware assigns the customer/vendor number). Give company\_name for a company OR person\_last\_name for a private person. One billing and one shipping address, one email and one phone at most. Check lexware\_list\_contacts first to avoid duplicates.
- `lexware_create_draft_invoice`: Create a draft invoice. WRITE: creates an invoice in Lexware Office as a DRAFT (never finalized, numbered or sent; Lexware assigns the number when the user finalizes it in the app). Address it to an existing customer (contact\_id) or a one-time address (name + country\_code). Prices are EUR. Returns the new id and lexwareAppUrl to review and finalize it in Lexware Office. POST /v1/invoices (without finalize).
- `lexware_create_draft_quotation`: Create a draft quotation. WRITE: creates a quotation (Angebot) in Lexware Office as a DRAFT (never finalized or sent). Address it to an existing customer (contact\_id) or a one-time address (name + country\_code). Prices are EUR. Returns the new id and lexwareAppUrl to review and finalize it in Lexware Office. POST /v1/quotations (without finalize).

### Your UsefulAPI plan (4)

- `lexware_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lexware_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lexware Office tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lexware_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lexware Office (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lexware_cancel_subscription`: Cancel the paid plan. Cancel every paid Lexware Office subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lexware\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lexware Office in Claude or ChatGPT?

Find open and unpaid invoices. Look up customers and vendors. Read quotations, credit notes, delivery notes and reminders. List articles with prices and posting categories. Add a customer or vendor, draft an invoice or quotation. See [what you can do](https://usefulapi.io/lexware-office/#uses) for the details.

### Is this an official Lexware Office product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lexware Office. The server calls the Lexware Office API with your own Lexware Office access, so it sees only the data that your account can see.

### How do I connect Lexware Office to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lexware Office by UsefulAPI** and the URL `https://lexware-office.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Lexware Office API key**. Then turn on **Lexware Office by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lexware-office https://lexware-office.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lexware-office/#connect).

### How do I connect Lexware Office to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lexware Office by UsefulAPI** and the URL `https://lexware-office.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Lexware Office API key**. Then install **Lexware Office by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lexware Office MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Lexware Office API key**. See [Before you connect](https://usefulapi.io/lexware-office/#setup) for where to find it.

### Do I put my Lexware Office key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Lexware Office API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lexware Office credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lexware Office API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lexware Office.

### Can the AI change my Lexware Office data?

Yes, if you approve it. 3 of the 21 Lexware Office tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lexware_usage_status` is free). They do not change the limits of the Lexware Office API, which still apply. Each subscription covers this Lexware Office server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lexware_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lexware_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lexware_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lexware Office tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lexware_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lexware Office MCP server page](https://usefulapi.io/lexware-office/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
