# F-sąskaita MCP server

> Read invoices, expenses and PDFs; create invoices and record expenses in F-sąskaita. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by F-sąskaita).

- Server URL: https://f-saskaita.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/f-saskaita/

## Connect F-sąskaita to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name F-sąskaita by UsefulAPI, URL https://f-saskaita.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=F-s%C4%85skaita%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ff-saskaita.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http f-saskaita https://f-saskaita.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install f-saskaita@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'F-sąskaita by UsefulAPI' https://f-saskaita.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add f-saskaita --url https://f-saskaita.usefulapi.io/mcp`, then `codex mcp login f-saskaita`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name F-sąskaita by UsefulAPI, URL https://f-saskaita.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name F-sąskaita by UsefulAPI, URL https://f-saskaita.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://f-saskaita.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **F-sąskaita business API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in F-sąskaita under **Settings → Integrations → API**. The API needs a Premium plan. The token belongs to one business and is shown only once. It is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our invoices are still unpaid, and how much is outstanding?
- Create a VAT invoice for ACME UAB for 10 hours of consulting at 50 EUR per hour, due in 14 days.
- List the expenses from September and their totals by supplier.
- Download the PDF of invoice 2026/007 so I can send it to the client.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this F-sąskaita server only.

## Tools (16)

### Read only (8)

- `fsaskaita_get_profile`: Get business profile. Get the business that the token belongs to: name, business type, address, VAT code and company code. A good first call.
- `fsaskaita_list_currencies`: List currencies. List the currency codes and titles that invoices and expenses accept.
- `fsaskaita_list_invoices`: List invoices. List finalized invoices, newest first, 50 per page. Drafts made in the app are not included. The meta block gives current\_page, last\_page and total.
- `fsaskaita_get_invoice`: Get an invoice. Get one invoice with its seller, buyer, lines (products), payment options, totals and share\_link.
- `fsaskaita_download_invoice_pdf`: Download invoice PDF. Download the PDF of one invoice. Returns its content type, file name and size, then the PDF text. Files over 10 MB are refused.
- `fsaskaita_list_expenses`: List expenses. List expenses, newest first, 50 per page. Each item has date, total, currency, seller and timestamps.
- `fsaskaita_get_expense`: Get an expense. Get one expense: date, total (with VAT), currency, seller and timestamps. The stored VAT and supplier invoice number are not returned.
- `fsaskaita_download_expense_file`: Download expense file. Download the document file (receipt or invoice) of one expense. Returns its content type, file name and size, then the content (PDF as text, an image as an image). Files over 10 MB are refused.

### Changes data (4)

- `fsaskaita_create_invoice`: Create an invoice. WRITE: create and finalize a new invoice in the business. It takes a number, queues its PDF and fires the invoice.created webhook. Omit invoice\_number to take the next number of the series. The call is NOT repeatable: after a network error, list invoices before you retry.
- `fsaskaita_update_invoice`: Replace an invoice. WRITE: replace EVERY field of an existing invoice with the values you send. Read the invoice first with fsaskaita\_get\_invoice and resend all of it. invoice\_number is required: without it the invoice is renumbered. Lines, payment options and seller fields are rewritten and the PDF is regenerated.
- `fsaskaita_create_expense`: Create an expense. WRITE: record a new expense with its document file (receipt or invoice from a supplier). The file is required. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. The call fires the expense.created webhook and is NOT repeatable: list expenses before you retry after a network error. POST /expenses (multipart).
- `fsaskaita_update_expense`: Replace an expense. WRITE: replace EVERY field of an existing expense. Read it first with fsaskaita\_get\_expense and resend all of it. Stored VAT and supplier invoice number are not returned, so send them again if you need them. The file (file or content\_base64) is optional: when you send one it replaces the stored file. PUT /expenses/{expense} (multipart).

### Your UsefulAPI plan (4)

- `fsaskaita_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fsaskaita_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the F-sąskaita tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fsaskaita_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for F-sąskaita (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fsaskaita_cancel_subscription`: Cancel the paid plan. Cancel every paid F-sąskaita subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fsaskaita\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with F-sąskaita in Claude or ChatGPT?

Review recent invoices and their totals. Download an invoice PDF for a client. Create a new invoice with its lines. Correct an invoice without renumbering it. Record an expense with its receipt. See [what you can do](https://usefulapi.io/f-saskaita/#uses) for the details.

### Is this an official F-sąskaita product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by F-sąskaita. The server calls the F-sąskaita API with your own F-sąskaita access, so it sees only the data that your account can see.

### How do I connect F-sąskaita to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **F-sąskaita by UsefulAPI** and the URL `https://f-saskaita.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **F-sąskaita business API token**. Then turn on **F-sąskaita by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http f-saskaita https://f-saskaita.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/f-saskaita/#connect).

### How do I connect F-sąskaita to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **F-sąskaita by UsefulAPI** and the URL `https://f-saskaita.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **F-sąskaita business API token**. Then install **F-sąskaita by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted F-sąskaita MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **F-sąskaita business API token**. See [Before you connect](https://usefulapi.io/f-saskaita/#setup) for where to find it.

### Do I put my F-sąskaita key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **F-sąskaita business API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my F-sąskaita credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the F-sąskaita API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in F-sąskaita.

### Can the AI change my F-sąskaita data?

Yes, if you approve it. 4 of the 12 F-sąskaita tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fsaskaita_usage_status` is free). They do not change the limits of the F-sąskaita API, which still apply. Each subscription covers this F-sąskaita server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fsaskaita_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fsaskaita_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fsaskaita_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a F-sąskaita tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fsaskaita_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [F-sąskaita MCP server page](https://usefulapi.io/f-saskaita/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
