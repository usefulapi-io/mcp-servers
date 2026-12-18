# PDF Generator API MCP server

> Generate PDFs from templates and convert HTML or web pages to PDF in PDF Generator API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PDF Generator API).

- Server URL: https://pdf-generator-api.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pdf-generator-api/

## Connect PDF Generator API to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PDF Generator API by UsefulAPI, URL https://pdf-generator-api.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PDF%20Generator%20API%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpdf-generator-api.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pdf-generator-api https://pdf-generator-api.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pdf-generator-api@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PDF Generator API by UsefulAPI' https://pdf-generator-api.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pdf-generator-api --url https://pdf-generator-api.usefulapi.io/mcp`, then `codex mcp login pdf-generator-api`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PDF Generator API by UsefulAPI, URL https://pdf-generator-api.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PDF Generator API by UsefulAPI, URL https://pdf-generator-api.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pdf-generator-api.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret** and **Workspace identifier (your account email)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in PDF Generator API → **Settings → API Integration**. The secret signs each request and is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Generate an invoice PDF from our 'Invoice' template for order 1042 and give me the link.
- Which templates do we have, and which data fields does the 'Packing slip' template need?
- List the documents we generated this week from the 'Contract' template.
- Turn this HTML snippet into an A4 landscape PDF.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PDF Generator API server only.

## Tools (13)

### Read only (5)

- `pdfgeneratorapi_get_workspace`: Get workspace. Get the connected workspace: its numeric id, identifier, whether it is the master workspace, and whether the key owner is an admin. Good first call to confirm the connection.
- `pdfgeneratorapi_list_templates`: List templates. List the document templates in the workspace (id, name, tags, editor type, timestamps). Use it to find a template id for pdfgeneratorapi\_generate\_document.
- `pdfgeneratorapi_get_template`: Get template. Get one template with its layout, pages and data settings. Use it to see what the template draws.
- `pdfgeneratorapi_get_template_data_fields`: Get template data fields. List the data fields one template reads (the keys to put in the data object of pdfgeneratorapi\_generate\_document). Call it before you generate.
- `pdfgeneratorapi_list_documents`: List generated documents. List documents generated with output url and still stored (each has a public link, kept 30 days). Filter by template, date range or name.

### Changes data (4)

- `pdfgeneratorapi_generate_document`: Generate document from template. Merge a template with data and create a PDF (or HTML). Default output url stores the file on PDF Generator API for 30 days and returns its public link; this uses one generation from the plan quota. output base64 returns the whole file inline, which can be large. Set testing true to add the vendor's test marking.
- `pdfgeneratorapi_copy_template`: Copy template. Copy an existing template under a new name. The original template is not changed. Use it to make a variant before you edit the copy in the vendor's editor.
- `pdfgeneratorapi_convert_html_to_pdf`: Convert HTML to PDF. Render an HTML string to a PDF and return it inline as base64. Keep the HTML small: the base64 reply can be large. Nothing is stored on the vendor side.
- `pdfgeneratorapi_convert_url_to_pdf`: Convert web page to PDF. Load a public web page in the vendor's browser and return it as a PDF, inline as base64. The URL must be reachable from the internet; private or login-only pages fail. Nothing is stored on the vendor side.

### Your UsefulAPI plan (4)

- `pdfgeneratorapi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pdfgeneratorapi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PDF Generator API tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pdfgeneratorapi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PDF Generator API (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pdfgeneratorapi_cancel_subscription`: Cancel the paid plan. Cancel every paid PDF Generator API subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pdfgeneratorapi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PDF Generator API in Claude or ChatGPT?

Generate a PDF from a template. Check templates and generated documents. Make a template variant. Convert HTML or a web page to PDF. Confirm the workspace connection. See [what you can do](https://usefulapi.io/pdf-generator-api/#uses) for the details.

### Is this an official PDF Generator API product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PDF Generator API. The server calls the PDF Generator API API with your own PDF Generator API access, so it sees only the data that your account can see.

### How do I connect PDF Generator API to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PDF Generator API by UsefulAPI** and the URL `https://pdf-generator-api.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API key**, **API secret** and **Workspace identifier (your account email)**. Then turn on **PDF Generator API by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pdf-generator-api https://pdf-generator-api.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pdf-generator-api/#connect).

### How do I connect PDF Generator API to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PDF Generator API by UsefulAPI** and the URL `https://pdf-generator-api.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API key**, **API secret** and **Workspace identifier (your account email)**. Then install **PDF Generator API by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PDF Generator API MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API key**, **API secret** and **Workspace identifier (your account email)**. See [Before you connect](https://usefulapi.io/pdf-generator-api/#setup) for where to find them.

### Do I put my PDF Generator API key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API key**, **API secret** and **Workspace identifier (your account email)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PDF Generator API credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PDF Generator API API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PDF Generator API.

### Can the AI change my PDF Generator API data?

Yes, if you approve it. 4 of the 9 PDF Generator API tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pdfgeneratorapi_usage_status` is free). They do not change the limits of the PDF Generator API API, which still apply. Each subscription covers this PDF Generator API server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pdfgeneratorapi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pdfgeneratorapi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pdfgeneratorapi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PDF Generator API tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pdfgeneratorapi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PDF Generator API MCP server page](https://usefulapi.io/pdf-generator-api/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
