# freee MCP server

> Read deals, invoices, manual journals, bank lines and reports; create partners and deals in freee. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by freee).

- Server URL: https://freee.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/freee/

## Connect freee to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name freee by UsefulAPI, URL https://freee.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=freee%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffreee.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http freee https://freee.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install freee@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'freee by UsefulAPI' https://freee.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add freee --url https://freee.usefulapi.io/mcp`, then `codex mcp login freee`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name freee by UsefulAPI, URL https://freee.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name freee by UsefulAPI, URL https://freee.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://freee.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own freee app's client ID and secret, then sign in with your freee account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the app in freee: open **app.secure.freee.co.jp/developers/applications** and create a new app. Choose the **private app** type (プライベートアプリ, for your own company). Set the callback URL to **https://freee.usefulapi.io/callback** and allow the permissions this server needs (read and write for the data you use). Then enter the app's client ID and client secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your freee access.

This server reads your accounting data (partners, account items, tax codes, deals, invoices, manual journals, bank statement lines and reports) and creates partners and deals when you ask it to. It never deletes anything and never records payments. It can see only what your freee user can see. You can revoke access any time in freee.

## Example requests

- Which partners have unsettled deals, and how much is due from each?
- Show the profit and loss statement for this fiscal year.
- List the bank statement lines of my main account for last month.
- Create an expense deal for the 3,000 yen office supplies from Partner X, tax code 2.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this freee server only.

## Tools (24)

### Read only (18)

- `freee_list_companies`: List companies. Companies (freee 事業所) returned for this sign-in, with id, name and the user's role. The accounting tools use the company chosen at sign-in; another company needs a new sign-in.
- `freee_get_current_user`: Get the signed-in user. The freee user who authorized this server: id, name and email.
- `freee_list_users`: List company users. Users of the company.
- `freee_list_account_items`: List account items. Account items (勘定科目) of the company, optionally filtered by a keyword. Use their ids in deals and manual journals.
- `freee_list_tax_codes`: List tax codes. Tax codes (税区分) of the company: code, name and availability. Use a code value as tax\_code in freee\_create\_deal.
- `freee_list_partners`: List partners. Business partners (取引先) of the company.
- `freee_get_partner`: Get a partner. One partner (取引先) by id, with its address and bank details.
- `freee_list_items`: List items. Items (品目) of the company: products and services used on deal lines.
- `freee_list_sections`: List sections. Sections (部門) of the company.
- `freee_list_tags`: List memo tags. Memo tags (メモタグ) of the company.
- `freee_list_walletables`: List bank accounts and wallets. Bank accounts, credit cards and wallets (口座) with optional balances. Use their ids for statements and payments.
- `freee_list_deals`: List deals. Deals (取引: income or expense) with status and amounts. Filter by type, settlement status, partner and issue date.
- `freee_get_deal`: Get a deal. One deal (取引) by id, with its lines, tax and payments.
- `freee_list_invoices`: List invoices. Invoices (請求書) of the company in every status, with payment state. Use invoice\_status to filter (for example approved).
- `freee_list_manual_journals`: List manual journals. Manual journal entries (振替伝票) by issue date, account item or partner.
- `freee_list_wallet_statements`: List bank statement lines. Lines of a bank account, credit card or wallet statement (口座明細) for a date range.
- `freee_get_balance_sheet`: Get the balance sheet. Trial balance sheet (貸借対照表) for a period.
- `freee_get_profit_and_loss`: Get the profit and loss statement. Trial profit and loss statement (損益計算書) for a period.

### Changes data (2)

- `freee_create_partner`: Create a partner. Create a business partner (取引先) in the company. Existing partners are not changed.
- `freee_create_deal`: Create a deal. Create an income or expense deal (取引) with one or more lines. The deal starts unsettled: no payment is recorded. Use freee\_list\_tax\_codes and freee\_list\_account\_items for ids.

### Your UsefulAPI plan (4)

- `freee_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `freee_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the freee tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `freee_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for freee (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `freee_cancel_subscription`: Cancel the paid plan. Cancel every paid freee subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run freee\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with freee in Claude or ChatGPT?

Review unsettled income and expense deals. Read the profit and loss and balance sheet. List bank statement lines for a date range. Review invoices and manual journal entries. Create an expense deal for a supplier. See [what you can do](https://usefulapi.io/freee/#uses) for the details.

### Is this an official freee product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by freee. The server calls the freee API with your own freee access, so it sees only the data that your account can see.

### How do I connect freee to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **freee by UsefulAPI** and the URL `https://freee.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **freee** app's client ID and secret, then sign in and approve the access. Then turn on **freee by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http freee https://freee.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/freee/#connect).

### How do I connect freee to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **freee by UsefulAPI** and the URL `https://freee.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **freee** app's client ID and secret, then sign in and approve the access. Then install **freee by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted freee MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own freee API app (see [Before you connect](https://usefulapi.io/freee/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A freee account with API access and your own freee API app (its client ID and secret). See [Before you connect](https://usefulapi.io/freee/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own freee app's client ID and secret, then sign in with your freee account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my freee credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the freee API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in freee at any time.

### Can the AI change my freee data?

Yes, if you approve it. 2 of the 20 freee tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`freee_usage_status` is free). They do not change the limits of the freee API, which still apply. Each subscription covers this freee server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `freee_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `freee_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `freee_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a freee tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `freee_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [freee MCP server page](https://usefulapi.io/freee/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
