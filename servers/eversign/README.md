# Xodo Sign MCP server

> List and read documents and templates; send reminders, cancel or trash documents in Xodo Sign. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Xodo Sign).

- Server URL: https://eversign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/eversign/

## Connect Xodo Sign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Xodo Sign by UsefulAPI, URL https://eversign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Xodo%20Sign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feversign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http eversign https://eversign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install eversign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Xodo Sign by UsefulAPI' https://eversign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add eversign --url https://eversign.usefulapi.io/mcp`, then `codex mcp login eversign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Xodo Sign by UsefulAPI, URL https://eversign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Xodo Sign by UsefulAPI, URL https://eversign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://eversign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Xodo Sign account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your businesses, documents and templates. It can send a document from a template to its signers, send a signing reminder, cancel a pending document and move a document to the trash when you ask it to. You can revoke access from your Xodo Sign account settings.

## Example requests

- Which of my documents are still waiting for other people to sign?
- Show me the documents that were completed this month.
- Send a signing reminder for document j6yMcaF2gQAIIQ to signer 1.
- Give me the download link for the final signed PDF of this document.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Xodo Sign server only.

## Tools (13)

### Read only (5)

- `eversign_list_businesses`: List businesses. List the businesses (workspaces) the signed-in account can use, with business\_id, name and whether each is the primary business. Call this first to find a business\_id.
- `eversign_list_documents`: List documents. List documents in a business, filtered by status (for example waiting\_for\_others or completed). Each entry includes document\_hash, title and status flags.
- `eversign_get_document`: Get document or template. Get one document or template in full: signers (with signer ids and status), fields, files, dates and flags. Works for templates too.
- `eversign_list_templates`: List templates. List the templates in a business (active, archived or drafts).
- `eversign_get_final_pdf_url`: Get final PDF link. Get the download link of the final signed PDF of a completed document. Returns the link, not the file. Set audit\_trail to include the audit trail.

### Changes data (4)

- `eversign_send_reminder`: Send signing reminder. Send an email reminder to one signer of a pending document. The signer is emailed at once; a reminder cannot be unsent.
- `eversign_send_from_template`: Send document from template. WRITE: create a document from a template and send it for signing now. Without confirm, it returns a preview and sends nothing. Ask the user before you set confirm to true. Each confirm call creates another document. SMS signer checks and other setup options are not offered. Xodo Sign API: POST /document with template\_id.
- `eversign_cancel_document`: Cancel document. Cancel a pending document: no signer can sign it after this. Cancelling does not delete it.
- `eversign_trash_document`: Move document to trash. Move a document to the trash. Pending documents must be cancelled first, and completed or draft documents must be trashed before deletion.

### Your UsefulAPI plan (4)

- `eversign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eversign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Xodo Sign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eversign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Xodo Sign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eversign_cancel_subscription`: Cancel the paid plan. Cancel every paid Xodo Sign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eversign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Xodo Sign in Claude or ChatGPT?

Check which documents still wait for signers. Get the final signed PDF of a completed document. Review the templates of a business. Send a signing reminder to a signer. Cancel a pending document. Move a finished or draft document to the trash. See [what you can do](https://usefulapi.io/eversign/#uses) for the details.

### Is this an official Xodo Sign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Xodo Sign. The server calls the Xodo Sign API with your own Xodo Sign access, so it sees only the data that your account can see.

### How do I connect Xodo Sign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Xodo Sign by UsefulAPI** and the URL `https://eversign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Xodo Sign** login page: sign in and approve the access. Then turn on **Xodo Sign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http eversign https://eversign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/eversign/#connect).

### How do I connect Xodo Sign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Xodo Sign by UsefulAPI** and the URL `https://eversign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Xodo Sign** login page: sign in and approve the access. Then install **Xodo Sign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Xodo Sign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Xodo Sign account. You sign in to Xodo Sign and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Xodo Sign account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Xodo Sign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Xodo Sign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Xodo Sign at any time.

### Can the AI change my Xodo Sign data?

Yes, if you approve it. 4 of the 9 Xodo Sign tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eversign_usage_status` is free). They do not change the limits of the Xodo Sign API, which still apply. Each subscription covers this Xodo Sign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eversign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eversign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eversign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Xodo Sign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eversign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Xodo Sign MCP server page](https://usefulapi.io/eversign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
