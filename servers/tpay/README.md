# Tpay MCP server

> Read transactions and refunds, list payment channels, summarize totals in Tpay. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tpay).

- Server URL: https://tpay.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tpay/

## Connect Tpay to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tpay by UsefulAPI, URL https://tpay.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tpay%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftpay.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tpay https://tpay.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tpay@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tpay by UsefulAPI' https://tpay.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tpay --url https://tpay.usefulapi.io/mcp`, then `codex mcp login tpay`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tpay by UsefulAPI, URL https://tpay.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tpay by UsefulAPI, URL https://tpay.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tpay.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tpay Open API client ID**, **Tpay Open API client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create credentials in Merchant Panel → Integration → API → Open API Keys. Choose production or sandbox; credentials are separate for each environment. Use a dedicated API key with read-only scope when available. UsefulAPI uses these credentials only to make the read-only Tpay API calls you request.

## Example requests

- List my recent Tpay transactions
- Show the refunds for this transaction
- Summarize transaction totals by month and currency

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tpay server only.

## Tools (11)

### Read only (7)

- `tpay_list_transactions`: List Tpay transactions. List transactions with optional status, date, and pagination filters.
- `tpay_get_transaction`: Get a Tpay transaction. Get transaction details by transaction ID.
- `tpay_list_transaction_refunds`: List refunds for a transaction. List refunds associated with one transaction.
- `tpay_list_refunds`: List Tpay refunds. List refunds with optional payer email, title, context, token, date, and pagination filters. Without context or a card token, Tpay defaults to transactional refunds only; set context=card to list card refunds. Supplying a card token defaults context to card.
- `tpay_get_refund`: Get a Tpay refund. Get refund details by refund ID.
- `tpay_list_payment_channels`: List available Tpay payment channels. List only payment channels Tpay marks as available for this account.
- `tpay_transaction_report`: Summarize Tpay transactions. Sum transaction requested amounts across all returned statuses, including pending and refunded transactions; this is not settled net revenue. Includes transaction counts for a date range (up to 366 days), grouped by day, month, status, or currency. Each row is kept separate by currency; status labels appear when grouped by status. Reads up to 20 pages of up to 100 transactions and reports incomplete when records remain unread. Amounts use the currency's ISO minor-unit scale, returned with its exponent. Tpay API: GET /transactions. No payment or refund actions are performed. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `tpay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tpay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tpay tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tpay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tpay (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tpay_cancel_subscription`: Cancel the paid plan. Cancel every paid Tpay subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tpay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tpay in Claude or ChatGPT?

Find transactions by status or date. Check the refunds of one transaction. Search refunds by payer email or date. Summarize totals by month and currency. Check which payment channels are available. See [what you can do](https://usefulapi.io/tpay/#uses) for the details.

### Is this an official Tpay product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tpay. The server calls the Tpay API with your own Tpay access, so it sees only the data that your account can see.

### How do I connect Tpay to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tpay by UsefulAPI** and the URL `https://tpay.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tpay Open API client ID**, **Tpay Open API client secret** and **Environment**. Then turn on **Tpay by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tpay https://tpay.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tpay/#connect).

### How do I connect Tpay to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tpay by UsefulAPI** and the URL `https://tpay.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tpay Open API client ID**, **Tpay Open API client secret** and **Environment**. Then install **Tpay by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tpay MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tpay Open API client ID**, **Tpay Open API client secret** and **Environment**. See [Before you connect](https://usefulapi.io/tpay/#setup) for where to find them.

### Do I put my Tpay key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tpay Open API client ID**, **Tpay Open API client secret** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tpay credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tpay API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tpay.

### Can the AI change my Tpay data?

All 7 Tpay tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tpay_usage_status` is free). They do not change the limits of the Tpay API, which still apply. Each subscription covers this Tpay server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tpay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tpay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tpay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tpay tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tpay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tpay MCP server page](https://usefulapi.io/tpay/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
