# Precoro MCP server

> Read Precoro purchase orders, invoices, suppliers and budgets; approve, reject and submit documents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Precoro).

- Server URL: https://precoro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/precoro/

## Connect Precoro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Precoro by UsefulAPI, URL https://precoro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Precoro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprecoro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http precoro https://precoro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install precoro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Precoro by UsefulAPI' https://precoro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add precoro --url https://precoro.usefulapi.io/mcp`, then `codex mcp login precoro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Precoro by UsefulAPI, URL https://precoro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Precoro by UsefulAPI, URL https://precoro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://precoro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Precoro API key**, **Precoro user email** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Precoro open **Configuration → Integrations → API Key** and press Generate API Key (it is shown only once). The key belongs to one user and one company, and the connection sees only what that user may see; a dedicated user with the roles you want to share makes its activity easy to track. Choose the region of your Precoro address: app.precoro.com is International, app.precoro.us is United States. Your key is used only to call the Precoro API on your behalf; it is never shown to anyone.

## Example requests

- Which purchase orders are waiting for my approval, and what do they total?
- List the unpaid supplier invoices from the last 30 days.
- How much of each budget have we spent so far this quarter?
- Create a draft purchase requisition for 20 office chairs at 150 USD for the Head Office.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Precoro server only.

## Tools (28)

### Read only (19)

- `precoro_list_purchase_orders`: List purchase orders. List purchase orders (POs) with number (idn), supplier, location, totals, currency, required date, approval status, receiving status (0 not received, 1 partly, 2 received) and payment status (0 needs invoice, 1 not paid, 2 partly paid, 3 paid). Line items come only from precoro\_get\_purchase\_order. Filter by status, last-modified time, approval date range, or 'waiting for my approval'. Page with next\_page.
- `precoro_get_purchase_order`: Get a purchase order. One purchase order by IDN with all items, taxes, custom fields, approval steps, receiving and payment status.
- `precoro_list_purchase_requisitions`: List purchase requisitions. List purchase requisitions (purchase requests): requester, location, totals, required date, approval status. Line items come only from precoro\_get\_purchase\_requisition. Filter by status, last-modified time, approval date range, or 'waiting for my approval'.
- `precoro_get_purchase_requisition`: Get a purchase requisition. One purchase requisition by IDN with items, custom fields and approval steps.
- `precoro_list_invoices`: List invoices and credit notes. List supplier invoices and credit notes: supplier, totals, currency, issue and due dates, paid sum, approval/payment status. Filter by status, kind, last-modified time, approval date range, or 'waiting for my approval'.
- `precoro_get_invoice`: Get an invoice. One supplier invoice or credit note by IDN with items, taxes, matching to purchase orders and receipts, and payments.
- `precoro_list_expenses`: List expenses. List expense documents (purchases without a purchase order): supplier, totals, currency, status and payment status. Filter by status, last-modified time, approval date range, or 'waiting for my approval'.
- `precoro_get_expense`: Get an expense. One expense document by IDN with items, custom fields and approval steps.
- `precoro_list_receipts`: List receipts. List goods receipts (what was delivered against purchase orders): purchase order, status and dates. Line items and received quantities come only from precoro\_get\_receipt. Filter by status, last-modified time, approval date range, or 'waiting for my approval'.
- `precoro_get_receipt`: Get a receipt. One goods receipt by IDN with items and approval steps.
- `precoro_list_payments`: List payments. List payments recorded against invoices and expenses: pay date, sum paid, status (0 paid, 8 canceled), kind (0 payment, 1 credit, 2 supplier credit balance, 3-6 prepayments/credits) and the invoice or expense paid.
- `precoro_list_budgets`: List budgets. List budgets with name, period, total sum, how much is used in purchase requisitions, purchase orders, invoices and expenses, and whether the limit is enforced.
- `precoro_list_contracts`: List supplier contracts. List supplier contracts with number, supplier, begin and end dates and whether they auto-prolong.
- `precoro_list_ap_inbox`: List AP inbox documents. List documents in the accounts-payable inbox (uploaded or emailed supplier invoices read by OCR): file name, supplier, gross total, currency, status, upload and processed dates.
- `precoro_list_suppliers`: List suppliers. List suppliers: name, unique code, currencies, payment conditions, minimum order sum, contact and address fields, accounting ids, status. Bank details are never returned. Filter by last-modified time.
- `precoro_get_supplier`: Get a supplier. One supplier by id with contacts, conditions, custom field defaults and credit balance. Bank details are never returned.
- `precoro_list_items`: List catalog items. List catalog items (products and services): name, SKU, unit, price, currency, supplier, group and custom fields. Filter by last-modified time.
- `precoro_get_item`: Get a catalog item. One catalog item by id.
- `precoro_list_reference_data`: List reference data. List a configuration table: users (name, email, roles), locations, legal\_entities, taxes, payment\_terms, units, warehouses, product\_groups, document\_custom\_fields (departments, projects, classes, GL accounts), item\_custom\_fields or supplier\_custom\_fields. Use it to find the ids that purchase requisitions and suppliers need (location, legal entity, custom field). Bank details are never returned.

