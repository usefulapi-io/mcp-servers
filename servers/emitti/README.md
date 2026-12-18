# Emitti MCP server

> Issue, check and cancel NFS-e and NFC-e fiscal notes, and replace NFS-e notes, in Emitti. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Emitti).

- Server URL: https://emitti.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/emitti/

## Connect Emitti to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Emitti by UsefulAPI, URL https://emitti.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Emitti%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Femitti.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http emitti https://emitti.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install emitti@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Emitti by UsefulAPI' https://emitti.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add emitti --url https://emitti.usefulapi.io/mcp`, then `codex mcp login emitti`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Emitti by UsefulAPI, URL https://emitti.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Emitti by UsefulAPI, URL https://emitti.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://emitti.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Emitti API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Emitti dashboard → **API keys**. Use `sk_test_` for the sandbox (no prefeitura, no certificate) or `sk_live_` for real notes. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Issue an NFS-e for R$ 499,90 for our monthly SaaS plan to Acme Ltda, service code 01.05, ISS 2%.
- Has the NFS-e for order 2025-00871 been authorized yet? Give me the note number.
- Cancel NFS-e emi\_8f3a9c2e1b7d4f60 and tell me when the cancellation is done.
- Is Emitti able to issue NFS-e in Campinas and Curitiba right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Emitti server only.

## Tools (13)

### Read only (4)

- `emitti_list_municipios`: List municipalities. Search Brazilian municipalities for NFS-e coverage: whether Emitti issues there now, the status and the SLA.
- `emitti_get_municipio`: Get municipality. Get the NFS-e coverage of one municipality by its IBGE code.
- `emitti_list_nfce_ufs`: List NFC-e states. List the Brazilian states with NFC-e (retail consumer note) coverage and whether Emitti issues there now.
- `emitti_get_emission`: Get emission status. Get the status of one NFS-e or NFC-e emission: QUEUED, PROCESSING, AUTHORIZED, REJECTED, FAILED\_INTERNAL or CANCELED, with the note number and verification code once authorized. Works for both note types.

### Changes data (5)

- `emitti_issue_nfse`: Issue service invoice (NFS-e). Issue a Brazilian service invoice (NFS-e). In production (ambiente producao) this creates a legally valid note with the municipality. The call answers 202 with emissao\_id and status QUEUED; check the result with emitti\_get\_emission.
- `emitti_cancel_nfse`: Cancel service invoice (NFS-e). Cancel an AUTHORIZED NFS-e. The cancellation runs at the municipality and is asynchronous; the result comes by webhook (nfse.canceled) or emitti\_get\_emission.
- `emitti_replace_nfse`: Replace service invoice (NFS-e). Issue a new NFS-e that replaces an earlier one. The old note is cancelled automatically when the new note is authorized. Give the same body as emitti\_issue\_nfse.
- `emitti_issue_nfce`: Issue retail receipt (NFC-e). Issue a Brazilian retail consumer note (NFC-e, model 65) for goods sold to a consumer. The issuer's tax data (state registration, CSC) comes from the Emitti account. Production issuance has legal effect. Default answers 202 with emissao\_id (check with emitti\_get\_emission); sync true answers at once with the note data.
- `emitti_cancel_nfce`: Cancel retail receipt (NFC-e). Cancel an authorized NFC-e. The state tax authority (SEFAZ) records the cancellation, asynchronously. The justificativa must be 15 to 255 characters (a SEFAZ rule).

### Your UsefulAPI plan (4)

- `emitti_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `emitti_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Emitti tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `emitti_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Emitti (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `emitti_cancel_subscription`: Cancel the paid plan. Cancel every paid Emitti subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run emitti\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Emitti in Claude or ChatGPT?

Issue a service invoice (NFS-e). Check whether a note is authorized. Check municipal coverage before issuing. Replace an earlier service invoice. Cancel an NFS-e or an NFC-e. Issue a retail receipt (NFC-e). See [what you can do](https://usefulapi.io/emitti/#uses) for the details.

### Is this an official Emitti product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Emitti. The server calls the Emitti API with your own Emitti access, so it sees only the data that your account can see.

### How do I connect Emitti to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Emitti by UsefulAPI** and the URL `https://emitti.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Emitti API key**. Then turn on **Emitti by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http emitti https://emitti.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/emitti/#connect).

### How do I connect Emitti to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Emitti by UsefulAPI** and the URL `https://emitti.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Emitti API key**. Then install **Emitti by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Emitti MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Emitti API key**. See [Before you connect](https://usefulapi.io/emitti/#setup) for where to find it.

### Do I put my Emitti key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Emitti API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Emitti credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Emitti API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Emitti.

### Can the AI change my Emitti data?

Yes, if you approve it. 5 of the 9 Emitti tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`emitti_usage_status` is free). They do not change the limits of the Emitti API, which still apply. Each subscription covers this Emitti server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `emitti_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `emitti_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `emitti_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Emitti tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `emitti_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Emitti MCP server page](https://usefulapi.io/emitti/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
