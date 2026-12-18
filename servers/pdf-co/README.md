# PDF.co MCP server

> Read and parse PDFs; create merged, split, converted, protected or edited PDF copies in PDF.co. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PDF.co).

- Server URL: https://pdf-co.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pdf-co/

## Connect PDF.co to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PDF.co by UsefulAPI, URL https://pdf-co.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PDF.co%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpdf-co.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pdf-co https://pdf-co.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pdf-co@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PDF.co by UsefulAPI' https://pdf-co.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pdf-co --url https://pdf-co.usefulapi.io/mcp`, then `codex mcp login pdf-co`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PDF.co by UsefulAPI, URL https://pdf-co.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PDF.co by UsefulAPI, URL https://pdf-co.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pdf-co.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PDF.co API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the PDF.co dashboard under **API Key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many PDF.co credits are left on the account?
- Merge these three invoice PDFs into one file, in this order.
- Find every page that mentions 'termination' in this contract.
- Extract the table on page 2 of this statement to CSV.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PDF.co server only.

## Tools (22)

### Read only (7)

- `pdfco_get_credit_balance`: Get credit balance. Get the remaining PDF.co credits and plan info for the account. Every processing call uses credits, so check this first when a call fails for lack of credits.
- `pdfco_get_pdf_info`: Get PDF info. Read a PDF's metadata: page count, page sizes, encryption and form flags. Reads the file only; it does not change it.
- `pdfco_find_text`: Find text in PDF. Search a PDF for a text string or regular expression and return where it matches (page and position). Reads the file only.
- `pdfco_list_parser_templates`: List document parser templates. List the saved document parser templates on the account. Use a template id with pdfco\_parse\_document.
- `pdfco_parse_document`: Parse document with template. Extract fields from a document (for example an invoice) with a saved parser template and return them as JSON, YAML, XML or CSV. Reads the file only. Find template ids with pdfco\_list\_parser\_templates.
- `pdfco_pdf_to_text`: Extract text from PDF. Extract the text of a PDF into a text file (OCR runs on scanned pages). Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Reads the file only.
- `pdfco_pdf_to_csv`: Convert PDF tables to CSV. Convert the tables in a PDF to a CSV file. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Reads the file only.

### Changes data (11)

- `pdfco_merge_pdfs`: Merge PDFs. Merge 2 to 20 public PDF URLs into one PDF, in the order given. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_split_pdf`: Split PDF. Split a PDF so that only the given pages stay in the output. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_compress_pdf`: Compress PDF. Make a smaller copy of a PDF. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_add_pdf_password`: Add password to PDF. Make an encrypted copy of a PDF with an owner password and a user (open) password. The source file is not changed. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_remove_pdf_password`: Remove password from PDF. Make an unprotected copy of a password-protected PDF. The source file is not changed. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_url_to_pdf`: Web page to PDF. Render a public web page to a PDF. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_markdown_to_pdf`: Markdown to PDF. Render Markdown text to a PDF. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_excel_to_pdf`: Excel to PDF. Convert one worksheet of an Excel file (XLS or XLSX) to a PDF. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_make_searchable`: Make PDF searchable (OCR). Add a searchable text layer (OCR) to a scanned PDF. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_delete_pages`: Delete PDF pages. Make a copy of a PDF without the given pages. The source file is not changed. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.
- `pdfco_rotate_pages`: Rotate PDF pages. Make a copy of a PDF with the given pages rotated. The source file is not changed. Returns a `url` to the output file on PDF.co temporary storage (deleted after about 60 minutes). Uses credits.

### Your UsefulAPI plan (4)

- `pdfco_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pdfco_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PDF.co tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pdfco_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PDF.co (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pdfco_cancel_subscription`: Cancel the paid plan. Cancel every paid PDF.co subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pdfco\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PDF.co in Claude or ChatGPT?

Extract text from a scanned PDF. Find a term in a contract. Turn invoice tables into data. Merge or split PDF files. Protect a copy with a password. Check credits before a batch. See [what you can do](https://usefulapi.io/pdf-co/#uses) for the details.

### Is this an official PDF.co product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PDF.co. The server calls the PDF.co API with your own PDF.co access, so it sees only the data that your account can see.

### How do I connect PDF.co to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PDF.co by UsefulAPI** and the URL `https://pdf-co.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PDF.co API key**. Then turn on **PDF.co by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pdf-co https://pdf-co.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pdf-co/#connect).

### How do I connect PDF.co to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PDF.co by UsefulAPI** and the URL `https://pdf-co.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PDF.co API key**. Then install **PDF.co by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PDF.co MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PDF.co API key**. See [Before you connect](https://usefulapi.io/pdf-co/#setup) for where to find it.

### Do I put my PDF.co key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PDF.co API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PDF.co credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PDF.co API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PDF.co.

### Can the AI change my PDF.co data?

Yes, if you approve it. 11 of the 18 PDF.co tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pdfco_usage_status` is free). They do not change the limits of the PDF.co API, which still apply. Each subscription covers this PDF.co server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pdfco_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pdfco_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pdfco_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PDF.co tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pdfco_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PDF.co MCP server page](https://usefulapi.io/pdf-co/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
