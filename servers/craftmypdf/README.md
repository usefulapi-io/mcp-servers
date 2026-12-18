# CraftMyPDF MCP server

> Generate PDFs and images from CraftMyPDF templates; read templates, versions and usage. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CraftMyPDF).

- Server URL: https://craftmypdf.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/craftmypdf/

## Connect CraftMyPDF to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CraftMyPDF by UsefulAPI, URL https://craftmypdf.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CraftMyPDF%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcraftmypdf.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http craftmypdf https://craftmypdf.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install craftmypdf@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CraftMyPDF by UsefulAPI' https://craftmypdf.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add craftmypdf --url https://craftmypdf.usefulapi.io/mcp`, then `codex mcp login craftmypdf`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CraftMyPDF by UsefulAPI, URL https://craftmypdf.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CraftMyPDF by UsefulAPI, URL https://craftmypdf.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://craftmypdf.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CraftMyPDF API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in the CraftMyPDF console under **API Integration** ([craftmypdf.com](https://craftmypdf.com)). Pick the **region** your account uses: the key only works on its own data center. Your key is used only to call the CraftMyPDF API on your behalf; it is never shown to anyone.

## Example requests

- Which PDF templates do I have in my account?
- How many PDFs and images have I generated this month against my quota?
- Which placeholders does my invoice template expect me to fill in?
- Show my most recent PDF generations and whether each one succeeded.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CraftMyPDF server only.

## Tools (15)

### Read only (7)

- `craftmypdf_get_account_info`: Get account info. The CraftMyPDF account behind the API key: username, quota used (quota\_counter) and quota total (quota\_max), template count and limit, creation date. Check the quota before generating many documents.
- `craftmypdf_list_transactions`: List transactions. Recent generation transactions of the account, newest first: transaction\_ref, type (PDFGEN, PDFPREVIEW, ...), execution time, credits used, time, file size and result status. Use it to see what was billed.
- `craftmypdf_list_templates`: List templates. List the PDF/image templates of the account: template\_id, name, status, group, created and updated time. The template\_id is what the generation tools need. Read only; templates cannot be edited here.
- `craftmypdf_get_template`: Get template. One template: its name and the sample JSON data it expects (the placeholders to fill when generating). The full layout body is only returned with include\_body (it can be very large and is cut).
- `craftmypdf_list_template_versions`: List template versions. The saved versions of a template (version number, description, time, whether it is retained). Use a version number when generating to pin the layout.
- `craftmypdf_query_template_usage`: Query template usage. Usage statistics (how many generations) of up to 20 templates within an optional date range. Dates are ISO 8601 UTC date-times such as 2026-10-01T00:00:00Z.
- `craftmypdf_get_pdf_info`: Get PDF info. Metadata of a PDF that CraftMyPDF downloads from a public https URL: page count, title, author, creator, producer, dates. May count against the account's rate limit.

### Changes data (4)

- `craftmypdf_create_pdf`: Create PDF from template. WRITE: uses the CraftMyPDF account's own quota (credits; a successful generation is a billable transaction, typically 1 credit per document, and every call counts even with identical data). Generate ONE PDF from a template and your JSON data. Returns a hosted file URL (never file bytes) that expires after `expiration` minutes, plus the transaction reference and any anchors (page numbers for a table of contents). Look the template up with craftmypdf\_list\_templates / craftmypdf\_get\_template first. POST /create with export\_type=json.
- `craftmypdf_create_image`: Create image from template. WRITE: uses the CraftMyPDF account's own quota (credits; a successful generation is a billable transaction, typically 1 credit per document, and every call counts even with identical data). Generate ONE image (JPEG or PNG) from a template and your JSON data. Returns a hosted file URL (never file bytes) that expires after `expiration` minutes. POST /create-image with export\_type=json.
- `craftmypdf_create_pdf_from_templates`: Create one PDF from several templates. WRITE: uses the CraftMyPDF account's own quota (credits; a successful generation is a billable transaction, typically 1 credit per document, and every call counts even with identical data). Generate ONE combined PDF from 2-10 templates, each with its own data (or the shared `data`). Costs credits for each template rendered. Returns a hosted file URL that expires after `expiration` minutes. Uses the latest template versions. POST /create-merge with export\_type=json.
- `craftmypdf_merge_pdfs`: Merge PDFs by URL. WRITE: uses the CraftMyPDF account's own quota (credits; a successful generation is a billable transaction, typically 1 credit per document, and every call counts even with identical data). Merge 2-10 existing PDFs, given as public https URLs, into ONE PDF. CraftMyPDF downloads the files from your URLs. Returns a hosted file URL that expires after `expiration` minutes.

### Your UsefulAPI plan (4)

- `craftmypdf_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `craftmypdf_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CraftMyPDF tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `craftmypdf_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CraftMyPDF (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `craftmypdf_cancel_subscription`: Cancel the paid plan. Cancel every paid CraftMyPDF subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run craftmypdf\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CraftMyPDF in Claude or ChatGPT?

List your templates and the data each one expects. Check your quota and recent generations. Review template usage and saved versions. Read the metadata of a PDF at a public URL. Generate a PDF or image from a template. Combine several templates or PDFs into one PDF. See [what you can do](https://usefulapi.io/craftmypdf/#uses) for the details.

### Is this an official CraftMyPDF product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CraftMyPDF. The server calls the CraftMyPDF API with your own CraftMyPDF access, so it sees only the data that your account can see.

### How do I connect CraftMyPDF to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CraftMyPDF by UsefulAPI** and the URL `https://craftmypdf.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CraftMyPDF API key** and **Region**. Then turn on **CraftMyPDF by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http craftmypdf https://craftmypdf.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/craftmypdf/#connect).

### How do I connect CraftMyPDF to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CraftMyPDF by UsefulAPI** and the URL `https://craftmypdf.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CraftMyPDF API key** and **Region**. Then install **CraftMyPDF by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CraftMyPDF MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CraftMyPDF API key** and **Region**. See [Before you connect](https://usefulapi.io/craftmypdf/#setup) for where to find them.

### Do I put my CraftMyPDF key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CraftMyPDF API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CraftMyPDF credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CraftMyPDF API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CraftMyPDF.

### Can the AI change my CraftMyPDF data?

Yes, if you approve it. 4 of the 11 CraftMyPDF tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`craftmypdf_usage_status` is free). They do not change the limits of the CraftMyPDF API, which still apply. Each subscription covers this CraftMyPDF server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `craftmypdf_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `craftmypdf_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `craftmypdf_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CraftMyPDF tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `craftmypdf_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CraftMyPDF MCP server page](https://usefulapi.io/craftmypdf/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
