# APITemplate.io MCP server

> Generate PDFs and images with APITemplate.io from templates, HTML, Markdown or a URL. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by APITemplate.io).

- Server URL: https://apitemplate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/apitemplate/

## Connect APITemplate.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name APITemplate.io by UsefulAPI, URL https://apitemplate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=APITemplate.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapitemplate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http apitemplate https://apitemplate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install apitemplate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'APITemplate.io by UsefulAPI' https://apitemplate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add apitemplate --url https://apitemplate.usefulapi.io/mcp`, then `codex mcp login apitemplate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name APITemplate.io by UsefulAPI, URL https://apitemplate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name APITemplate.io by UsefulAPI, URL https://apitemplate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://apitemplate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **APITemplate.io API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the key in the APITemplate.io web console ([app.apitemplate.io](https://app.apitemplate.io), **API Integration**). Choose the region your account uses: templates and files live in one region, and a key only works on its own region's host. If you are unsure, keep the default (Singapore). Your key is used only to call the APITemplate.io API on your behalf; it is never shown to anyone.

## Example requests

- Which PDF and image templates do I have saved?
- How much of my monthly PDF quota have I used so far?
- Show the last 10 PDFs I generated and when each was made.
- Turn the web page https://example.com/pricing into a PDF.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this APITemplate.io server only.

## Tools (14)

### Read only (4)

- `apitemplate_get_account`: Get account and quota. The APITemplate.io account behind this key: plan, subscription status and period, and the quota: api\_quota, api\_used, api\_remaining (generations), plus the template quota and count. Check api\_remaining before generating.
- `apitemplate_list_templates`: List templates. List the templates of the account (PDF and image): template\_id, name, format (PDF or JPEG), status, group and dates. Use the template\_id with the create tools. Read-only; templates are never changed.
- `apitemplate_get_template`: Get PDF template source. One PDF template's HTML body, CSS and print settings (the vendor marks this endpoint experimental, so it can answer with an error for some accounts or image templates). Read-only.
- `apitemplate_list_objects`: List generated files. List the PDFs and images generated so far, newest first: transaction\_ref, template\_id, type (PDF, JPEG or MERGE), your meta reference, the hosted file URLs (primary\_url, secondary\_url for the PNG) and dates. Files already deleted or expired have deletion\_status set. Read-only.

### Changes data (6)

- `apitemplate_create_pdf`: Create a PDF from a template. WRITE: renders one PDF from a saved PDF template and your JSON data (the keys the template uses, e.g. invoice\_number, items), and returns the hosted download\_url (never the file bytes). Synchronous. COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted. POST /v2/create-pdf (export\_type=json).
- `apitemplate_create_image`: Create an image from a template. WRITE: renders one image (JPEG and PNG) from a saved image template, changing the named layers with overrides (e.g. \[{"name":"text\_1","text":"Hello"},{"name":"image\_1","src":"https://..."}\]), and returns the hosted download URLs (never the file bytes). COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted.
- `apitemplate_create_pdf_from_html`: Create a PDF from HTML. WRITE: renders one PDF from HTML (Jinja2 placeholders like {{name}} are filled from data), without a saved template, and returns the hosted download\_url (never the file bytes). COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted. POST /v2/create-pdf-from-html (export\_type=json).
- `apitemplate_create_pdf_from_markdown`: Create a PDF from Markdown. WRITE: renders one PDF from Markdown (Jinja2 placeholders like {{lang}} are filled from data) and returns the hosted download\_url (never the file bytes). COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted. POST /v2/create-pdf-from-markdown (export\_type=json).
- `apitemplate_create_pdf_from_url`: Create a PDF from a web page URL. WRITE: APITemplate.io opens one public web page URL and prints it to a PDF, and returns the hosted download\_url (never the file bytes). The page is fetched by APITemplate.io, not by this server; pages that need a login cannot be printed. COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted. POST /v2/create-pdf-from-url (export\_type=json).
- `apitemplate_merge_pdfs`: Merge PDFs. WRITE: joins 2-20 PDFs (public http(s) URLs, in the given order, e.g. earlier download\_url values) into one PDF and returns the hosted primary\_url (never the file bytes). The source files are not changed or deleted. COST: uses 1 generation of your APITemplate.io plan quota per call (see apitemplate\_get\_account). Do not retry or repeat it unless needed; every call is counted. POST /v2/merge-pdfs (export\_type=json).

### Your UsefulAPI plan (4)

- `apitemplate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `apitemplate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the APITemplate.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `apitemplate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for APITemplate.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `apitemplate_cancel_subscription`: Cancel the paid plan. Cancel every paid APITemplate.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run apitemplate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with APITemplate.io in Claude or ChatGPT?

See which templates you have saved. Check how many generations you have left. Review the files you generated. Generate a PDF or image from a template. Turn HTML, Markdown or a web page into a PDF. Merge several PDFs into one. See [what you can do](https://usefulapi.io/apitemplate/#uses) for the details.

### Is this an official APITemplate.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by APITemplate.io. The server calls the APITemplate.io API with your own APITemplate.io access, so it sees only the data that your account can see.

### How do I connect APITemplate.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **APITemplate.io by UsefulAPI** and the URL `https://apitemplate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **APITemplate.io API key** and **Region**. Then turn on **APITemplate.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http apitemplate https://apitemplate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/apitemplate/#connect).

### How do I connect APITemplate.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **APITemplate.io by UsefulAPI** and the URL `https://apitemplate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **APITemplate.io API key** and **Region**. Then install **APITemplate.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted APITemplate.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **APITemplate.io API key** and **Region**. See [Before you connect](https://usefulapi.io/apitemplate/#setup) for where to find them.

### Do I put my APITemplate.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **APITemplate.io API key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my APITemplate.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the APITemplate.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in APITemplate.io.

### Can the AI change my APITemplate.io data?

Yes, if you approve it. 6 of the 10 APITemplate.io tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`apitemplate_usage_status` is free). They do not change the limits of the APITemplate.io API, which still apply. Each subscription covers this APITemplate.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `apitemplate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `apitemplate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `apitemplate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a APITemplate.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `apitemplate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [APITemplate.io MCP server page](https://usefulapi.io/apitemplate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
