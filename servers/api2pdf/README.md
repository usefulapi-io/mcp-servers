# Api2Pdf MCP server

> Generate PDFs & images from HTML, URLs or office files; merge, barcodes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Api2Pdf).

- Server URL: https://api2pdf.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/api2pdf/

## Connect Api2Pdf to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Api2Pdf by UsefulAPI, URL https://api2pdf.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Api2Pdf%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapi2pdf.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http api2pdf https://api2pdf.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install api2pdf@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Api2Pdf by UsefulAPI' https://api2pdf.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add api2pdf --url https://api2pdf.usefulapi.io/mcp`, then `codex mcp login api2pdf`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Api2Pdf by UsefulAPI, URL https://api2pdf.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Api2Pdf by UsefulAPI, URL https://api2pdf.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://api2pdf.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Api2Pdf API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Api2Pdf portal → **API keys** ([portal.api2pdf.com](https://portal.api2pdf.com)). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Turn this web page into a PDF: https://example.com/price-list
- Merge these three PDF links into one document, in the order I list them.
- How much balance do I have left for converting documents to PDF?
- Make a QR code image that links to https://example.com/menu.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Api2Pdf server only.

## Tools (20)

### Read only (2)

- `api2pdf_get_balance`: Get account balance. Return the remaining balance / usage for the configured Api2Pdf account.
- `api2pdf_get_status`: Get service status. Return the current Api2Pdf service / health status.

### Changes data (14)

- `api2pdf_html_to_pdf`: HTML to PDF (Chrome). Render an HTML string to a PDF using the headless-Chrome engine. Returns a { FileUrl } link (valid ~24h) by default. Great for invoices, reports, and letters produced as HTML. BILLED per document.
- `api2pdf_url_to_pdf`: URL to PDF (Chrome). Fetch a web page by URL and render it to a PDF using headless Chrome. Returns a { FileUrl } (valid ~24h). Use extraHTTPHeaders to pass auth for a protected page. BILLED.
- `api2pdf_markdown_to_pdf`: Markdown to PDF (Chrome). Render a Markdown string to a PDF using headless Chrome. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_html_to_image`: HTML to image (Chrome). Render an HTML string to an image using headless Chrome. Returns a { FileUrl } (valid ~24h) by default, or base64 bytes with output\_binary:true. BILLED.
- `api2pdf_url_to_image`: URL to image / screenshot (Chrome). Take a screenshot of a live web page by URL using headless Chrome. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_wkhtml_to_pdf`: HTML to PDF (wkhtmltopdf). Render an HTML string to a PDF using the wkhtmltopdf engine — an alternate to Chrome that supports a table of contents (pass enableToc / tocOptions inside `options`). Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_office_to_pdf`: Office document to PDF (LibreOffice). Convert an office document (Word, Excel, PowerPoint, ODT, and many more) at a URL to a PDF using LibreOffice. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_merge_pdfs`: Merge PDFs (PDFSharp). Merge several existing PDFs (given as URLs, in order) into a single PDF. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_compress_pdf`: Compress PDF (PDFSharp). Compress an existing PDF (given as a URL) to reduce its file size. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_extract_pages`: Extract PDF pages (PDFSharp). Extract a range of pages from an existing PDF (given as a URL) into a new PDF. `start`/`end` are 0-based page indices; omit `end` to extract a single page. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_add_password`: Password-protect PDF (PDFSharp). Encrypt an existing PDF (given as a URL) with a user password (required to open) and an optional owner password (controls permissions). Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_convert_to_markdown`: Convert document to Markdown (MarkItDown). Convert a document or file (given as a URL — PDF, Office docs, and more) to Markdown text via MarkItDown. Great for feeding a document's contents back to an agent. Returns a { FileUrl } (valid ~24h). BILLED.
- `api2pdf_generate_barcode`: Generate barcode / QR code (Zebra). Generate a barcode or QR code image. `format` is the symbology (e.g. 'QRCode', 'Code128', 'PDF417', 'DataMatrix') and `value` is the string to encode. Returns a { FileUrl } (valid ~24h) by default, or base64 with output\_binary:true. BILLED.
- `api2pdf_delete_file`: Delete a generated file. Delete a previously generated file by its ResponseId (the `ResponseId` returned in a generation response).

### Your UsefulAPI plan (4)

- `api2pdf_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `api2pdf_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Api2Pdf tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `api2pdf_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Api2Pdf (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `api2pdf_cancel_subscription`: Cancel the paid plan. Cancel every paid Api2Pdf subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run api2pdf\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Api2Pdf in Claude or ChatGPT?

Turn a web page, HTML or Markdown into a PDF. Convert a Word or Excel file to PDF. Merge, compress, split or password-protect PDFs. Make a screenshot, an image from HTML, or a barcode. Convert a PDF or Office file to Markdown text. See [what you can do](https://usefulapi.io/api2pdf/#uses) for the details.

### Is this an official Api2Pdf product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Api2Pdf. The server calls the Api2Pdf API with your own Api2Pdf access, so it sees only the data that your account can see.

### How do I connect Api2Pdf to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Api2Pdf by UsefulAPI** and the URL `https://api2pdf.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Api2Pdf API key**. Then turn on **Api2Pdf by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http api2pdf https://api2pdf.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/api2pdf/#connect).

### How do I connect Api2Pdf to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Api2Pdf by UsefulAPI** and the URL `https://api2pdf.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Api2Pdf API key**. Then install **Api2Pdf by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Api2Pdf MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Api2Pdf API key**. See [Before you connect](https://usefulapi.io/api2pdf/#setup) for where to find it.

### Do I put my Api2Pdf key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Api2Pdf API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Api2Pdf credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Api2Pdf API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Api2Pdf.

### Can the AI change my Api2Pdf data?

Yes, if you approve it. 14 of the 16 Api2Pdf tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`api2pdf_usage_status` is free). They do not change the limits of the Api2Pdf API, which still apply. Each subscription covers this Api2Pdf server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `api2pdf_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `api2pdf_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `api2pdf_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Api2Pdf tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `api2pdf_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Api2Pdf MCP server page](https://usefulapi.io/api2pdf/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
