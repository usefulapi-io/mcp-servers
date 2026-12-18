# Authorize.Net MCP server

> Read settlement batches, transactions, customer profile IDs and daily totals in Authorize.Net. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Authorize.Net).

- Server URL: https://authorize-net.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/authorize-net/

## Connect Authorize.Net to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Authorize.Net by UsefulAPI, URL https://authorize-net.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Authorize.Net%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fauthorize-net.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http authorize-net https://authorize-net.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install authorize-net@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Authorize.Net by UsefulAPI' https://authorize-net.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add authorize-net --url https://authorize-net.usefulapi.io/mcp`, then `codex mcp login authorize-net`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Authorize.Net by UsefulAPI, URL https://authorize-net.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Authorize.Net by UsefulAPI, URL https://authorize-net.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://authorize-net.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Login ID**, **Transaction Key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate API credentials in the Authorize.Net Merchant Interface under Account → Settings → Security Settings → General Security Settings → API Credentials and Keys. Use sandbox credentials with Sandbox, production credentials with Production. These credentials authorize access to your payment gateway account; keep them secure and use this integration only with accounts you control.

## Example requests

- Show me yesterday's settled batches and their transaction counts.
- Summarize gross settled transaction amounts by settlement day for the last month.
- Look up transaction 123456789 and explain its current status.
- List the customer profile IDs in my account.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Authorize.Net server only.

## Tools (9)

### Read only (5)

- `authorize_net_list_settled_batches`: List settled batches. List settlement batches for a date range (maximum 31 days per call). Authorize.Net API: getSettledBatchListRequest.
- `authorize_net_list_batch_transactions`: List transactions in a batch. Read one page of transaction summaries in a settlement batch. Page size is at most 1000; offset is a 1-based page number. Authorize.Net API: getTransactionListRequest.
- `authorize_net_get_transaction_details`: Get transaction details. Get details for one transaction ID, including its status, amounts, order, masked payment summary, and related customer. Authorize.Net API: getTransactionDetailsRequest.
- `authorize_net_list_customer_profile_ids`: List customer profile IDs. Read the vendor's complete customer profile ID list, then return one local page. Use next\_offset until it is null; this prevents a large account's IDs from being silently truncated. Authorize.Net API: getCustomerProfileIdsRequest.
- `authorize_net_settled_transactions_report`: Settled transactions report. Compute daily settlement totals from the merchant's batches. Reads batches and transaction pages over at most 366 calendar dates. Groups by batch settlementTimeUTC, counts settledSuccessfully rows with a valid settlement date, and sums valid settleAmount (or amount if absent) values in integer cents; rows with missing dates are excluded and rows with missing amounts count but add no cents. This gross settled amount is not net sales and does not subtract refunds; rows are sorted by amount, highest first. API transaction summaries do not return a currency field, so the report labels amounts as the merchant account currency. Pro+ computes across all matching records; output is capped by limit (default 100, maximum 500), with rows\_left\_out showing omitted daily rows. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `authorize_net_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `authorize_net_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Authorize.Net tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `authorize_net_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Authorize.Net (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `authorize_net_cancel_subscription`: Cancel the paid plan. Cancel every paid Authorize.Net subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run authorize\_net\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Authorize.Net in Claude or ChatGPT?

Review the settled batches of a day. Look up one transaction and its status. Report the daily gross settled totals. List all customer profile IDs in the account. See [what you can do](https://usefulapi.io/authorize-net/#uses) for the details.

### Is this an official Authorize.Net product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Authorize.Net. The server calls the Authorize.Net API with your own Authorize.Net access, so it sees only the data that your account can see.

### How do I connect Authorize.Net to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Authorize.Net by UsefulAPI** and the URL `https://authorize-net.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Login ID**, **Transaction Key** and **Environment**. Then turn on **Authorize.Net by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http authorize-net https://authorize-net.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/authorize-net/#connect).

### How do I connect Authorize.Net to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Authorize.Net by UsefulAPI** and the URL `https://authorize-net.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Login ID**, **Transaction Key** and **Environment**. Then install **Authorize.Net by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Authorize.Net MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Login ID**, **Transaction Key** and **Environment**. See [Before you connect](https://usefulapi.io/authorize-net/#setup) for where to find them.

### Do I put my Authorize.Net key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Login ID**, **Transaction Key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Authorize.Net credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Authorize.Net API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Authorize.Net.

### Can the AI change my Authorize.Net data?

All 5 Authorize.Net tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`authorize_net_usage_status` is free). They do not change the limits of the Authorize.Net API, which still apply. Each subscription covers this Authorize.Net server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `authorize_net_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `authorize_net_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `authorize_net_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Authorize.Net tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `authorize_net_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Authorize.Net MCP server page](https://usefulapi.io/authorize-net/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
