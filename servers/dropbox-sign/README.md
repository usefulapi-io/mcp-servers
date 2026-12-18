# Dropbox Sign MCP server

> Hosted MCP server for Dropbox Sign — signature requests, templates, and account for AI agents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dropbox Sign).

- Server URL: https://dropbox-sign.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dropbox-sign/

## Connect Dropbox Sign to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dropbox Sign by UsefulAPI, URL https://dropbox-sign.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dropbox%20Sign%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdropbox-sign.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dropbox-sign https://dropbox-sign.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dropbox-sign@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dropbox Sign by UsefulAPI' https://dropbox-sign.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dropbox-sign --url https://dropbox-sign.usefulapi.io/mcp`, then `codex mcp login dropbox-sign`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dropbox Sign by UsefulAPI, URL https://dropbox-sign.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dropbox Sign by UsefulAPI, URL https://dropbox-sign.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dropbox-sign.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dropbox Sign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Dropbox Sign → **Settings → API → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which signature requests are still waiting on signers?
- Show the signing status and signers on my latest signature request.
- List my saved templates for sending contracts.
- Show which signers are still waiting to sign my latest contract.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Dropbox Sign server only.

## Tools (14)

### Read only (7)

- `dropbox_sign_get_account`: Get account. Get info about the API-key owner's Dropbox Sign account (id, email, quotas, plan).
- `dropbox_sign_get_team`: Get team. Get the caller's team, including its members and invited members.
- `dropbox_sign_list_signature_requests`: List signature requests. List signature requests the account can access, newest first. Paginated.
- `dropbox_sign_get_signature_request`: Get signature request. Get the status and details of a single signature request by id.
- `dropbox_sign_get_signed_files_url`: Get signed files URL. Get a temporary URL to download the signed document(s) for a signature request.
- `dropbox_sign_list_templates`: List templates. List reusable templates the account can access. Paginated.
- `dropbox_sign_get_template`: Get template. Get a single template's fields, roles, and metadata by id.

### Changes data (3)

- `dropbox_sign_send_with_template`: Send signature request from template. Sends a signature request built from template(s) to the given signers. When test\_mode is true (default) it does NOT send real emails; set test\_mode=false to send a REAL, legally-binding signature request.
- `dropbox_sign_cancel_signature_request`: Cancel signature request. Cancels an incomplete signature request. Destructive — signers can no longer sign.
- `dropbox_sign_remind_signature_request`: Remind signature request. Sends a reminder email to a signer for a pending signature request.

### Your UsefulAPI plan (4)

- `dropbox_sign_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dropbox_sign_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dropbox Sign tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dropbox_sign_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dropbox Sign (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dropbox_sign_cancel_subscription`: Cancel the paid plan. Cancel every paid Dropbox Sign subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dropbox\_sign\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dropbox Sign in Claude or ChatGPT?

See which signature requests are still waiting. Get the signed files of a finished request. Review your templates, their roles and fields. Remind a signer or cancel a pending request. Send a contract from a template to signers. See [what you can do](https://usefulapi.io/dropbox-sign/#uses) for the details.

### Is this an official Dropbox Sign product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dropbox Sign. The server calls the Dropbox Sign API with your own Dropbox Sign access, so it sees only the data that your account can see.

### How do I connect Dropbox Sign to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dropbox Sign by UsefulAPI** and the URL `https://dropbox-sign.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dropbox Sign API key**. Then turn on **Dropbox Sign by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dropbox-sign https://dropbox-sign.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dropbox-sign/#connect).

### How do I connect Dropbox Sign to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dropbox Sign by UsefulAPI** and the URL `https://dropbox-sign.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dropbox Sign API key**. Then install **Dropbox Sign by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dropbox Sign MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dropbox Sign API key**. See [Before you connect](https://usefulapi.io/dropbox-sign/#setup) for where to find it.

### Do I put my Dropbox Sign key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dropbox Sign API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dropbox Sign credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dropbox Sign API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dropbox Sign.

### Can the AI change my Dropbox Sign data?

Yes, if you approve it. 3 of the 10 Dropbox Sign tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dropbox_sign_usage_status` is free). They do not change the limits of the Dropbox Sign API, which still apply. Each subscription covers this Dropbox Sign server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dropbox_sign_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dropbox_sign_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dropbox_sign_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dropbox Sign tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dropbox_sign_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dropbox Sign MCP server page](https://usefulapi.io/dropbox-sign/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
