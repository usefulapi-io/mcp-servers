# Yousign MCP server

> Read signature requests and signers; create and activate requests, and send reminders in Yousign. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Yousign).

- Server URL: https://yousign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/yousign/

## Connect Yousign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Yousign by UsefulAPI, URL https://yousign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Yousign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyousign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http yousign https://yousign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install yousign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Yousign by UsefulAPI' https://yousign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add yousign --url https://yousign.usefulapi.io/mcp`, then `codex mcp login yousign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Yousign by UsefulAPI, URL https://yousign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Yousign by UsefulAPI, URL https://yousign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://yousign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Yousign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Yousign app under **API → API keys** (Admin or Owner role). Choose the same environment as the key. Your key is used only to call the Yousign API on your behalf; it is never shown to anyone. Activating a request sends real signing emails.

## Example requests

- Which signature requests are still waiting for a signature, and who has not signed yet?
- Create a draft signature request for the new supplier contract from our template and add two signers.
- Send a reminder to the signer of the NDA that has been pending for a week.
- Show me the audit trail of the last signature on the lease agreement.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Yousign server only.

## Tools (18)

### Read only (9)

- `yousign_list_signature_requests`: List signature requests. List signature requests (contracts sent for e-signature) with their status, name, signers count and dates. Filter by status, name text, workspace or external id. Use the returned next\_cursor to read more.
- `yousign_get_signature_request`: Get signature request. Get one signature request with its status, dates, delivery mode, signers, approvers and labels.
- `yousign_list_signers`: List signers. List the signers of a signature request with each signer's status (notified, signed, declined and so on) and signature level.
- `yousign_get_signer`: Get signer. Get one signer of a signature request: name, email, status and signature details.
- `yousign_list_documents`: List documents. List the documents attached to a signature request (name, id, page count, status). The file content is not returned.
- `yousign_get_signer_audit_trail`: Get signer audit trail. Get the audit trail (JSON) of one signer: the events of the signing process with their times. Only possible once the signer has signed.
- `yousign_list_templates`: List templates. List the templates of the organization. A template holds documents and fields that a new signature request can start from.
- `yousign_get_template`: Get template. Get one template: its name, documents and fields.
- `yousign_list_workspaces`: List workspaces. List the workspaces of the organization. Use a workspace id to filter signature requests or to create one in that workspace.

### Changes data (5)

- `yousign_create_signature_request`: Create signature request (draft). Create a new signature request as a DRAFT. It sends nothing: add signers, then activate it to send the emails. Optionally start from a template\_id.
- `yousign_add_signer`: Add signer. Add a signer to a draft signature request. The signer gets no email until the request is activated.
- `yousign_activate_signature_request`: Activate signature request. Activate a draft signature request. This SENDS the signing emails to every signer. Call only after the user confirms the signers and the document.
- `yousign_send_signer_reminder`: Send signer reminder. Send a reminder email to one signer who has not signed yet. Sends an email to a real person.
- `yousign_cancel_signature_request`: Cancel signature request. Cancel a signature request. Signers can no longer sign it. Use it only when the user asks to cancel.

### Your UsefulAPI plan (4)

- `yousign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `yousign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Yousign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `yousign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Yousign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `yousign_cancel_subscription`: Cancel the paid plan. Cancel every paid Yousign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run yousign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Yousign in Claude or ChatGPT?

Track signature requests waiting for signers. Read the audit trail of a signed contract. Create a draft request from a template. Activate a draft to send the signing emails. Send a reminder to a pending signer. See [what you can do](https://usefulapi.io/yousign/#uses) for the details.

### Is this an official Yousign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Yousign. The server calls the Yousign API with your own Yousign access, so it sees only the data that your account can see.

### How do I connect Yousign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Yousign by UsefulAPI** and the URL `https://yousign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment** and **Yousign API key**. Then turn on **Yousign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http yousign https://yousign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/yousign/#connect).

### How do I connect Yousign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Yousign by UsefulAPI** and the URL `https://yousign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment** and **Yousign API key**. Then install **Yousign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Yousign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment** and **Yousign API key**. See [Before you connect](https://usefulapi.io/yousign/#setup) for where to find them.

### Do I put my Yousign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Yousign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Yousign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Yousign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Yousign.

### Can the AI change my Yousign data?

Yes, if you approve it. 5 of the 14 Yousign tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`yousign_usage_status` is free). They do not change the limits of the Yousign API, which still apply. Each subscription covers this Yousign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `yousign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `yousign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `yousign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Yousign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `yousign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Yousign MCP server page](https://usefulapi.io/yousign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
