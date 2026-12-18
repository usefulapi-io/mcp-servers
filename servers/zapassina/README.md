# ZapAssina MCP server

> Send documents for e-signature, track signers, and organize folders in ZapAssina. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ZapAssina).

- Server URL: https://zapassina.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zapassina/

## Connect ZapAssina to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ZapAssina by UsefulAPI, URL https://zapassina.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ZapAssina%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzapassina.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zapassina https://zapassina.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zapassina@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ZapAssina by UsefulAPI' https://zapassina.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zapassina --url https://zapassina.usefulapi.io/mcp`, then `codex mcp login zapassina`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ZapAssina by UsefulAPI, URL https://zapassina.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ZapAssina by UsefulAPI, URL https://zapassina.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zapassina.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ZapAssina API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ZapAssina → **Painel → Integrações**. The token appears only once, when you create it. It is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- List the documents still waiting for signature in the Clientes/2026 folder.
- Create a service contract from our honorarios template for Maria da Silva.
- Move the signed document 3b7e to the Arquivo folder.
- Extend the signing deadline of document 3b7e to 2026-12-01.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ZapAssina server only.

## Tools (19)

### Read only (5)

- `zapassina_list_templates`: List document templates. List the organization's document templates (Word models with {{fields}}). Returns the ZapAssina JSON. File links in the result expire after 60 minutes.
- `zapassina_get_template`: Get a document template. Show one template: its fields (inputs), signers, public link and extra documents. Use the fields before creating a document from it.
- `zapassina_list_documents`: List and search documents. List documents, newest first. Filters combine. Returns the ZapAssina JSON. File links in the result expire after 60 minutes.
- `zapassina_get_document`: Get a document. Show one document: status, signers with their status and signing links, answers, and file links. Returns the ZapAssina JSON. File links in the result expire after 60 minutes.
- `zapassina_list_folders`: List folders. List the document folders with their document counts.

### Changes data (10)

- `zapassina_create_document_from_template`: Create a document from a template. Create a signing document from a template. Fill the template fields with data (de = field name, para = value). Set send\_automatic\_email only when the user asked to send the invitation now. Plan quota applies.
- `zapassina_create_document`: Create a document from a PDF. Send a ready PDF for signature (up to 25 MB). Give exactly one of file (a chat attachment or a public https link), content\_base64 (a small PDF) or url\_pdf (ZapAssina downloads it). Set send\_automatic\_email only when the user asked to send the invitations now. Signature positions: anchors \<\<signer1\>\>, \<\<signer2\>\> and \<\<rubrica1\>\> in the PDF text.
- `zapassina_cancel_document`: Cancel a document. Cancel a document. Signing links stop working at once. This cannot be undone through the API.
- `zapassina_set_document_deadline`: Set or clear a document deadline. Set a new deadline to sign, or clear it (clear\_deadline true). A new deadline reopens an expired document.
- `zapassina_move_document`: Move a document to a folder. Move a document to a folder. Missing folders are created. Use / to remove it from all folders.
- `zapassina_resend_invitation`: Resend signing invitations. Send the signing invitation again to pending signers who can sign now. Pass signer\_token to send to one signer only. This sends a real message to the signer.
- `zapassina_add_signer`: Add a signer to a document. Add a signer to a document that is already sent. The signer joins at the end of the order and gets the invitation at once (or when their turn comes). This sends a real message.
- `zapassina_update_signer`: Update a signer. Correct a signer who has not signed yet. Omitted fields stay as they are. A new email or phone gives a new signing link. Set resend\_invite only when the user asked to send the invitation again.
- `zapassina_remove_signer`: Remove a signer. Remove a signer who has not signed yet. Their signing link stops working. If the others already signed, the document completes.
- `zapassina_create_folder`: Create a folder. Create a document folder. Missing parent levels are created too (up to 5 levels).

### Your UsefulAPI plan (4)

- `zapassina_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zapassina_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ZapAssina tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zapassina_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ZapAssina (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zapassina_cancel_subscription`: Cancel the paid plan. Cancel every paid ZapAssina subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zapassina\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ZapAssina in Claude or ChatGPT?

Send a contract from a template. Check which signers still have to sign. Send a ready PDF for signature. Organize documents in folders. Adjust signers and the signing deadline. See [what you can do](https://usefulapi.io/zapassina/#uses) for the details.

### Is this an official ZapAssina product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ZapAssina. The server calls the ZapAssina API with your own ZapAssina access, so it sees only the data that your account can see.

### How do I connect ZapAssina to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ZapAssina by UsefulAPI** and the URL `https://zapassina.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ZapAssina API token**. Then turn on **ZapAssina by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zapassina https://zapassina.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zapassina/#connect).

### How do I connect ZapAssina to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ZapAssina by UsefulAPI** and the URL `https://zapassina.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ZapAssina API token**. Then install **ZapAssina by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ZapAssina MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ZapAssina API token**. See [Before you connect](https://usefulapi.io/zapassina/#setup) for where to find it.

### Do I put my ZapAssina key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ZapAssina API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ZapAssina credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ZapAssina API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ZapAssina.

### Can the AI change my ZapAssina data?

Yes, if you approve it. 10 of the 15 ZapAssina tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zapassina_usage_status` is free). They do not change the limits of the ZapAssina API, which still apply. Each subscription covers this ZapAssina server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zapassina_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zapassina_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zapassina_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ZapAssina tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zapassina_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ZapAssina MCP server page](https://usefulapi.io/zapassina/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
