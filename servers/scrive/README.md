# Scrive MCP server

> Read document metadata and history, and summarize document statuses in Scrive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Scrive).

- Server URL: https://scrive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/scrive/

## Connect Scrive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Scrive by UsefulAPI, URL https://scrive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Scrive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fscrive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http scrive https://scrive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install scrive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Scrive by UsefulAPI' https://scrive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add scrive --url https://scrive.usefulapi.io/mcp`, then `codex mcp login scrive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Scrive by UsefulAPI, URL https://scrive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Scrive by UsefulAPI, URL https://scrive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://scrive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scrive consumer key**, **Scrive consumer secret**, **Scrive access token** and **Scrive access secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Scrive, open **Settings → Integrations** and create or view OAuth 1.0 credentials. Enter the consumer key and secret and the access token and secret. If you use an OAuth client, grant only **DOC_CHECK** if available. Scrive personal API credentials inherit your user privileges and are equivalent to a password; handle them carefully. Do not enter your Scrive password. Scrive's API terms require a human in the loop for MCP integrations; review document details before relying on any AI-generated summary or taking action in Scrive. These credentials are used only to call Scrive on your behalf.

## Example requests

- Show me the pending Scrive documents modified this week.
- Summarize document statuses for the last 30 days by month.
- Show the history for Scrive document 123456789.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Scrive server only.

## Tools (8)

### Read only (4)

- `scrive_list_documents`: List Scrive documents. List Scrive document metadata using the documented filters and sorting. Without a status filter, explicitly requests all statuses, including `awaiting_start` (which Scrive otherwise omits). Set `is_template` to true to list templates, or filter by status, modified date, or text. This endpoint can return full metadata; use only when you need it and avoid frequent broad polling. GET /api/v2/documents/list. Uses DOC\_CHECK.
- `scrive_get_document`: Get a Scrive document. Get the JSON metadata for one Scrive document by its document ID. GET /api/v2/documents/{document\_id}/get. Uses DOC\_CHECK.
- `scrive_get_document_history`: Get Scrive document history. Read the reverse-chronological history for a document. GET /api/v2/documents/{document\_id}/history. Uses DOC\_CHECK.
- `scrive_document_status_report`: Report on document status. Compute a status and month breakdown of documents modified in a date range (up to 366 days). Reads at most 2,000 records in 20 pages. `complete` is true only for a single-page result; multi-page reads report `pagination_exhausted` and remain marked incomplete because offset paging is not a point-in-time snapshot. Uses GET /api/v2/documents/list with the documented mtime filter. Do not poll this report repeatedly; Scrive recommends callbacks for recurring change tracking. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `scrive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `scrive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Scrive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `scrive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Scrive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `scrive_cancel_subscription`: Cancel the paid plan. Cancel every paid Scrive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run scrive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Scrive in Claude or ChatGPT?

Find documents by status or date. Review document metadata. Read a document history. Summarize document statuses. See [what you can do](https://usefulapi.io/scrive/#uses) for the details.

### Is this an official Scrive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Scrive. The server calls the Scrive API with your own Scrive access, so it sees only the data that your account can see.

### How do I connect Scrive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Scrive by UsefulAPI** and the URL `https://scrive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Scrive consumer key**, **Scrive consumer secret**, **Scrive access token** and **Scrive access secret**. Then turn on **Scrive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http scrive https://scrive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/scrive/#connect).

### How do I connect Scrive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Scrive by UsefulAPI** and the URL `https://scrive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Scrive consumer key**, **Scrive consumer secret**, **Scrive access token** and **Scrive access secret**. Then install **Scrive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Scrive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Scrive consumer key**, **Scrive consumer secret**, **Scrive access token** and **Scrive access secret**. See [Before you connect](https://usefulapi.io/scrive/#setup) for where to find them.

### Do I put my Scrive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scrive consumer key**, **Scrive consumer secret**, **Scrive access token** and **Scrive access secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Scrive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Scrive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Scrive.

### Can the AI change my Scrive data?

All 4 Scrive tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`scrive_usage_status` is free). They do not change the limits of the Scrive API, which still apply. Each subscription covers this Scrive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `scrive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `scrive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `scrive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Scrive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `scrive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Scrive MCP server page](https://usefulapi.io/scrive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
