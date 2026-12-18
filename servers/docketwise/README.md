# Docketwise MCP server

> Read contacts, matters, invoices and documents; create contacts, matters and notes in Docketwise. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Docketwise).

- Server URL: https://docketwise.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/docketwise/

## Connect Docketwise to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Docketwise by UsefulAPI, URL https://docketwise.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Docketwise%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdocketwise.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http docketwise https://docketwise.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install docketwise@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Docketwise by UsefulAPI' https://docketwise.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add docketwise --url https://docketwise.usefulapi.io/mcp`, then `codex mcp login docketwise`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Docketwise by UsefulAPI, URL https://docketwise.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Docketwise by UsefulAPI, URL https://docketwise.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://docketwise.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Docketwise app's client ID and secret, then sign in with your Docketwise account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the app in Docketwise under **Settings \> Developer access** (API access is part of the Pro and Advanced plans; your firm asks Docketwise to enable it). Enter the redirect URI **https://docketwise.usefulapi.io/callback**, then enter the app's client ID and secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your Docketwise access.

This server reads your contacts, matters, receipts, invoices, documents and users. It can create contacts, matters and notes, and edit contacts and notes when you ask it to; it never deletes anything and never touches invoices, charges or payments. Social security number fields are never returned, and SSNs written in note text are masked (best effort). It can see only what your Docketwise user can see. You can revoke access any time in Docketwise.

## Example requests

- List the matters of my firm and show their status.
- Show the receipts of the matter for John Doe.
- Which invoices are unpaid?
- Add a note to John Doe's matter: ask for the missing passport photos.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Docketwise server only.

## Tools (24)

### Read only (15)

- `docketwise_list_contacts`: List contacts. The firm's contacts (clients, leads and institutions), 200 per page: id, name, company, email, lead flag, physical address. Filter by type. Use docketwise\_get\_contact for one contact with its notes.
- `docketwise_get_contact`: Get a contact. One contact by id, with its address and notes.
- `docketwise_list_matters`: List matters. The firm's matters (cases), 200 per page: id, number, title, client\_id, attorney, status, type, receipt number, priority date. Use docketwise\_get\_matter for one matter with its client, receipts and notes.
- `docketwise_get_matter`: Get a matter. One matter by id, with its client, receipts, notes and assigned user ids.
- `docketwise_list_matter_receipts`: List a matter's receipts. The USCIS receipts of one matter: receipt number, description, contact, status update type and time.
- `docketwise_list_matter_types`: List matter types. The firm's matter types, each with its matter statuses (workflow steps).
- `docketwise_list_matter_statuses`: List matter statuses. The firm's matter statuses (workflow steps): name, duration, sort order.
- `docketwise_list_invoices`: List invoices. The firm's invoices, 200 per page: number, contact, status (paid/unpaid), type (bill, trust request, disbursement), dates, total and balance.
- `docketwise_get_invoice`: Get an invoice. One invoice by id, with the matters it covers.
- `docketwise_list_invoice_charges`: List an invoice's charges. The charges (services, expenses, fees) on one invoice: amount, status, date, description, matter.
- `docketwise_list_documents`: List documents. The firm's documents (metadata only, no file content), 200 per page: title, client, size, uploader, archived flag. Search by title.
- `docketwise_get_document`: Get a document. One document's metadata by id (title, client, size, uploader, link to the document in Docketwise). No file content.
- `docketwise_get_document_download_url`: Get a document download link. A temporary (one hour) download URL for one document's file. Anyone holding the link can download the file while it is valid: share it only with the user who asked.
- `docketwise_list_users`: List users. The firm's Docketwise users (attorneys and staff): id, email, name. Use the ids as user\_ids when creating a matter.
- `docketwise_list_countries`: List countries. Docketwise's country list: id, name, ISO code, phone code. Reference data.

### Changes data (5)

- `docketwise_create_contact`: Create a contact. WRITE: creates a new contact (person or institution) in the firm's Docketwise. Optionally with one address and one daytime phone. Creates a record; it does not check for duplicates.
- `docketwise_update_contact`: Update a contact. WRITE: changes the basic fields of one contact (name, company, email, lead flag). Only the fields you give are sent; each replaces the stored value. Addresses and phones are not changed here.
- `docketwise_create_matter`: Create a matter. WRITE: creates a new matter (case) for an existing client contact in the firm's Docketwise. The client\_id is required; user\_ids are the firm users assigned (docketwise\_list\_users).
- `docketwise_create_note`: Create a note. WRITE: adds a note to a matter or to a client contact (give matter\_id or client\_id) in the firm's Docketwise.
- `docketwise_update_note`: Update a note. WRITE: replaces the title and/or text of an existing note. The previous text is not kept by this server. Docketwise requires matter\_id or client\_id again (the matter or client the note belongs to).

### Your UsefulAPI plan (4)

- `docketwise_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `docketwise_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Docketwise tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `docketwise_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Docketwise (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `docketwise_cancel_subscription`: Cancel the paid plan. Cancel every paid Docketwise subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run docketwise\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Docketwise in Claude or ChatGPT?

Review the matters of the firm and their status. Check the USCIS receipts of a case. Find unpaid invoices and the charges on them. Find a client document and get a download link. Add or correct a note on a matter. Open a new matter for a new client. See [what you can do](https://usefulapi.io/docketwise/#uses) for the details.

### Is this an official Docketwise product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Docketwise. The server calls the Docketwise API with your own Docketwise access, so it sees only the data that your account can see.

### How do I connect Docketwise to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Docketwise by UsefulAPI** and the URL `https://docketwise.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Docketwise** app's client ID and secret, then sign in and approve the access. Then turn on **Docketwise by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http docketwise https://docketwise.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/docketwise/#connect).

### How do I connect Docketwise to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Docketwise by UsefulAPI** and the URL `https://docketwise.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Docketwise** app's client ID and secret, then sign in and approve the access. Then install **Docketwise by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Docketwise MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Docketwise API app (see [Before you connect](https://usefulapi.io/docketwise/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Docketwise account with API access and your own Docketwise API app (its client ID and secret). See [Before you connect](https://usefulapi.io/docketwise/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Docketwise app's client ID and secret, then sign in with your Docketwise account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Docketwise credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Docketwise API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Docketwise at any time.

### Can the AI change my Docketwise data?

Yes, if you approve it. 5 of the 20 Docketwise tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`docketwise_usage_status` is free). They do not change the limits of the Docketwise API, which still apply. Each subscription covers this Docketwise server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `docketwise_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `docketwise_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `docketwise_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Docketwise tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `docketwise_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Docketwise MCP server page](https://usefulapi.io/docketwise/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
