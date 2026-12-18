# Gift Up! MCP server

> Read Gift Up! gift cards, orders, items, promotions and transactions (read-only, codes masked). A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gift Up!).

- Server URL: https://gift-up.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gift-up/

## Connect Gift Up! to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gift Up! by UsefulAPI, URL https://gift-up.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gift%20Up!%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgift-up.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gift-up https://gift-up.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gift-up@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gift Up! by UsefulAPI' https://gift-up.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gift-up --url https://gift-up.usefulapi.io/mcp`, then `codex mcp login gift-up`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gift Up! by UsefulAPI, URL https://gift-up.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gift Up! by UsefulAPI, URL https://gift-up.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gift-up.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gift Up API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Gift Up → **Settings → Integrations → API keys**. A Gift Up key has broad privileges, but this server only reads: it never redeems, tops up, voids or issues gift cards. Your key is used only to call the Gift Up API on your behalf; it is never shown to anyone.

## Example requests

- How many gift cards did we sell this month and for how much?
- Show the latest gift card orders, newest first.
- Which gift cards still have a balance left?
- Which promotions do we currently have running at checkout?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Gift Up! server only.

## Tools (17)

### Read only (13)

- `giftup_get_company`: Get company. The Gift Up account this API key belongs to: id, name, currency, whether onboarding is complete and whether the checkout is live.
- `giftup_list_gift_cards`: List gift cards. List gift cards with balance, status flags (canBeRedeemed, hasExpired, notYetValid, isVoided), title, recipient, expiry and the order they came from. Codes are MASKED (at least 6 characters stay hidden); to see one card in full (code and ledger) use giftup\_get\_gift\_card with its code. Filter by state, creation/update time, order, SKU, recipient/purchaser email or payment transaction id.
- `giftup_get_gift_card`: Get gift card. One gift card by its code: balance (remainingValue / remainingUnits), status flags, expiry, recipient, order, fulfilment and the full ledger of events (created, redeemed, topped up, voided). Returns the code in full because you asked for this card by code; do not repeat it elsewhere. Read-only: it never redeems or changes the card.
- `giftup_list_orders`: List orders. List orders (the purchases that created gift cards), newest first: order number, purchaser, revenue, tip, fees, discount, applied promotions, source, notes, metadata and payment provider. Filter by creation time, purchaser email or source.
- `giftup_get_order`: Get order. One order by id: totals, purchaser, promotions, custom fields, sales taxes, notes, metadata and payment provider.
- `giftup_list_items`: List items. List the gift card products on sale (items): name, price, value, price type, availability window, group, stock level, per-order limit, SKU and terms. Pre-generated codes are reduced to a count and masked tails. Optionally only one group.
- `giftup_get_item`: Get item. One item (gift card product) by id. Pre-generated codes are reduced to a count and masked tails.
- `giftup_list_item_groups`: List item groups. List item groups (the sections that organize items in the checkout): id, name, description, sort order, auto-expand.
- `giftup_get_item_group`: Get item group. One item group by id.
- `giftup_list_locations`: List locations. List the locations (stores) of the account; their ids filter and label report transactions.
- `giftup_list_promotions`: List promotions. List promotions (checkout discounts and bonus credit): name, published/stopped dates, benefits (percentage and fixed discounts, extra credit), usage counts and revenue, limitations and triggers (items, groups, spend and quantity thresholds, promo code). Read-only.
- `giftup_list_transactions`: List report transactions. The immutable financial transaction log: OrderPlaced (income, fees, tip), GiftCardCreated, CreditAdded, Redeemed, Expired, Unexpired, Voided, Reactivated, with who, where, reason, Gift Up fee and the value change. Gift card codes are MASKED (at least 6 characters stay hidden). Filter by time range, event type, user email, location id or one gift card code.
- `giftup_get_transaction`: Get report transaction. One report transaction by id. The gift card code inside is MASKED (at least 6 characters stay hidden).

### Your UsefulAPI plan (4)

- `giftup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `giftup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gift Up! tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `giftup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gift Up! (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `giftup_cancel_subscription`: Cancel the paid plan. Cancel every paid Gift Up! subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run giftup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gift Up! in Claude or ChatGPT?

Summarize gift card sales for a period. Find gift cards that still have a balance. Check one gift card and its history. Review the promotions running at checkout. Audit the transaction log by event or location. See [what you can do](https://usefulapi.io/gift-up/#uses) for the details.

### Is this an official Gift Up! product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gift Up!. The server calls the Gift Up! API with your own Gift Up! access, so it sees only the data that your account can see.

### How do I connect Gift Up! to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gift Up! by UsefulAPI** and the URL `https://gift-up.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gift Up API key**. Then turn on **Gift Up! by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gift-up https://gift-up.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gift-up/#connect).

### How do I connect Gift Up! to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gift Up! by UsefulAPI** and the URL `https://gift-up.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gift Up API key**. Then install **Gift Up! by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gift Up! MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gift Up API key**. See [Before you connect](https://usefulapi.io/gift-up/#setup) for where to find it.

### Do I put my Gift Up! key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gift Up API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gift Up! credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gift Up! API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gift Up!.

### Can the AI change my Gift Up! data?

All 13 Gift Up! tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`giftup_usage_status` is free). They do not change the limits of the Gift Up! API, which still apply. Each subscription covers this Gift Up! server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `giftup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `giftup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `giftup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gift Up! tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `giftup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gift Up! MCP server page](https://usefulapi.io/gift-up/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
