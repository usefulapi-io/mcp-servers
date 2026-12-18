# Wallee MCP server

> Search transactions, refunds and payment links; summarize payment activity in Wallee. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wallee).

- Server URL: https://wallee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wallee/

## Connect Wallee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wallee by UsefulAPI, URL https://wallee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wallee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwallee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wallee https://wallee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wallee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wallee by UsefulAPI' https://wallee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wallee --url https://wallee.usefulapi.io/mcp`, then `codex mcp login wallee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wallee by UsefulAPI, URL https://wallee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wallee by UsefulAPI, URL https://wallee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wallee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application user ID**, **Application user authentication key** and **Wallee space ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Wallee, create an application user with only the permissions you need and copy its ID and authentication key. Find the space ID in your Wallee space. The key is used to sign API requests and is never displayed to other users.

## Example requests

- Show me our latest payment transactions.
- Find failed payments from today.
- Look up transaction 123456789.
- Summarize recent payment activity in EUR.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wallee server only.

## Tools (9)

### Read only (5)

- `wallee_search_transactions`: Search transactions. Search Wallee payment transactions. Supports Wallee's documented query syntax, such as state:FAILED or currency:EUR.
- `wallee_get_transaction`: Get a transaction. Retrieve one payment transaction by ID.
- `wallee_search_refunds`: Search refunds. Search refunds in the connected Wallee space using Wallee's documented query syntax.
- `wallee_search_payment_links`: Search payment links. Search payment links in the connected Wallee space.
- `wallee_payment_activity_report`: Payment activity report. Summarize Wallee transactions created during inclusive UTC calendar dates (maximum 366 days), grouped by state or month. Filters to one currency, sums authorization amounts in that currency's minor units, and reads up to 25 pages of 100 transactions. Multi-page scans are best-effort because Wallee uses offset pagination. GET /api/v2.0/payment/transactions/search and GET /api/v2.0/currencies/{code}. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `wallee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wallee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wallee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wallee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wallee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wallee_cancel_subscription`: Cancel the paid plan. Cancel every paid Wallee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wallee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wallee in Claude or ChatGPT?

Find failed or recent payments. Summarize payment activity in one currency. Check refunds and payment links. See [what you can do](https://usefulapi.io/wallee/#uses) for the details.

### Is this an official Wallee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wallee. The server calls the Wallee API with your own Wallee access, so it sees only the data that your account can see.

### How do I connect Wallee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wallee by UsefulAPI** and the URL `https://wallee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application user ID**, **Application user authentication key** and **Wallee space ID**. Then turn on **Wallee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wallee https://wallee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wallee/#connect).

### How do I connect Wallee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wallee by UsefulAPI** and the URL `https://wallee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application user ID**, **Application user authentication key** and **Wallee space ID**. Then install **Wallee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wallee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application user ID**, **Application user authentication key** and **Wallee space ID**. See [Before you connect](https://usefulapi.io/wallee/#setup) for where to find them.

### Do I put my Wallee key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application user ID**, **Application user authentication key** and **Wallee space ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wallee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wallee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wallee.

### Can the AI change my Wallee data?

All 5 Wallee tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wallee_usage_status` is free). They do not change the limits of the Wallee API, which still apply. Each subscription covers this Wallee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wallee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wallee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wallee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wallee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wallee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wallee MCP server page](https://usefulapi.io/wallee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
