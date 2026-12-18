# D4Sign MCP server

> Read vaults, documents and signing status; send documents to signers or cancel them in D4Sign. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by D4Sign).

- Server URL: https://d4sign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/d4sign/

## Connect D4Sign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name D4Sign by UsefulAPI, URL https://d4sign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=D4Sign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fd4sign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http d4sign https://d4sign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install d4sign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'D4Sign by UsefulAPI' https://d4sign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add d4sign --url https://d4sign.usefulapi.io/mcp`, then `codex mcp login d4sign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name D4Sign by UsefulAPI, URL https://d4sign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name D4Sign by UsefulAPI, URL https://d4sign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://d4sign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **D4Sign tokenAPI**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in D4Sign → **Dev API**. Add the **cryptKey** only if your account has it enabled. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which documents are still waiting for signatures?
- Download the signed PDF of the supplier contract we finished last week.
- Show me the vaults in our account and how many documents each one holds.
- Send the NDA we uploaded yesterday to the two signers, in signing order.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this D4Sign server only.

## Tools (18)

### Read only (12)

- `d4sign_list_safes`: List vaults (safes). List all vaults (safes) in the D4Sign account, personal and shared. Each safe has a uuid\_safe that the vault and folder tools need.
- `d4sign_get_account_balance`: Get account balance. Get the D4Sign account balance (remaining signature credits).
- `d4sign_list_folders`: List folders in a vault. List all folders in one vault (safe).
- `d4sign_list_documents`: List documents. List documents across all vaults, 500 per page. The first block of the response shows the total page count.
- `d4sign_list_safe_documents`: List documents in a vault. List the documents in one vault (safe), optionally only one folder inside it, 500 per page.
- `d4sign_list_documents_by_phase`: List documents by phase. List the documents in one lifecycle phase (for example 3 = Waiting for signatures, 4 = Completed), 500 per page.
- `d4sign_get_document`: Get a document. Get one document by UUID: its metadata, phase and status.
- `d4sign_get_document_dimensions`: Get page dimensions. Get the width and height of each page of a document.
- `d4sign_list_attachments`: List attachments. List the attachment (slave) documents linked to a main document.
- `d4sign_list_powerform_responses`: List PowerForm responses. List the PowerForm responses that belong to a document.
- `d4sign_get_download_url`: Get a download link. Get a download link for a document: a ZIP package (the full package) or the PDF only.
- `d4sign_get_view_urls`: Get view links. Get temporary on-screen view links for a document, and for its attachments when with\_attachments is true. The links expire after 5 minutes.

### Changes data (2)

- `d4sign_send_to_signers`: Send document to signers. Send a document to its registered signers. The document moves to 'Waiting for signatures'. skip\_email = 0 e-mails each signer; skip\_email = 1 sends no e-mail (use it for embedded or in-person signing). Signers must already be on the document.
- `d4sign_cancel_document`: Cancel a document. Cancel a document, with an optional comment.

### Your UsefulAPI plan (4)

- `d4sign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `d4sign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the D4Sign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `d4sign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for D4Sign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `d4sign_cancel_subscription`: Cancel the paid plan. Cancel every paid D4Sign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run d4sign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with D4Sign in Claude or ChatGPT?

Find documents waiting for signatures. Download a signed contract. Review the documents in one vault. Check signature credits and attachments. Send a document to its signers. Cancel a document that will not be signed. See [what you can do](https://usefulapi.io/d4sign/#uses) for the details.

### Is this an official D4Sign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by D4Sign. The server calls the D4Sign API with your own D4Sign access, so it sees only the data that your account can see.

### How do I connect D4Sign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **D4Sign by UsefulAPI** and the URL `https://d4sign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **D4Sign tokenAPI**. Then turn on **D4Sign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http d4sign https://d4sign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/d4sign/#connect).

### How do I connect D4Sign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **D4Sign by UsefulAPI** and the URL `https://d4sign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **D4Sign tokenAPI**. Then install **D4Sign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted D4Sign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **D4Sign tokenAPI**. See [Before you connect](https://usefulapi.io/d4sign/#setup) for where to find it.

### Do I put my D4Sign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **D4Sign tokenAPI**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my D4Sign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the D4Sign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in D4Sign.

### Can the AI change my D4Sign data?

Yes, if you approve it. 2 of the 14 D4Sign tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`d4sign_usage_status` is free). They do not change the limits of the D4Sign API, which still apply. Each subscription covers this D4Sign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `d4sign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `d4sign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `d4sign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a D4Sign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `d4sign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [D4Sign MCP server page](https://usefulapi.io/d4sign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
