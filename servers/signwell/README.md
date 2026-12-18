# SignWell MCP server

> Create drafts, send signature requests and reminders, and get links to signed PDFs in SignWell. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SignWell).

- Server URL: https://signwell.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/signwell/

## Connect SignWell to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SignWell by UsefulAPI, URL https://signwell.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SignWell%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsignwell.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http signwell https://signwell.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install signwell@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SignWell by UsefulAPI' https://signwell.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add signwell --url https://signwell.usefulapi.io/mcp`, then `codex mcp login signwell`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SignWell by UsefulAPI, URL https://signwell.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SignWell by UsefulAPI, URL https://signwell.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://signwell.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SignWell API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SignWell → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Create a draft from this contract PDF for jane@example.com and show me the draft before we send it.
- Which of our documents are still waiting for a signature?
- Send a reminder to the recipients who have not signed the NDA yet.
- Give me the download link for the completed PDF of document abc123.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SignWell server only.

## Tools (18)

### Read only (9)

- `signwell_get_credentials`: Show the connected account. Show the SignWell user, role and account behind the API token. Good first call to confirm the connection.
- `signwell_get_account`: Get account settings. Get the account settings for this SignWell account.
- `signwell_get_document`: Get a document. Get one document with its status, recipients and fields. Use it to check whether a document is still a draft, sent, or completed.
- `signwell_get_completed_pdf_link`: Get the completed PDF link. Get a download link (file\_url) for the completed, signed PDF of a document. The link comes from SignWell.
- `signwell_get_template`: Get a template. Get one template with its placeholders and fields. Check the placeholder ids before creating a document from it.
- `signwell_list_webhooks`: List webhooks. List the webhooks (event callbacks) registered on this account.
- `signwell_list_bulk_sends`: List bulk sends. List bulk sends (one CSV upload that creates many documents). Optional filters: user\_email, api\_application\_id.
- `signwell_get_bulk_send`: Get a bulk send. Get one bulk send with its status.
- `signwell_get_bulk_send_documents`: List documents of a bulk send. List the documents created by one bulk send.

### Changes data (5)

- `signwell_create_document`: Create a draft document. Create a DRAFT document from public file URLs. Nothing is emailed: call signwell\_send\_document to send it. Each created document counts toward API billing unless test\_mode is true. SignWell API: POST /api/v1/documents with draft=true.
- `signwell_create_document_from_template`: Create a draft document from a template. Create a DRAFT document from a template. Nothing is emailed: call signwell\_send\_document to send it. Recipients fill the template placeholders; check ids with signwell\_get\_template. SignWell API: POST /api/v1/document\_templates/documents with draft=true.
- `signwell_send_document`: Send a document for signature. SEND a draft document: SignWell emails every recipient at once. This cannot be undone. Call it only when the user asks to send.
- `signwell_send_reminder`: Send a signing reminder. Send a reminder email (or SMS) to recipients who have not signed yet. Omit recipients to remind everyone pending. Call it only when the user asks.
- `signwell_delete_document`: Delete a document. DELETE a document. This cannot be undone. Call it only when the user asks to delete that exact document.

### Your UsefulAPI plan (4)

- `signwell_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `signwell_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SignWell tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `signwell_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SignWell (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `signwell_cancel_subscription`: Cancel the paid plan. Cancel every paid SignWell subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run signwell\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SignWell in Claude or ChatGPT?

Check whether a document is a draft, sent or completed. Get a link to the signed PDF of a finished document. Track a bulk send. Create a draft from a template. Send a draft for signature. Remind recipients who have not signed. See [what you can do](https://usefulapi.io/signwell/#uses) for the details.

### Is this an official SignWell product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SignWell. The server calls the SignWell API with your own SignWell access, so it sees only the data that your account can see.

### How do I connect SignWell to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SignWell by UsefulAPI** and the URL `https://signwell.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SignWell API token**. Then turn on **SignWell by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http signwell https://signwell.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/signwell/#connect).

### How do I connect SignWell to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SignWell by UsefulAPI** and the URL `https://signwell.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SignWell API token**. Then install **SignWell by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SignWell MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SignWell API token**. See [Before you connect](https://usefulapi.io/signwell/#setup) for where to find it.

### Do I put my SignWell key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SignWell API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SignWell credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SignWell API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SignWell.

### Can the AI change my SignWell data?

Yes, if you approve it. 5 of the 14 SignWell tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`signwell_usage_status` is free). They do not change the limits of the SignWell API, which still apply. Each subscription covers this SignWell server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `signwell_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `signwell_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `signwell_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SignWell tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `signwell_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SignWell MCP server page](https://usefulapi.io/signwell/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
