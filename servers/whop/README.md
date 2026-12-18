# Whop MCP server

> Read accounts, products, members, memberships, payments, invoices and reviews in Whop. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Whop).

- Server URL: https://whop.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/whop/

## Connect Whop to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Whop by UsefulAPI, URL https://whop.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Whop%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwhop.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http whop https://whop.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install whop@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Whop by UsefulAPI' https://whop.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add whop --url https://whop.usefulapi.io/mcp`, then `codex mcp login whop`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Whop by UsefulAPI, URL https://whop.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Whop by UsefulAPI, URL https://whop.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://whop.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Whop account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your accounts, products, variants, members, memberships, payments, invoices and reviews. It does not change anything in Whop. You can revoke access any time in your Whop account settings.

## Example requests

- How much revenue did our Whop business take this month, and from which products?
- Which memberships are set to cancel at the end of their current period?
- Show me the reviews with fewer than 3 stars from the last 30 days.
- List the members who joined in the last week and what they bought.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Whop server only.

## Tools (20)

### Read only (16)

- `whop_get_current_user`: Get current user. Return the Whop user the connection acts for (name, username, email, country).
- `whop_list_accounts`: List accounts. List the Whop business accounts the connection can see. Use the returned ids as account\_id in other tools.
- `whop_get_account`: Get account. Return one Whop business account by id (business name, country, capabilities, created date).
- `whop_list_products`: List products. List the products one business sells (name, visibility, price range, created date). Only that account's products are returned.
- `whop_get_product`: Get product. Return one product by id (title, description, visibility, billing type).
- `whop_list_variants`: List variants. List the prices (variants) of one business: billing type, price, visibility, created date. This replaces the deprecated plans list.
- `whop_get_variant`: Get variant. Return one variant (price) by id: billing type, price, currency.
- `whop_list_members`: List members. List one business's members (customers): status, access level, spend, last activity.
- `whop_get_member`: Get member. Return one member by id (name, email, status, access level, total spent).
- `whop_list_memberships`: List memberships. List one business's subscriptions (memberships): status, product, billing period end, cancel-at-period-end flag. Use it for recurring-revenue questions.
- `whop_get_membership`: Get membership. Return one membership by id (status, product, plan, current period, cancel flags).
- `whop_list_payments`: List payments. List payments one business took: amount, currency, status, created date, product. Use created\_after and created\_before for a period.
- `whop_get_payment`: Get payment. Return one payment by id (amount, fees, status, billing reason, product).
- `whop_get_payment_summary`: Get payment summary. Return payment COUNTS for one business over a period, grouped by substatus and by currency. It has no money amounts: use whop\_list\_payments for amounts.
- `whop_list_invoices`: List invoices. List one business's receipt-backed invoices: status, amount, due state, created date. Legacy invoices are excluded, so this is not a complete invoice history.
- `whop_list_reviews`: List reviews. List customer reviews of one business's products: stars, text, product, created date.

### Your UsefulAPI plan (4)

- `whop_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `whop_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Whop tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `whop_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Whop (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `whop_cancel_subscription`: Cancel the paid plan. Cancel every paid Whop subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run whop\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Whop in Claude or ChatGPT?

Check revenue and payment counts for a period. Find memberships set to cancel at period end. Read customer reviews by product. Review the members and what they spent. Check the accounts and products of a business. See [what you can do](https://usefulapi.io/whop/#uses) for the details.

### Is this an official Whop product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Whop. The server calls the Whop API with your own Whop access, so it sees only the data that your account can see.

### How do I connect Whop to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Whop by UsefulAPI** and the URL `https://whop.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Whop** login page: sign in and approve the access. Then turn on **Whop by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http whop https://whop.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/whop/#connect).

### How do I connect Whop to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Whop by UsefulAPI** and the URL `https://whop.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Whop** login page: sign in and approve the access. Then install **Whop by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Whop MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Whop account. You sign in to Whop and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Whop account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Whop credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Whop API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Whop at any time.

### Can the AI change my Whop data?

All 16 Whop tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`whop_usage_status` is free). They do not change the limits of the Whop API, which still apply. Each subscription covers this Whop server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `whop_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `whop_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `whop_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Whop tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `whop_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Whop MCP server page](https://usefulapi.io/whop/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
