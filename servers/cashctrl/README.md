# CashCtrl MCP server

> Read CashCtrl accounts, journal, orders, people, articles, salaries and reports; book and create. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CashCtrl).

- Server URL: https://cashctrl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cashctrl/

## Connect CashCtrl to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CashCtrl by UsefulAPI, URL https://cashctrl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CashCtrl%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcashctrl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cashctrl https://cashctrl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cashctrl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CashCtrl by UsefulAPI' https://cashctrl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cashctrl --url https://cashctrl.usefulapi.io/mcp`, then `codex mcp login cashctrl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CashCtrl by UsefulAPI, URL https://cashctrl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CashCtrl by UsefulAPI, URL https://cashctrl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cashctrl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CashCtrl organization** and **CashCtrl API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in CashCtrl under **Settings → Users & Roles → Add → Add API user** (the API needs a PRO account; one API user per organization). The role of the API user decides what this server can read and change, so a read-only role makes it read-only. The organization is the "myorg" part of myorg.cashctrl.com. Your key is used only to call the CashCtrl API of that organization on your behalf; it is never shown to anyone.

## Example requests

- Which invoices are still open and who owes us money?
- What is our income statement for the current fiscal year?
- Show the bookkeeping entries from last month.
- Add a new customer called Acme Ltd to my contacts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this CashCtrl server only.

## Tools (32)

### Read only (22)

- `cashctrl_list_accounts`: List accounts. The chart of accounts: number, name, category and the balance for the fiscal period. Not paged.
- `cashctrl_get_account`: Get an account. One account of the chart of accounts by id.
- `cashctrl_get_account_balance`: Get an account balance. The balance of one account at the end of a day (default: the last day of the current fiscal period).
- `cashctrl_list_account_categories`: List account categories. The categories of the chart of accounts (assets, liabilities, expenses, revenue and their sub-categories).
- `cashctrl_list_bank_accounts`: List bank accounts. The bank accounts set up in CashCtrl (name, IBAN, linked ledger account).
- `cashctrl_list_journal`: List journal entries. Book entries of the journal (date, title, debit and credit account, amount, reference), newest first, for the current fiscal period unless fiscal\_period\_id is set.
- `cashctrl_get_journal_entry`: Get a journal entry. One book entry by id, with its items for a collective entry.
- `cashctrl_list_orders`: List orders. Sales or purchase documents (quotes, order confirmations, invoices, delivery notes, credit notes, vendor bills) with number, date, customer, status and total. Newest first.
- `cashctrl_get_order`: Get an order. One order (invoice, quote, purchase document) by id, with its items, totals and status.
- `cashctrl_list_order_categories`: List order categories. The order categories (Quote, Invoice, Credit note, Purchase invoice and so on) with their statuses (Draft, Open, Paid) and the default accounts and sequence numbers. Use it to find category\_id and status\_id (type PURCHASE for purchase documents).
- `cashctrl_list_persons`: List people. Customers, vendors, employees and other contacts (name, company, number, roles, addresses).
- `cashctrl_get_person`: Get a person. One person or company by id, with addresses, contact data and bank accounts.
- `cashctrl_list_articles`: List inventory articles. Inventory articles (products and services) with number, name, price, stock and accounts.
- `cashctrl_get_article`: Get an inventory article. One inventory article by id.
- `cashctrl_list_salary_statements`: List salary statements. Payroll statements (employee, date, status, gross and net amounts), newest first. Sensitive personal data.
- `cashctrl_get_salary_statement`: Get a salary statement. One payroll statement by id, with its salary items. Sensitive personal data.
- `cashctrl_list_fiscal_periods`: List fiscal periods. All fiscal periods (id, name, start, end, current flag). The id is the fiscal\_period\_id of the other tools.
- `cashctrl_list_tax_codes`: List tax codes. The VAT tax codes (id, code, name, rates). The id is the tax\_id of the write tools.
- `cashctrl_list_sequence_numbers`: List sequence numbers. The number sequences (for journal references, order numbers, customer numbers). The id is the sequence\_number\_id of the write tools.
- `cashctrl_list_currencies`: List currencies. The currencies set up in CashCtrl with their exchange rates.
- `cashctrl_get_report_tree`: Get the report tree. The reports set up in CashCtrl (balance sheet, income statement, and so on) as a tree of collections and elements. The element id is the input of cashctrl\_get\_report\_data.
- `cashctrl_get_report_data`: Get report data. The data of one report element (for example the balance sheet or the income statement) for a fiscal period or a date range.

