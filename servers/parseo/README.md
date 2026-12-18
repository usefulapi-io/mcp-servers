# Parseo MCP server

> Upload invoices for OCR; read, export and correct extracted invoices in Parseo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Parseo).

- Server URL: https://parseo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/parseo/

## Connect Parseo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Parseo by UsefulAPI, URL https://parseo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Parseo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparseo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http parseo https://parseo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install parseo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Parseo by UsefulAPI' https://parseo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add parseo --url https://parseo.usefulapi.io/mcp`, then `codex mcp login parseo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Parseo by UsefulAPI, URL https://parseo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Parseo by UsefulAPI, URL https://parseo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://parseo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parseo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Parseo → **Settings → API Keys**. Grant only the scopes you need: `invoice:read`, `invoice:write`, `invoice:export`, `client:read`, `client:write`, `contact:read`, `contact:write`, `audit:read`. Leave the **IP allowlist** empty: this server's outgoing IPs are shared and not fixed. For a team-wide key, paste the client id (`cl_…`) in the optional field; leave it empty for a client-bound key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Upload this invoice PDF and tell me when it is processed.
- List the invoices that are not exported yet, and show their totals.
- How many credits are left this month, and which uploads are waiting for credits?
- Export invoice inv\_... as an Odoo file.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Parseo server only.

## Tools (27)

### Read only (15)

- `parseo_get_key_info`: Get API key info. Show the team, plan, scopes and rate limit of the API key in use. Good first call to check that the key works.
- `parseo_get_credit_balance`: Get credit balance. Show the credit balance, the low-balance threshold and this billing cycle's usage. Jobs with awaiting\_credits wait for this balance to rise.
- `parseo_get_quota`: Get quota snapshot. Show credits, plan limits and current usage in one reply.
- `parseo_get_usage`: Get usage metrics. Show invoice usage per day for the last N days (1-90).
- `parseo_list_invoices`: List invoices. List invoices of the client in use, with filters for status, direction, export state, dates, amounts and names. The list omits line items: fetch one invoice for its full content. Requires invoice:read.
- `parseo_get_invoice`: Get an invoice. Get one invoice with its extracted data, line items, export block and assignment status. Use it after a job completes (invoiceId). Requires invoice:read.
- `parseo_get_invoice_status`: Get invoice status. Get the processing status of one invoice (queued, processing, processed or failed). Requires invoice:read.
- `parseo_export_invoice`: Export an invoice. Export one invoice as JSON (default), XML, or an accounting-system format (for example rivile, odoo, b1). Non-JSON formats return the text in 'body'. Fetching does not mark the invoice as exported. Requires invoice:export.
- `parseo_list_jobs`: List ingestion jobs. List upload jobs with their status (processing, awaiting\_credits, completed, failed). Use it to find a job that has no invoice yet.
- `parseo_get_job`: Get an ingestion job. Get one upload job. Poll it until status is completed (invoiceId is set), failed (error is set) or awaiting\_credits (parked until credits arrive, not an error).
- `parseo_list_clients`: List clients. List the clients (end customers) of the team. Each client has an id (cl\_...) for X-Client-Id. Requires client:read.
- `parseo_get_client`: Get a client. Get one client with its company details. Requires client:read.
- `parseo_list_contacts`: List contacts. List buyer and supplier contacts, optionally for one client. Requires contact:read.
- `parseo_get_contact`: Get a contact. Get one contact (buyer or supplier). Requires contact:read.
- `parseo_list_audit_logs`: List audit log. Query the team audit log: who did what, and when (for example invoice.created or api\_key.rotated). Requires audit:read.

### Changes data (8)

- `parseo_upload_invoice`: Upload an invoice. Upload one invoice file (PDF, PNG, JPG or WebP, up to 10 MB) for OCR. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. It returns a job at once (HTTP 202); the invoice exists only after the job completes. Uses credits. Pass the same idempotency\_key to retry safely. Requires invoice:write.
- `parseo_upload_invoices_batch`: Upload several invoices. Upload up to 10 invoice files in one call (PDF, PNG, JPG or WebP, up to 10 MB each). Each entry has exactly one of file (a chat attachment or a public https link) or content\_base64 (small files only). Each result has its own jobId and status. Uses credits. Pass the same idempotency\_key to retry safely. Requires invoice:write.
- `parseo_update_invoice`: Update an invoice. Correct the extracted fields of one invoice. Send only the fields to change; a changed exported invoice shows changedSinceExport. Requires invoice:write.
- `parseo_mark_invoice_exported`: Mark an invoice as exported. Record that your system imported this invoice, so it leaves the export queue (exported=false). Repeat calls do not add exports. Use it only after your import succeeded. Requires invoice:export.
- `parseo_create_client`: Create a client. Create a client (an end customer of your team). Use its id (cl\_...) as client\_id on invoice calls. Requires client:write.
- `parseo_update_client`: Update a client. Change the details of one client. Send only the fields to change. Requires client:write.
- `parseo_create_contact`: Create a contact. Create a buyer or supplier contact for one client. Requires contact:write.
- `parseo_update_contact`: Update a contact. Change the details of one contact. Send only the fields to change. Requires contact:write.

### Your UsefulAPI plan (4)

- `parseo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `parseo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Parseo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `parseo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Parseo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `parseo_cancel_subscription`: Cancel the paid plan. Cancel every paid Parseo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run parseo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Parseo in Claude or ChatGPT?

Upload invoice files and follow each job. Export processed invoices to an accounting system. Correct the fields of an extracted invoice. Keep clients and contacts in step. Check which uploads wait for credits. See [what you can do](https://usefulapi.io/parseo/#uses) for the details.

### Is this an official Parseo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Parseo. The server calls the Parseo API with your own Parseo access, so it sees only the data that your account can see.

### How do I connect Parseo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Parseo by UsefulAPI** and the URL `https://parseo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Parseo API key**. Then turn on **Parseo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http parseo https://parseo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/parseo/#connect).

### How do I connect Parseo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Parseo by UsefulAPI** and the URL `https://parseo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Parseo API key**. Then install **Parseo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Parseo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Parseo API key**. See [Before you connect](https://usefulapi.io/parseo/#setup) for where to find it.

### Do I put my Parseo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Parseo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Parseo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Parseo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Parseo.

### Can the AI change my Parseo data?

Yes, if you approve it. 8 of the 23 Parseo tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`parseo_usage_status` is free). They do not change the limits of the Parseo API, which still apply. Each subscription covers this Parseo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `parseo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `parseo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `parseo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Parseo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `parseo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Parseo MCP server page](https://usefulapi.io/parseo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
