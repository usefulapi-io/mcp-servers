# PDFShift MCP server

> Convert HTML and URLs to PDF or images, manage HTML templates and read credits in PDFShift. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PDFShift).

- Server URL: https://pdfshift.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pdfshift/

## Connect PDFShift to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PDFShift by UsefulAPI, URL https://pdfshift.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PDFShift%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpdfshift.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pdfshift https://pdfshift.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pdfshift@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PDFShift by UsefulAPI' https://pdfshift.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pdfshift --url https://pdfshift.usefulapi.io/mcp`, then `codex mcp login pdfshift`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PDFShift by UsefulAPI, URL https://pdfshift.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PDFShift by UsefulAPI, URL https://pdfshift.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pdfshift.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PDFShift secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the PDFShift dashboard under **API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Turn this invoice HTML into an A4 PDF and give me the download link.
- Save a full-page PNG screenshot of https://example.com.
- How many PDFShift credits are left this month?
- List my saved templates and show the HTML of the invoice template.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PDFShift server only.

## Tools (17)

### Read only (8)

- `pdfshift_list_templates`: List templates. List the HTML templates stored on the PDFShift account.
- `pdfshift_get_template_html`: Get template HTML. Return the raw HTML of one stored template.
- `pdfshift_get_account`: Get account. Get the PDFShift account details and the current plan.
- `pdfshift_get_credits_usage`: Get credits usage. Get the credits used and remaining in the current period. Check this before large batches of billed conversions.
- `pdfshift_list_plans`: List plans and prices. List the PDFShift subscription plans and their prices, credits and overage fields. With a key, the list can also show plans set up for this account.
- `pdfshift_list_invoices`: List invoices. List the PDFShift invoices for the account.
- `pdfshift_list_logs`: List conversion logs. List recent conversion logs for the account, newest first, with optional filters. Use it to find a request id for pdfshift\_get\_log.
- `pdfshift_get_log`: Get conversion log. Get the log of one conversion by its request id.

### Changes data (5)

- `pdfshift_convert_to_pdf`: Convert to PDF. Convert an HTML document or a public URL to a PDF. Returns a `url` to the PDF (kept 2 days). Uses credits unless sandbox is true.
- `pdfshift_convert_to_image`: Convert to image. Render an HTML document or a public URL as a PNG, JPEG or WEBP image. Returns a `url` to the image (kept 2 days). Uses credits unless sandbox is true.
- `pdfshift_create_template`: Create template. Store a new HTML template on the PDFShift account under a unique slug.
- `pdfshift_update_template`: Update template. Replace the HTML content of a stored template, and optionally its name. The slug cannot change.
- `pdfshift_delete_template`: Delete template. Delete a stored template by slug. The template cannot be restored.

### Your UsefulAPI plan (4)

- `pdfshift_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pdfshift_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PDFShift tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pdfshift_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PDFShift (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pdfshift_cancel_subscription`: Cancel the paid plan. Cancel every paid PDFShift subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pdfshift\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PDFShift in Claude or ChatGPT?

Turn an HTML invoice into a PDF. Capture a web page as an image. Keep and update reusable HTML templates. Check credits before a large batch. Review recent conversions and invoices. See [what you can do](https://usefulapi.io/pdfshift/#uses) for the details.

### Is this an official PDFShift product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PDFShift. The server calls the PDFShift API with your own PDFShift access, so it sees only the data that your account can see.

### How do I connect PDFShift to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PDFShift by UsefulAPI** and the URL `https://pdfshift.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PDFShift secret API key**. Then turn on **PDFShift by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pdfshift https://pdfshift.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pdfshift/#connect).

### How do I connect PDFShift to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PDFShift by UsefulAPI** and the URL `https://pdfshift.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PDFShift secret API key**. Then install **PDFShift by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PDFShift MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PDFShift secret API key**. See [Before you connect](https://usefulapi.io/pdfshift/#setup) for where to find it.

### Do I put my PDFShift key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PDFShift secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PDFShift credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PDFShift API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PDFShift.

### Can the AI change my PDFShift data?

Yes, if you approve it. 5 of the 13 PDFShift tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pdfshift_usage_status` is free). They do not change the limits of the PDFShift API, which still apply. Each subscription covers this PDFShift server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pdfshift_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pdfshift_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pdfshift_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PDFShift tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pdfshift_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PDFShift MCP server page](https://usefulapi.io/pdfshift/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
