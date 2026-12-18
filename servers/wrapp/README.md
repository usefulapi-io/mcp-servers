# Wrapp MCP server

> Read invoices, PDFs and myDATA status; save and delete draft invoices in Wrapp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wrapp).

- Server URL: https://wrapp.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wrapp/

## Connect Wrapp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wrapp by UsefulAPI, URL https://wrapp.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wrapp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwrapp.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wrapp https://wrapp.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wrapp@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wrapp by UsefulAPI' https://wrapp.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wrapp --url https://wrapp.usefulapi.io/mcp`, then `codex mcp login wrapp`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wrapp by UsefulAPI, URL https://wrapp.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wrapp by UsefulAPI, URL https://wrapp.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wrapp.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wrapp API key** and **Wrapp account email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key in your Wrapp account settings (API). The email is the login of that account. Both are used only to log in to the Wrapp API on your behalf.

## Example requests

- Which invoices did we issue in October, and which of them reached myDATA?
- Save a draft invoice for this customer with the lines from our order.
- Look up the company with VAT number 094000000 in Greece.
- Download the PDF of invoice 1234 in English.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wrapp server only.

## Tools (24)

### Read only (17)

- `wrapp_get_account`: Get account details. Get the Wrapp account details: the primary user, plan name, whether invoicing and API access are active, and the myDATA state. Good first call.
- `wrapp_list_branches`: List branches. List the branches (business locations) of the company, with their ids.
- `wrapp_list_billing_books`: List billing books. List the billing books (numbered document series) with their ids. Each invoice belongs to one billing book.
- `wrapp_list_vat_exemptions`: List VAT exemption reasons. List the VAT exemption reasons that an invoice line can cite.
- `wrapp_search_vat`: Look up a company by VAT number. Look up a company by its VAT number and country, to fill in a customer's name and address.
- `wrapp_list_invoices`: List invoices. List issued invoices (or drafts), 50 per page, with their full myDATA-formatted details. Filter by issue date range.
- `wrapp_get_invoice`: Get an invoice and its myDATA status. Get one invoice by id with its status and myDATA mark, so you can see whether it reached AADE.
- `wrapp_get_invoice_details`: Get an issued invoice in full. Get the full myDATA-formatted details of one issued invoice: lines, taxes, counterpart and marks.
- `wrapp_get_invoice_pdf`: Get the invoice PDF. Get the PDF of an issued invoice. The first call starts generation, and Wrapp sends a webhook when the PDF is ready; later calls return the download link. Only issued invoices have a PDF.
- `wrapp_count_issued_invoices`: Count issued invoices. Count all issued invoices on the account.
- `wrapp_list_open_catering_order_notes`: List open catering order notes. List the open catering order notes (restaurant orders not yet invoiced).
- `wrapp_list_pos_devices`: List POS devices. List the POS devices registered to the account, with their ids. A POS device id is needed to issue an invoice paid on a terminal.
- `wrapp_list_catering_tables`: List catering tables. List the catering tables (restaurant tables) and their status: available, open, closed or alert.
- `wrapp_get_catering_table`: Get a catering table. Get one catering table by id, with its status and open order notes.
- `wrapp_list_digital_transports`: List digital transports. List digital transports (delivery notes for goods in transit), 10 per page. category: shipping (default), receiving or carrying.
- `wrapp_get_digital_transport`: Get a digital transport. Get one digital transport (delivery note) by id, with its status and goods.
- `wrapp_get_digital_clientele`: Get a digital clientele entry. Get one digital clientele entry (a myDATA service record) by id.

### Changes data (3)

- `wrapp_create_draft_invoice`: Save an invoice as a draft. Save an invoice as a DRAFT. It is NOT sent to myDATA and gets no tax mark. The tool forces draft to true. Send every total yourself: Wrapp computes none. Use a unique external\_id, so a retry cannot create a second document. Wrapp API: POST /invoices with draft: true.
- `wrapp_set_invoice_external_id`: Set your own reference on an invoice. Set your own permanent reference (external\_id) on an invoice that has none yet. It cannot be changed later and must be unique on the account.
- `wrapp_delete_draft_invoice`: Delete a draft invoice. Delete a draft invoice. Only drafts that were never sent to myDATA can be deleted; an issued invoice is refused.

### Your UsefulAPI plan (4)

- `wrapp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wrapp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wrapp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wrapp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wrapp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wrapp_cancel_subscription`: Cancel the paid plan. Cancel every paid Wrapp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wrapp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wrapp in Claude or ChatGPT?

Check which invoices reached myDATA. Download an invoice PDF. Fill in a customer's company details. Save and delete draft invoices. Review branches and billing books. See [what you can do](https://usefulapi.io/wrapp/#uses) for the details.

### Is this an official Wrapp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wrapp. The server calls the Wrapp API with your own Wrapp access, so it sees only the data that your account can see.

### How do I connect Wrapp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wrapp by UsefulAPI** and the URL `https://wrapp.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wrapp API key** and **Wrapp account email**. Then turn on **Wrapp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wrapp https://wrapp.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wrapp/#connect).

### How do I connect Wrapp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wrapp by UsefulAPI** and the URL `https://wrapp.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wrapp API key** and **Wrapp account email**. Then install **Wrapp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wrapp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wrapp API key** and **Wrapp account email**. See [Before you connect](https://usefulapi.io/wrapp/#setup) for where to find them.

### Do I put my Wrapp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wrapp API key** and **Wrapp account email**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wrapp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wrapp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wrapp.

### Can the AI change my Wrapp data?

Yes, if you approve it. 3 of the 20 Wrapp tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wrapp_usage_status` is free). They do not change the limits of the Wrapp API, which still apply. Each subscription covers this Wrapp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wrapp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wrapp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wrapp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wrapp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wrapp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wrapp MCP server page](https://usefulapi.io/wrapp/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
