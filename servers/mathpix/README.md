# Mathpix MCP server

> Run OCR billed by Mathpix on images and PDFs, read results and usage, delete outputs in Mathpix. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mathpix).

- Server URL: https://mathpix.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mathpix/

## Connect Mathpix to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mathpix by UsefulAPI, URL https://mathpix.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mathpix%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmathpix.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mathpix https://mathpix.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mathpix@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mathpix by UsefulAPI' https://mathpix.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mathpix --url https://mathpix.usefulapi.io/mcp`, then `codex mcp login mathpix`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mathpix by UsefulAPI, URL https://mathpix.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mathpix by UsefulAPI, URL https://mathpix.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mathpix.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mathpix app_id**, **Mathpix app_key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key pair at **console.mathpix.com** → your OCR API organization → **API keys** (a one-time setup fee activates the API). Pick the **EU** region only if you use the EU data-residency endpoint. OCR and document calls made through this server are **billed by Mathpix** to your account at its pay-as-you-go prices. Your keys are used only to call the Mathpix API on your behalf; they are never shown to anyone.

## Example requests

- Turn the equation in this image into LaTeX: https://example.com/equation.png
- Convert the PDF at this public URL into Markdown and show me the first section.
- Which documents did I convert this week, and did any of them fail?
- How many images and PDF pages did my Mathpix account process this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mathpix server only.

## Tools (16)

### Read only (7)

- `mathpix_get_usage`: Get API usage. API usage counts for this Mathpix account over a date range, grouped by usage type (image, image-async, pdf ...), request arguments or app id and aggregated by a timespan. Use it to reconcile billing and watch consumption. Free to call.
- `mathpix_list_image_results`: List image OCR results. Search and list stored results of earlier image/strokes OCR requests (/v3/text etc.), newest first: the recognized text, confidence, detected content types and the request options. Requests made with improve\_mathpix=false are not stored. Free to call.
- `mathpix_list_documents`: List processed documents. List documents previously submitted for async processing (/v3/pdf), newest first: pdf\_id, input file or URL, status (received, loaded, split, completed, error), page counts and timestamps. Use the pdf\_id with the get/output tools. Free to call.
- `mathpix_get_document_status`: Get document status. Processing status of a submitted document: status (received, loaded, split, completed, error), pages done, and the status of each requested conversion. Poll this until status is completed before reading the output (percent\_done reaches 100 before the output files exist). Free to call.
- `mathpix_get_conversion_status`: Get conversion status. Status of the output-format conversions of a document (the pdf\_id) or of a Markdown conversion (the conversion\_id): one entry per requested format with status processing, completed or error. Free to call.
- `mathpix_get_document_output`: Get document output. Read the TEXT result of a processed document: mmd (Mathpix Markdown, the primary output), md (plain Markdown), html, latex (single .tex) or lines.json (line-by-line data with geometry). Long outputs come back in slices (offset / next\_offset). Binary formats (docx, pdf, zip, images) cannot be fetched through this server. Only call once mathpix\_get\_document\_status says completed. Free to call.
- `mathpix_get_conversion_output`: Get Markdown conversion output. Read the TEXT result of a Markdown conversion started with mathpix\_convert\_markdown: md, html or latex. Long outputs come back in slices (offset / next\_offset). Binary formats cannot be fetched through this server. Free to call.

### Changes data (5)

- `mathpix_ocr_image`: OCR an image (billed). BILLED BY MATHPIX (pay as you go, per image; see mathpix.com/pricing/api): recognize math, text, tables and chemistry in ONE image and return Mathpix Markdown (LaTeX math inside \\( \\) / \\\[ \\\]), and optionally HTML, styled LaTeX or structured data. The image must be a public URL (or a small data URI); local files are not reachable. Each call is a new billed request.
- `mathpix_submit_document`: Submit a document (billed). BILLED BY MATHPIX (pay as you go, per page processed; see mathpix.com/pricing/api): start async conversion of a PDF, DOCX, PPTX, EPUB or similar document at a PUBLIC URL into Mathpix Markdown. Returns a pdf\_id immediately; poll mathpix\_get\_document\_status until completed, then read it with mathpix\_get\_document\_output. Use page\_ranges to limit the pages billed. Each call is a new billed job.
- `mathpix_convert_markdown`: Convert Markdown. Convert Mathpix Markdown (MMD) text into plain Markdown, HTML or LaTeX. Returns a conversion\_id; read the result with mathpix\_get\_conversion\_output (check mathpix\_get\_conversion\_status first). Conversions may be billed by Mathpix under your plan; see mathpix.com/pricing/api. Each call creates a new conversion.
- `mathpix_delete_document`: Delete a document. PERMANENTLY delete a processed document's output at Mathpix (Markdown, JSON lines, images, all converted formats) and the uploaded source copy. Cannot be undone; read what you need first. Only billing metadata is kept.
- `mathpix_delete_conversion`: Delete a Markdown conversion. PERMANENTLY delete the output files of a Markdown conversion at Mathpix. Cannot be undone; read what you need first.

### Your UsefulAPI plan (4)

- `mathpix_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mathpix_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mathpix tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mathpix_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mathpix (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mathpix_cancel_subscription`: Cancel the paid plan. Cancel every paid Mathpix subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mathpix\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mathpix in Claude or ChatGPT?

Turn an equation in an image into LaTeX. Convert a PDF paper into Markdown. Convert Mathpix Markdown into LaTeX or HTML. Find an earlier OCR result or document. Compare API usage with the Mathpix bill. Delete a processed document you no longer need. See [what you can do](https://usefulapi.io/mathpix/#uses) for the details.

### Is this an official Mathpix product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mathpix. The server calls the Mathpix API with your own Mathpix access, so it sees only the data that your account can see.

### How do I connect Mathpix to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mathpix by UsefulAPI** and the URL `https://mathpix.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mathpix app_id**, **Mathpix app_key** and **Data region**. Then turn on **Mathpix by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mathpix https://mathpix.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mathpix/#connect).

### How do I connect Mathpix to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mathpix by UsefulAPI** and the URL `https://mathpix.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mathpix app_id**, **Mathpix app_key** and **Data region**. Then install **Mathpix by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mathpix MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mathpix app_id**, **Mathpix app_key** and **Data region**. See [Before you connect](https://usefulapi.io/mathpix/#setup) for where to find them.

### Do I put my Mathpix key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mathpix app_id**, **Mathpix app_key** and **Data region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mathpix credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mathpix API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mathpix.

### Can the AI change my Mathpix data?

Yes, if you approve it. 5 of the 12 Mathpix tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mathpix_usage_status` is free). They do not change the limits of the Mathpix API, which still apply. Each subscription covers this Mathpix server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mathpix_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mathpix_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mathpix_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mathpix tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mathpix_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mathpix MCP server page](https://usefulapi.io/mathpix/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
