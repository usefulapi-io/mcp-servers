# Sellsy MCP server

> Search and read Sellsy companies, contacts, opportunities, invoices and tasks; create records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sellsy).

- Server URL: https://sellsy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sellsy/

## Connect Sellsy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sellsy by UsefulAPI, URL https://sellsy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sellsy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsellsy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sellsy https://sellsy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sellsy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sellsy by UsefulAPI' https://sellsy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sellsy --url https://sellsy.usefulapi.io/mcp`, then `codex mcp login sellsy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sellsy by UsefulAPI, URL https://sellsy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sellsy by UsefulAPI, URL https://sellsy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sellsy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Sellsy open **Settings → Developer portal → API V2**, create a client of type **Personal** and tick the scopes you want to use (**staffs: read** is required to identify your account; for example also companies, contacts, opportunities, estimates, invoices, items, tasks, comments: read, plus write for the records you want to create or, for opportunities, move; draft quotes need estimates: read/write, and their attachments need files: read). The client acts with the rights of your own Sellsy user and reaches your customers’ names, emails and invoices. Your credentials are used only to call the Sellsy API on your behalf and to derive a private account id from your Sellsy account; they are never shown to anyone.

## Example requests

- Which invoices are late or unpaid, and how much does each customer owe?
- Find the company Dupont and list its contacts, open opportunities and latest estimates.
- Show my open opportunities in the sales pipeline with their amounts and due dates.
- Create a task for tomorrow 9am to call the contact Marie Martin, and add a note on her company.
- Preview a draft quote with catalog and free-text lines for a customer and opportunity, then save it after my approval.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Sellsy server only.

## Tools (57)

### Read only (43)

