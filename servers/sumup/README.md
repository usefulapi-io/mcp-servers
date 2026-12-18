# SumUp MCP server

> Read payments, transactions, payouts, sales, receipts and card readers in SumUp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SumUp).

- Server URL: https://sumup.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sumup/

## Connect SumUp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SumUp by UsefulAPI, URL https://sumup.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SumUp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsumup.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sumup https://sumup.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sumup@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SumUp by UsefulAPI' https://sumup.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sumup --url https://sumup.usefulapi.io/mcp`, then `codex mcp login sumup`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SumUp by UsefulAPI, URL https://sumup.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SumUp by UsefulAPI, URL https://sumup.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sumup.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SumUp secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in SumUp Dashboard → **Settings → For Developers → Toolkit → API Keys**. Use a secret key, not the public key. Your key is used only to call the SumUp API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What payouts did we receive in October, and when did they land?
- Show me the successful transactions from yesterday over 100 EUR.
- Is our front-desk card reader online right now?
- Find the receipt for transaction TAB1B2C3D4.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SumUp server only.

## Tools (22)

### Read only (18)

- `sumup_list_memberships`: List memberships. List the merchant accounts and resources this API key can access, with roles and status. Use it first to find merchant codes.
- `sumup_get_merchant`: Get merchant profile. Get a merchant's profile: company, country, default currency and locale, and whether it is a sandbox.
- `sumup_list_persons`: List merchant persons. List the persons (owners, directors, representatives) recorded for a merchant.
- `sumup_list_members`: List merchant members. List the staff members of a merchant account, with status and roles.
- `sumup_list_roles`: List merchant roles. List the roles and their permissions defined for a merchant account.
- `sumup_list_checkouts`: List checkouts. List checkouts (payment requests) for the API key's merchant, optionally by checkout reference.
- `sumup_get_checkout`: Get a checkout. Get one checkout: amount, currency, status, reference, linked transaction and customer.
- `sumup_get_payment_methods`: List available payment methods. List the payment methods a merchant can accept for an amount and currency.
- `sumup_list_transactions`: List transactions. List a merchant's transaction history, newest or oldest first, optionally in a time window.
- `sumup_get_transaction`: Get a transaction. Get one transaction by its id or transaction code.
- `sumup_get_receipt`: Get a receipt. Get the receipt details for a transaction.
- `sumup_list_payouts`: List payouts. List a merchant's payouts and payout deductions (refunds, chargebacks, returns, adjustments) between two dates. Each record has a type.
- `sumup_list_sales`: List sales. List point-of-sale sales for a merchant, one page at a time. Pass the returned pagination token to get the next page.
- `sumup_get_sale`: Get a sale. Get one point-of-sale sale: items, prices, payments and state.
- `sumup_list_readers`: List card readers. List the card readers (terminals) registered to a merchant, with name and device details.
- `sumup_get_reader`: Get a card reader. Get one card reader: name, status, device and metadata.
- `sumup_get_reader_status`: Get a card reader's status. Get one card reader's connection status (ONLINE or OFFLINE), device state, battery and last activity.
- `sumup_get_customer`: Get a customer. Get one saved customer and their personal details.

### Your UsefulAPI plan (4)

- `sumup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sumup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SumUp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sumup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SumUp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sumup_cancel_subscription`: Cancel the paid plan. Cancel every paid SumUp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sumup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SumUp in Claude or ChatGPT?

Check payouts and deductions for a period. Look up a transaction and its receipt. Check a checkout and the payment methods. Check whether a card reader is online. Review point-of-sale sales. Review staff members and roles. See [what you can do](https://usefulapi.io/sumup/#uses) for the details.

### Is this an official SumUp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SumUp. The server calls the SumUp API with your own SumUp access, so it sees only the data that your account can see.

### How do I connect SumUp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SumUp by UsefulAPI** and the URL `https://sumup.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SumUp secret API key**. Then turn on **SumUp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sumup https://sumup.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sumup/#connect).

### How do I connect SumUp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SumUp by UsefulAPI** and the URL `https://sumup.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SumUp secret API key**. Then install **SumUp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SumUp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SumUp secret API key**. See [Before you connect](https://usefulapi.io/sumup/#setup) for where to find it.

### Do I put my SumUp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SumUp secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SumUp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SumUp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SumUp.

### Can the AI change my SumUp data?

All 18 SumUp tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sumup_usage_status` is free). They do not change the limits of the SumUp API, which still apply. Each subscription covers this SumUp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sumup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sumup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sumup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SumUp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sumup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SumUp MCP server page](https://usefulapi.io/sumup/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