### Changes data (5)

- `precoro_approve_document`: Approve a document. WRITE: approve a document as the Precoro user the API key belongs to (that user must be a current approver of it). Approving can release spending: an approved purchase order may be sent to the supplier and an approved invoice can go to payment. Find candidates with the list tools and waiting\_for\_my\_approval. Cannot be undone through this server.
- `precoro_reject_document`: Reject a document. WRITE: reject (deny) a document that is waiting for the key user's approval. A comment is required; the creator is notified and sees it.
- `precoro_submit_document`: Submit a draft for approval. WRITE: confirm a draft (open) document so it enters the approval flow (or is approved at once if no approval is needed). Approvers are notified.
- `precoro_create_purchase_requisition`: Create a purchase requisition (draft). WRITE: create a purchase requisition in draft (open) status for the key user; it is not submitted for approval until precoro\_submit\_document is called. Needs a location id, a currency, a delivery date and at least one item (a catalog item\_id, or a name with quantity and price). Find ids with precoro\_list\_reference\_data (locations, legal\_entities, document\_custom\_fields) and precoro\_list\_items. All required document custom fields (for example department or project) must be passed in custom\_fields. Returns the new idn and id.
- `precoro_create_supplier`: Create a supplier. WRITE: create a supplier. The name must be unique in the company (a duplicate name, unique code or registration number is rejected). The supplier is available to all legal entities. Depending on the company's settings it may need approval before it can be used on orders. Returns the new supplier.

### Your UsefulAPI plan (4)

- `precoro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `precoro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Precoro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `precoro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Precoro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `precoro_cancel_subscription`: Cancel the paid plan. Cancel every paid Precoro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run precoro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Precoro in Claude or ChatGPT?

Find purchase orders waiting for your approval. List unpaid supplier invoices. Check how much of each budget is spent. Approve or reject documents waiting for you. Create a draft purchase requisition and submit it. Look up suppliers or add a new one. See [what you can do](https://usefulapi.io/precoro/#uses) for the details.

### Is this an official Precoro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Precoro. The server calls the Precoro API with your own Precoro access, so it sees only the data that your account can see.

### How do I connect Precoro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Precoro by UsefulAPI** and the URL `https://precoro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Precoro API key**, **Precoro user email** and **Region**. Then turn on **Precoro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http precoro https://precoro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/precoro/#connect).

### How do I connect Precoro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Precoro by UsefulAPI** and the URL `https://precoro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Precoro API key**, **Precoro user email** and **Region**. Then install **Precoro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Precoro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Precoro API key**, **Precoro user email** and **Region**. See [Before you connect](https://usefulapi.io/precoro/#setup) for where to find them.

### Do I put my Precoro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Precoro API key**, **Precoro user email** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Precoro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Precoro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Precoro.

### Can the AI change my Precoro data?

Yes, if you approve it. 5 of the 24 Precoro tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`precoro_usage_status` is free). They do not change the limits of the Precoro API, which still apply. Each subscription covers this Precoro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `precoro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `precoro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `precoro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Precoro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `precoro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Precoro MCP server page](https://usefulapi.io/precoro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
