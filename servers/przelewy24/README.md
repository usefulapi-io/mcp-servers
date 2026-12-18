# Przelewy24 MCP server

> Look up payments, refunds and settlements; register payment links and refunds in Przelewy24. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Przelewy24).

- Server URL: https://przelewy24.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/przelewy24/

## Connect Przelewy24 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Przelewy24 by UsefulAPI, URL https://przelewy24.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Przelewy24%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprzelewy24.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http przelewy24 https://przelewy24.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install przelewy24@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Przelewy24 by UsefulAPI' https://przelewy24.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add przelewy24 --url https://przelewy24.usefulapi.io/mcp`, then `codex mcp login przelewy24`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Przelewy24 by UsefulAPI, URL https://przelewy24.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Przelewy24 by UsefulAPI, URL https://przelewy24.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://przelewy24.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Account ID (posId)**, **Reports key (API key)** and **CRC key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in the Przelewy24 panel, in the **API integration** settings. The account ID is also in your registration confirmation email. Use the sandbox panel for test payments. Your keys are used only to call the API on your behalf; they are never shown to anyone. The CRC key is checked on the first payment request, not at sign-in.

## Example requests

- Which payments did we receive yesterday, and which are still waiting for the buyer?
- Refund 50 PLN of order 123456 for session shop-7781.
- Which payment methods are available for a 120 PLN order in PLN?
- List the settlement batches from the last 14 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Przelewy24 server only.

## Tools (12)

### Read only (6)

- `przelewy24_check_access`: Check API access. Check that the account ID and reports key are accepted by Przelewy24 for the configured environment. Does not check the CRC key.
- `przelewy24_list_payment_methods`: List payment methods. List the payment methods enabled for the account, optionally for one amount and currency. Use it to choose the method ID for przelewy24\_register\_transaction.
- `przelewy24_get_transaction`: Get a transaction. Get one transaction by your session ID: status, amount, order ID, payment method and dates.
- `przelewy24_get_refunds_for_order`: Get refunds for an order. List the refund requests and their status for one Przelewy24 order ID.
- `przelewy24_list_history`: List transaction history. List the settlement history (batches, transactions, refunds) for a date range of at most 31 days. Dates are YYYYMMDD.
- `przelewy24_get_batch_details`: Get batch details. Get the transactions in one settlement batch. Pass the token from the previous page to read the next page.

### Changes data (2)

- `przelewy24_register_transaction`: Register a payment. Register a new payment and get its payment-page link (redirect the buyer to paymentUrl). The buyer pays on Przelewy24's page. sessionId must be unique. Sign is calculated with the CRC key.
- `przelewy24_refund_transaction`: Refund a transaction. Request a refund of one or more transactions. requestId and refundsUuid must be unique per request. The refund result is sent asynchronously to urlStatus.

### Your UsefulAPI plan (4)

- `przelewy24_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `przelewy24_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Przelewy24 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `przelewy24_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Przelewy24 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `przelewy24_cancel_subscription`: Cancel the paid plan. Cancel every paid Przelewy24 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run przelewy24\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Przelewy24 in Claude or ChatGPT?

Check a payment and the refunds of its order. Confirm API access and list payment methods. Review settlement batches for a period. Send a buyer a payment link. Refund one or more transactions. See [what you can do](https://usefulapi.io/przelewy24/#uses) for the details.

### Is this an official Przelewy24 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Przelewy24. The server calls the Przelewy24 API with your own Przelewy24 access, so it sees only the data that your account can see.

### How do I connect Przelewy24 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Przelewy24 by UsefulAPI** and the URL `https://przelewy24.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment**, **Account ID (posId)**, **Reports key (API key)** and **CRC key**. Then turn on **Przelewy24 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http przelewy24 https://przelewy24.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/przelewy24/#connect).

### How do I connect Przelewy24 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Przelewy24 by UsefulAPI** and the URL `https://przelewy24.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment**, **Account ID (posId)**, **Reports key (API key)** and **CRC key**. Then install **Przelewy24 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Przelewy24 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment**, **Account ID (posId)**, **Reports key (API key)** and **CRC key**. See [Before you connect](https://usefulapi.io/przelewy24/#setup) for where to find them.

### Do I put my Przelewy24 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Account ID (posId)**, **Reports key (API key)** and **CRC key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Przelewy24 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Przelewy24 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Przelewy24.

### Can the AI change my Przelewy24 data?

Yes, if you approve it. 2 of the 8 Przelewy24 tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`przelewy24_usage_status` is free). They do not change the limits of the Przelewy24 API, which still apply. Each subscription covers this Przelewy24 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `przelewy24_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `przelewy24_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `przelewy24_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Przelewy24 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `przelewy24_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Przelewy24 MCP server page](https://usefulapi.io/przelewy24/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
