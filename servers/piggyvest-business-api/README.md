# PiggyVest Business MCP server

> Read wallets and transactions, check payees, and send or schedule transfers in PiggyVest Business. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PiggyVest Business).

- Server URL: https://piggyvest-business-api.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/piggyvest-business-api/

## Connect PiggyVest Business to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PiggyVest Business by UsefulAPI, URL https://piggyvest-business-api.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PiggyVest%20Business%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpiggyvest-business-api.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http piggyvest-business-api https://piggyvest-business-api.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install piggyvest-business-api@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PiggyVest Business by UsefulAPI' https://piggyvest-business-api.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add piggyvest-business-api --url https://piggyvest-business-api.usefulapi.io/mcp`, then `codex mcp login piggyvest-business-api`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PiggyVest Business by UsefulAPI, URL https://piggyvest-business-api.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PiggyVest Business by UsefulAPI, URL https://piggyvest-business-api.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://piggyvest-business-api.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PiggyVest Business secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the PiggyVest Business dashboard under **API keys**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List our PiggyVest API wallets and their balances.
- Show the transactions from last week that failed.
- Check the name on account 0123456789 at bank code 058 before we pay it.
- Show the interest accrued on wallet f3ac0937 this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PiggyVest Business server only.

## Tools (21)

### Read only (10)

- `piggyvest_list_wallets`: List API wallets. List the business's API wallets with the total balance (kobo) and a page of wallets. Good first call to find wallet ids.
- `piggyvest_get_wallet`: Get a wallet. Get one wallet: name, status, balance (kobo), interest rates and virtual account id.
- `piggyvest_get_wallet_accounts`: Get wallet funding accounts. List the bank account numbers that fund a wallet (virtual accounts with bank names).
- `piggyvest_get_wallet_interest`: Get wallet interest accruals. List stored interest accruals for a wallet over a date range (defaults to the current calendar month).
- `piggyvest_list_banks`: List supported banks. List the banks supported for transfers, with each bank's code. Use the code as bankCode in piggyvest\_transfer\_to\_bank.
- `piggyvest_name_enquiry`: Resolve an account name. Check the account holder name for a bank account before a transfer. Use it to confirm the payee.
- `piggyvest_get_transaction_status`: Check a transaction by reference. Check the status (success, pending or failed) of a transfer by the reference you sent. Use it after a transfer to confirm the final result.
- `piggyvest_get_transaction`: Get a transaction. Get one transaction by its PiggyVest id: amount, fee, status, wallets and balances after the move.
- `piggyvest_list_transactions`: List transactions. List the business's transactions, newest first, with filters for wallet, status, direction, category and dates.
- `piggyvest_list_customers`: List customers. List the customers created through this API, with optional filters by your own id or the PiggyVest customer id.

### Changes data (7)

- `piggyvest_create_wallet`: Create an API wallet. Create a new API wallet for a customer. Creation is asynchronous: the reply is only a wallet id, and the wallet is ready after a few minutes.
- `piggyvest_create_customer`: Create a customer. Create a business customer and its default wallet. Sends personal identity data (BVN) to PiggyVest for verification: send only what the customer agreed to share.
- `piggyvest_reserve_account`: Reserve a virtual account. Reserve a bank account number for a wallet. A regular account stays active; a disposable account expires after the expiry minutes.
- `piggyvest_transfer_between_wallets`: Transfer between wallets. MOVES MONEY: transfer kobo from one of this business's wallets to another. Needs confirm=true. The reply is 202 (processing): check the result with piggyvest\_get\_transaction\_status. Do not retry with the same reference; check it first.
- `piggyvest_transfer_to_bank`: Transfer to a bank account. MOVES MONEY: send kobo from a wallet to an external bank account. Call piggyvest\_name\_enquiry first. Needs confirm=true. The reply is 202 (processing): check the result with piggyvest\_get\_transaction\_status. Do not retry with the same reference; check it first.
- `piggyvest_schedule_payment`: Schedule a payment. SCHEDULES A FUTURE PAYMENT: a one-time or recurring transfer from a wallet to a wallet or bank account. Needs confirm=true. Cancel it later with piggyvest\_set\_schedule\_payment\_active.
- `piggyvest_set_schedule_payment_active`: Cancel or reactivate a scheduled payment. Set a scheduled payment active or inactive. is\_active=false cancels it (no more runs). is\_active=true reactivates it and needs confirm=true. A payment whose end date has passed cannot be reactivated.

### Your UsefulAPI plan (4)

- `piggyvest_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `piggyvest_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PiggyVest Business tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `piggyvest_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PiggyVest Business (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `piggyvest_cancel_subscription`: Cancel the paid plan. Cancel every paid PiggyVest Business subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run piggyvest\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PiggyVest Business in Claude or ChatGPT?

Check wallet balances and funding accounts. Trace transactions and their status. Check the payee name before a bank transfer. Pay a bank account. Schedule or cancel a recurring payment. See [what you can do](https://usefulapi.io/piggyvest-business-api/#uses) for the details.

### Is this an official PiggyVest Business product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PiggyVest Business. The server calls the PiggyVest Business API with your own PiggyVest Business access, so it sees only the data that your account can see.

### How do I connect PiggyVest Business to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PiggyVest Business by UsefulAPI** and the URL `https://piggyvest-business-api.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PiggyVest Business secret key**. Then turn on **PiggyVest Business by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http piggyvest-business-api https://piggyvest-business-api.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/piggyvest-business-api/#connect).

### How do I connect PiggyVest Business to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PiggyVest Business by UsefulAPI** and the URL `https://piggyvest-business-api.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PiggyVest Business secret key**. Then install **PiggyVest Business by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PiggyVest Business MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PiggyVest Business secret key**. See [Before you connect](https://usefulapi.io/piggyvest-business-api/#setup) for where to find it.

### Do I put my PiggyVest Business key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PiggyVest Business secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PiggyVest Business credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PiggyVest Business API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PiggyVest Business.

### Can the AI change my PiggyVest Business data?

Yes, if you approve it. 7 of the 17 PiggyVest Business tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`piggyvest_usage_status` is free). They do not change the limits of the PiggyVest Business API, which still apply. Each subscription covers this PiggyVest Business server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `piggyvest_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `piggyvest_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `piggyvest_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PiggyVest Business tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `piggyvest_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PiggyVest Business MCP server page](https://usefulapi.io/piggyvest-business-api/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
