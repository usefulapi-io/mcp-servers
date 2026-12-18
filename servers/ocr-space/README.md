# OCR.space MCP server

> Read text and tables from images and PDFs, and make searchable PDFs, in OCR.space. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OCR.space).

- Server URL: https://ocr-space.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ocr-space/

## Connect OCR.space to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OCR.space by UsefulAPI, URL https://ocr-space.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OCR.space%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Focr-space.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ocr-space https://ocr-space.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ocr-space@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OCR.space by UsefulAPI' https://ocr-space.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ocr-space --url https://ocr-space.usefulapi.io/mcp`, then `codex mcp login ocr-space`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OCR.space by UsefulAPI, URL https://ocr-space.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OCR.space by UsefulAPI, URL https://ocr-space.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ocr-space.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OCR.space API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get a free key (25,000 requests per month) at **ocr.space/ocrapi/freekey**; it arrives by e-mail. This connects the free OCR.space endpoint only. Your key is used only to call the OCR.space API on your behalf; it is never shown to anyone.

## Example requests

- Read the text from this receipt photo: https://example.com/receipt.jpg
- Extract the table from this scanned invoice PDF as Markdown with engine 3.
- Make a searchable PDF from this scanned contract URL.
- Which OCR languages and engines can I use, and what are the free plan limits?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OCR.space server only.

## Tools (8)

### Read only (1)

- `ocrspace_list_languages`: List OCR languages, engines and limits. Reference (no request to OCR.space, no quota used): the documented language codes for the language option, what OCR engines 1, 2 and 3 do, and the free-plan limits.

### Changes data (3)

- `ocrspace_ocr_url`: OCR an image or PDF from a URL. Extract text from an image or PDF at a public https URL with OCR.space (POST /parse/image). Returns the text per page (a PDF gives one entry per page; the free plan reads the first 3 pages and files up to 1 MB). Uses one request of your OCR.space quota (free key: 25,000 requests per month and 500 requests per day). Options: language, engine (1-3), is\_table (line-by-line text for tables, receipts, invoices), detect\_orientation, scale (upscale low-resolution scans), include\_overlay (word coordinates; slower).
- `ocrspace_ocr_base64`: OCR an attached file. Extract text from a file the user attached, or a small file as base64 (POST /parse/image with base64Image). Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Up to 1 MB (the free plan's file limit); use ocrspace\_ocr\_url for bigger files at a public URL. JPEG, PNG, GIF, BMP, TIFF or PDF. Uses one request of your OCR.space quota (free key: 25,000 requests per month and 500 requests per day). Options as in ocrspace\_ocr\_url.
- `ocrspace_create_searchable_pdf`: Create a searchable PDF from a URL. Run OCR on a public https image/PDF URL and have OCR.space build a searchable PDF (a copy of the file with a text layer). Returns searchable\_pdf\_url, a download link that expires after one hour, plus the recognized text. The free plan adds a 'Generated by OCR.space' watermark. Engine 3 cannot make searchable PDFs, so only engine 1 or 2 is accepted (default 2). Uses one request of your OCR.space quota (free key: 25,000 requests per month and 500 requests per day).

### Your UsefulAPI plan (4)

- `ocrspace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ocrspace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OCR.space tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ocrspace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OCR.space (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ocrspace_cancel_subscription`: Cancel the paid plan. Cancel every paid OCR.space subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ocrspace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OCR.space in Claude or ChatGPT?

Read the text from a receipt or invoice photo. Extract a table from a scanned invoice PDF. Make a scanned contract searchable. Check the OCR languages, engines and usage limits. See [what you can do](https://usefulapi.io/ocr-space/#uses) for the details.

### Is this an official OCR.space product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OCR.space. The server calls the OCR.space API with your own OCR.space access, so it sees only the data that your account can see.

### How do I connect OCR.space to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OCR.space by UsefulAPI** and the URL `https://ocr-space.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OCR.space API key**. Then turn on **OCR.space by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ocr-space https://ocr-space.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ocr-space/#connect).

### How do I connect OCR.space to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OCR.space by UsefulAPI** and the URL `https://ocr-space.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OCR.space API key**. Then install **OCR.space by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OCR.space MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OCR.space API key**. See [Before you connect](https://usefulapi.io/ocr-space/#setup) for where to find it.

### Do I put my OCR.space key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OCR.space API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OCR.space credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OCR.space API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OCR.space.

### Can the AI change my OCR.space data?

Yes, if you approve it. 3 of the 4 OCR.space tools can create or change data. The other 1 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ocrspace_usage_status` is free). They do not change the limits of the OCR.space API, which still apply. Each subscription covers this OCR.space server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ocrspace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ocrspace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ocrspace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OCR.space tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ocrspace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OCR.space MCP server page](https://usefulapi.io/ocr-space/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