### Changes data (6)

- `cashctrl_create_journal_entry`: Create a journal entry. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. Creates a manual book entry in the journal. Either a simple entry (debit\_account\_id, credit\_account\_id, amount) or a collective entry (items, whose debit and credit sums must match).
- `cashctrl_delete_journal_entries`: Delete journal entries. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. DELETES manual journal entries by id (entries created by orders or salary statements cannot be deleted this way). Deleted entries are gone from the books; confirm the ids with the user first.
- `cashctrl_create_order`: Create an order. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. Creates ONE order document for ONE customer or vendor: a quote, invoice, credit note, purchase bill and so on, depending on category\_id. Without status\_id the first status of the category is used; a booking status (for example Open) also creates journal entries, so use a draft status unless the user asks otherwise. No e-mail is sent.
- `cashctrl_update_order_status`: Change the status of orders. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. Sets the status of 1-20 orders (for example Draft to Open, or Open to Paid). A status can book journal entries or move stock, so the books change.
- `cashctrl_delete_orders`: Delete orders. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. DELETES orders (invoices, quotes, purchase documents) by id, with the journal entries they created. Deleted documents are gone; confirm the ids with the user first.
- `cashctrl_create_person`: Create a person or company. WRITE: changes the accounting records. Makes one request that is never repeated; check the result before trying again. Creates a customer, vendor or other contact. Give company, first\_name or last\_name (at least one). Search first with cashctrl\_list\_persons so no duplicate is created.

### Your UsefulAPI plan (4)

- `cashctrl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cashctrl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CashCtrl tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cashctrl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CashCtrl (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cashctrl_cancel_subscription`: Cancel the paid plan. Cancel every paid CashCtrl subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cashctrl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CashCtrl in Claude or ChatGPT?

Find open invoices and who owes you money. Read the income statement or balance sheet. Review the bookkeeping entries of a period. Check account balances. Add a customer or vendor, or create an order. Book a manual journal entry. See [what you can do](https://usefulapi.io/cashctrl/#uses) for the details.

### Is this an official CashCtrl product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CashCtrl. The server calls the CashCtrl API with your own CashCtrl access, so it sees only the data that your account can see.

### How do I connect CashCtrl to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CashCtrl by UsefulAPI** and the URL `https://cashctrl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CashCtrl organization** and **CashCtrl API key**. Then turn on **CashCtrl by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cashctrl https://cashctrl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cashctrl/#connect).

### How do I connect CashCtrl to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CashCtrl by UsefulAPI** and the URL `https://cashctrl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CashCtrl organization** and **CashCtrl API key**. Then install **CashCtrl by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CashCtrl MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CashCtrl organization** and **CashCtrl API key**. See [Before you connect](https://usefulapi.io/cashctrl/#setup) for where to find them.

### Do I put my CashCtrl key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CashCtrl organization** and **CashCtrl API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CashCtrl credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CashCtrl API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CashCtrl.

### Can the AI change my CashCtrl data?

Yes, if you approve it. 6 of the 28 CashCtrl tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cashctrl_usage_status` is free). They do not change the limits of the CashCtrl API, which still apply. Each subscription covers this CashCtrl server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cashctrl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cashctrl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cashctrl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CashCtrl tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cashctrl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CashCtrl MCP server page](https://usefulapi.io/cashctrl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