- `sellsy_get_estimate_pdf`: Read a quote PDF. Download the current PDF of an authorized estimate and return its text (a scanned PDF without text comes back as the PDF file). Resolves the current pdf\_link through estimates.read. Supports HTTPS links and up to three redirects on Sellsy-owned sellsy.com hosts only; sends no API credentials to the download host. Rejects login pages, non-PDF replies, unsupported hosts and PDFs above 10 MB.
- `sellsy_estimate_operation_status`: Check draft quote operation. Read the durable state and verified estimate id for this hosted personal API client's operation\_id. Keep the original client to reconcile an uncertain attempt; changing credentials does not carry operation history to another client. An uncertain attempt is not automatically replayed.
- `sellsy_get_estimate_pdf_link`: Get a quote PDF link. Read the documented pdf\_link from an authorized Sellsy estimate. Returns the vendor URL for the user/client to open; does not download, parse or claim to read PDF contents. The link can change after edits. Needs estimates.read.
- `sellsy_list_estimate_files`: List quote attachments. List the files/directories attached to an estimate through its documented open-beta endpoint. Requires estimates.read and files.read. Does not upload, associate or read file contents.
- `sellsy_item_import_status`: Check a catalog import. Read the recorded outcome of a sellsy\_import\_items operation\_id for this hosted connection (state and per-row results). Writes nothing.
- `sellsy_search`: Search across Sellsy. Free-text search over companies, individuals, contacts, opportunities, items, documents and staff in one call (GET /search). Use it to find a record by name, email or number when you do not know its type. Needs the search.read scope.
- `sellsy_list_companies`: List companies. List companies (customers, prospects, suppliers) with paging. Needs companies.read.
- `sellsy_search_companies`: Search companies. Search companies by name, email, type (prospect/client/supplier), reference, VAT, SIRET, country, postal code, creation or update date. Needs companies.read.
- `sellsy_get_company`: Get a company. Get one company by id. Needs companies.read.
- `sellsy_list_company_contacts`: List a company's contacts. List the contacts linked to one company (GET /companies/{id}/contacts). Needs companies.read and contacts.read.
- `sellsy_list_individuals`: List individuals. List individuals (private customers, prospects, suppliers) with paging. Needs individuals.read.
- `sellsy_search_individuals`: Search individuals. Search individuals by name, email, type, reference, country, postal code, creation or update date. Needs individuals.read.
- `sellsy_get_individual`: Get an individual. Get one individual by id. Needs individuals.read.
- `sellsy_list_contacts`: List contacts. List contacts (people at companies) with paging. Needs contacts.read.
- `sellsy_search_contacts`: Search contacts. Search contacts by last name, email, phone, linked company or individual, creation date. Needs contacts.read.
- `sellsy_get_contact`: Get a contact. Get one contact by id. Needs contacts.read.
- `sellsy_list_opportunities`: List opportunities. List sales opportunities with paging. Needs opportunities.read.
- `sellsy_search_opportunities`: Search opportunities. Search opportunities by name, number, pipeline, step, status (open/won/lost/cancelled/closed/late), amount, owner or due date. Needs opportunities.read.
- `sellsy_get_opportunity`: Get an opportunity. Get one opportunity by id. Needs opportunities.read.
- `sellsy_list_opportunity_pipelines`: List opportunity pipelines. List the sales pipelines (needed to create an opportunity: pipeline id and step id). Needs opportunities.read.
- `sellsy_list_pipeline_steps`: List the steps of a pipeline. List the steps of one opportunity pipeline. Needs opportunities.read.
- `sellsy_list_estimates`: List estimates. List estimates (quotes) with paging. Needs estimates.read.
- `sellsy_search_estimates`: Search estimates. Search estimates by status, number, date, currency, owner, contact or related company/individual/opportunity. Needs estimates.read.
- `sellsy_get_estimate`: Get an estimate. Get one estimate by id, with its rows and amounts. Needs estimates.read.
- `sellsy_list_invoices`: List invoices. List invoices with paging. Needs invoices.read.
- `sellsy_search_invoices`: Search invoices. Search invoices by status (draft/due/payinprogress/paid/late/cancelled), number, date, currency, owner, or related company/individual/opportunity. Use it for unpaid or late invoices. Needs invoices.read.
- `sellsy_get_invoice`: Get an invoice. Get one invoice by id, with its rows, amounts and status. Needs invoices.read.
- `sellsy_list_invoice_payments`: List an invoice's payments. List the payments linked to one invoice. Needs invoices.read and payments.read.
- `sellsy_list_orders`: List orders. List orders with paging. Needs orders.read.
- `sellsy_search_orders`: Search orders. Search orders by status or delivery status, or related company/individual/opportunity. Needs orders.read.
- `sellsy_get_order`: Get an order. Get one order by id. Needs orders.read.
- `sellsy_list_credit_notes`: List credit notes. List credit notes with paging. Needs credit-notes.read.
- `sellsy_get_credit_note`: Get a credit note. Get one credit note by id. Needs credit-notes.read.
- `sellsy_list_items`: List items. List catalog items (products, services, shipping, packaging) with paging. Needs items.read.
- `sellsy_search_items`: Search items. Search catalog items by name, reference or type. Needs items.read.
- `sellsy_get_item`: Get an item. Get one catalog item by id. Needs items.read.
- `sellsy_search_payments`: Search payments. Search payments by status (pending/confirmed/rejected/failed/refund) or related company/individual. Needs payments.read.
- `sellsy_list_tasks`: List tasks. List tasks with paging. Needs tasks.read.
- `sellsy_search_tasks`: Search tasks. Search tasks by status (todo/done), owner, assignee, label, due date or related record. Needs tasks.read.
- `sellsy_get_task`: Get a task. Get one task by id. Needs tasks.read.
- `sellsy_list_task_labels`: List task labels. List the task labels (a label id is required to create a task). Needs tasks.read.
- `sellsy_search_comments`: Search comments (notes). Search comments and notes by author, date, parent comment or the company/individual/contact they are attached to. Needs comments.read.
- `sellsy_list_staffs`: List staff members. List the staff members of the account (the list may hold only yourself, depending on the Sellsy plan). Needs staffs.read.

### Changes data (10)

