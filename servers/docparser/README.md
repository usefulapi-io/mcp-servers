# Docparser MCP server

> Run Docparser parsers: import documents by URL or upload, check status, read parsed results. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Docparser).

- Server URL: https://docparser.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/docparser/

## Connect Docparser to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Docparser by UsefulAPI, URL https://docparser.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Docparser%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdocparser.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http docparser https://docparser.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install docparser@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Docparser by UsefulAPI' https://docparser.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add docparser --url https://docparser.usefulapi.io/mcp`, then `codex mcp login docparser`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Docparser by UsefulAPI, URL https://docparser.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Docparser by UsefulAPI, URL https://docparser.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://docparser.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Docparser secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Docparser under **Account → API Settings**. The key gives access to all parsers of the account; it is used only to call the Docparser API on your behalf and is never shown to anyone.

## Example requests

- Which document parsers do I have set up in my account?
- Show the parsed results of the last 5 documents in my invoice parser.
- Has my last uploaded document finished processing yet?
- Show the fields and tables extracted from my latest invoice document.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Docparser server only.

## Tools (13)

### Read only (6)

- `docparser_ping`: Check API key. Check that the connected Docparser API key works. Returns {msg: "pong"} when it does.
- `docparser_list_parsers`: List parsers. List all Document Parsers on the account (id and label). Start here: the parser id is needed by every other tool.
- `docparser_list_parser_models`: List parser model layouts. List the model layouts of one parser (id and label).
- `docparser_get_document_status`: Get document status. Processing status of one document: importing/processing flags, page count, timestamps (uploaded, imported, processed), webhook dispatch and failed jobs. Poll this after a fetch/upload: the document is done when importing\_in\_progress and processing\_in\_progress are false, processed\_at is set and failed\_jobs is empty (a non-empty failed\_jobs means it failed); then read the results.
- `docparser_get_document_results`: Get parsed data of one document. The parsed data of one document (the fields and tables the parser extracted, plus file name, page count and upload/processing times). Docparser allows 60 of these calls per minute.
- `docparser_list_document_results`: List parsed data of many documents. Parsed data of several documents of one parser: the last uploaded ones (default), or those uploaded/processed after a date. Returns up to 100 documents per call; page with offset (next\_offset is null on the last page). Docparser allows 30 of these calls per minute.

### Changes data (3)

- `docparser_fetch_document_from_url`: Import a document from a URL. WRITE: ask Docparser to download a document from a publicly reachable URL and parse it with the given parser. Uses page credits of the account's plan (documents queue when credits run out). Docparser may buy extra credits by itself only if the account owner turned on automatic credit replenishment, or the account is on an annual plan that renews early when credits run out - check the Docparser billing settings first. This server never buys credits or changes the plan. Returns the new document\_id: poll docparser\_get\_document\_status, then read docparser\_get\_document\_results.
- `docparser_upload_document`: Upload a document. WRITE: upload one file to a parser and parse it. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Uses page credits of the account's plan. Docparser may buy extra credits by itself only if the account owner turned on automatic credit replenishment, or the account is on an annual plan that renews early when credits run out - check the Docparser billing settings first. This server never buys credits or changes the plan. Files up to 10 MB. Returns the new document id and the remaining quota.
- `docparser_reparse_documents`: Re-parse documents. WRITE: run the parser again over already imported documents (for example after changing parsing rules). Replaces their parsed data. Re-parsing documents already in the account does not use additional credits. 1-50 document ids per call.

### Your UsefulAPI plan (4)

- `docparser_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `docparser_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Docparser tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `docparser_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Docparser (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `docparser_cancel_subscription`: Cancel the paid plan. Cancel every paid Docparser subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run docparser\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Docparser in Claude or ChatGPT?

See which parsers you have set up. Read the parsed data of recent documents. Check if a document finished processing. Import a document from a URL or upload one. Re-parse documents after changing the rules. See [what you can do](https://usefulapi.io/docparser/#uses) for the details.

### Is this an official Docparser product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Docparser. The server calls the Docparser API with your own Docparser access, so it sees only the data that your account can see.

### How do I connect Docparser to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Docparser by UsefulAPI** and the URL `https://docparser.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Docparser secret API key**. Then turn on **Docparser by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http docparser https://docparser.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/docparser/#connect).

### How do I connect Docparser to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Docparser by UsefulAPI** and the URL `https://docparser.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Docparser secret API key**. Then install **Docparser by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Docparser MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Docparser secret API key**. See [Before you connect](https://usefulapi.io/docparser/#setup) for where to find it.

### Do I put my Docparser key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Docparser secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Docparser credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Docparser API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Docparser.

### Can the AI change my Docparser data?

Yes, if you approve it. 3 of the 9 Docparser tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`docparser_usage_status` is free). They do not change the limits of the Docparser API, which still apply. Each subscription covers this Docparser server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `docparser_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `docparser_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `docparser_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Docparser tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `docparser_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Docparser MCP server page](https://usefulapi.io/docparser/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