- `sellsy_create_draft_estimate`: Preview or create a draft quote. WRITE: preview a Sellsy estimate with free-text or catalog rows; only confirm:true plus the approved preview\_hash creates it. Supply a stable operation\_id and reuse it for retries. Single rows require a decimal unit\_amount; catalog rows can omit it to inherit the catalog price shown in preview. Zero is explicit; blank/null prices are rejected. related links a company/individual and its opportunities. Uses estimates.read and estimates.write; the write endpoint is open beta. A new estimate defaults to draft. Never sends, changes status, signs or charges. Confirmed writes require hosted persistent operation storage.
- `sellsy_update_draft_estimate`: Preview or edit a draft quote. WRITE: update only a draft estimate, after preview and user approval. A fresh full snapshot and computed prices/totals must still match preview\_hash. Supply all current row ids exactly once in existing order (unchanged rows as {id}), followed by optional new free-text/catalog/comment rows. Omit rows to leave them untouched. This tool never deletes or reorders rows, sends, changes status, signs or charges. Related is the complete approved list of customer/opportunity links. Needs estimates.read/write; the write endpoint is open beta. Reuse operation\_id after a lost reply; check operation status before any different operation.
- `sellsy_import_items`: Preview or import catalog items. WRITE: create catalog items (products or services) from rows of a supplier file, up to 25 rows per call, matched by reference so no duplicate is created. An existing reference is skipped, or updated with on\_existing: update (only the given fields that differ). The preview shows, per row, create / update (before and after) / unchanged / skip; nothing is written until confirm:true with the preview\_hash and the same operation\_id. Each written item is read back. Prices are decimal strings (purchase\_amount = purchase price, reference\_price = sale price). Never deletes or archives. Needs items.read and items.write; confirmed writes need the hosted connection.
- `sellsy_create_company`: Create a company. WRITE: create a company record in Sellsy (a prospect, client or supplier). Needs companies.write. Nothing is sent to the company.
- `sellsy_create_individual`: Create an individual. WRITE: create an individual (a private person as prospect, client or supplier) in Sellsy. Needs individuals.write.
- `sellsy_create_contact`: Create a contact. WRITE: create a contact (a person) in Sellsy. It is not linked to a company by this call. Needs contacts.write.
- `sellsy_create_opportunity`: Create an opportunity. WRITE: create a sales opportunity linked to a company, individual or contact. Needs a pipeline id and one of its step ids (see sellsy\_list\_opportunity\_pipelines and sellsy\_list\_pipeline\_steps). Needs opportunities.write.
- `sellsy_move_opportunity`: Move an opportunity to another step. WRITE: move an existing opportunity to another step of its pipeline, or to a step of another pipeline (then pass that pipeline too). Only the step (and the pipeline) change; the name, amount, status and links stay. Get the ids from sellsy\_get\_opportunity, sellsy\_list\_opportunity\_pipelines and sellsy\_list\_pipeline\_steps. Needs opportunities.write.
- `sellsy_create_comment`: Add a comment (note). WRITE: add a comment (note) to a company, individual, contact, opportunity or document. Visible to the Sellsy staff, not sent to the customer. Needs comments.write.
- `sellsy_create_task`: Create a task. WRITE: create a task, optionally attached to a record and assigned to staff. Needs a label id (see sellsy\_list\_task\_labels) and a due date-time. Needs tasks.write.

### Your UsefulAPI plan (4)

- `sellsy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sellsy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sellsy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sellsy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sellsy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sellsy_cancel_subscription`: Cancel the paid plan. Cancel every paid Sellsy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sellsy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sellsy in Claude or ChatGPT?

Find late or unpaid invoices. Look up a company with its contacts and quotes. Review open opportunities in the pipeline. Create an opportunity for a customer. Add a company, individual or contact. Create a task or add a note to a record. See [what you can do](https://usefulapi.io/sellsy/#uses) for the details.

### Is this an official Sellsy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sellsy. The server calls the Sellsy API with your own Sellsy access, so it sees only the data that your account can see.

### How do I connect Sellsy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sellsy by UsefulAPI** and the URL `https://sellsy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client secret**. Then turn on **Sellsy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sellsy https://sellsy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sellsy/#connect).

### How do I connect Sellsy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sellsy by UsefulAPI** and the URL `https://sellsy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client secret**. Then install **Sellsy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sellsy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/sellsy/#setup) for where to find them.

### Do I put my Sellsy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sellsy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sellsy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sellsy.

### Can the AI change my Sellsy data?

Yes, if you approve it. 10 of the 53 Sellsy tools can create or change data. The other 43 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sellsy_usage_status` is free). They do not change the limits of the Sellsy API, which still apply. Each subscription covers this Sellsy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sellsy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sellsy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sellsy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sellsy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sellsy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sellsy MCP server page](https://usefulapi.io/sellsy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
