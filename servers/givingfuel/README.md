# GivingFuel MCP server

> Read GivingFuel forms, donations, transactions, recurring gifts and donors; manage coupons. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GivingFuel).

- Server URL: https://givingfuel.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/givingfuel/

## Connect GivingFuel to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GivingFuel by UsefulAPI, URL https://givingfuel.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GivingFuel%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgivingfuel.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http givingfuel https://givingfuel.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install givingfuel@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GivingFuel by UsefulAPI' https://givingfuel.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add givingfuel --url https://givingfuel.usefulapi.io/mcp`, then `codex mcp login givingfuel`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GivingFuel by UsefulAPI, URL https://givingfuel.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GivingFuel by UsefulAPI, URL https://givingfuel.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://givingfuel.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GivingFuel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your GivingFuel dashboard under **Account settings → Integrations**. The key gives access to your whole account's data (donor names, emails and addresses included), so only connect an AI assistant you trust. Your key is used only to call the GivingFuel API on your behalf; it is never shown to anyone.

## Example requests

- How much did we raise in the last 30 days, and from which forms?
- List the recurring gifts that are due to run in the next week.
- Show all donations from jane@example.com.
- Create a 20% coupon with the code SPRING20 for my gala form.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GivingFuel server only.

## Tools (19)

### Read only (13)

- `givingfuel_list_forms`: List donation forms. List the account's GivingFuel forms (donation / fundraising pages): id, name, status (open or closed), created and updated dates. Use the form ids to filter orders, transactions and subscriptions.
- `givingfuel_get_form`: Get donation form. One form by id: name, status, accounting reference, time zone and its field layout.
- `givingfuel_get_form_inventory`: Get form inventory. Inventory items of a form (limited-quantity items): path, name, sold and remaining quantity.
- `givingfuel_list_orders`: List donation orders. List donation orders (one per checkout): order number, donor billing name and address, form, total, currency and status, newest or oldest first. Filter by form, status, donor email, customer id, order number or dates.
- `givingfuel_get_order`: Get donation order. One order by id with the donor's billing details, form, totals and status. Set include\_transactions to embed the payments (charges and refunds) of the order.
- `givingfuel_list_transactions`: List transactions. List payment transactions (money movements): amount, deductible amount, currency, type (charge, refund, voucher), payment method, masked card, status, form and donor email. Filter by type, method, form, order, donor or dates.
- `givingfuel_get_transaction`: Get transaction. One transaction by id: amounts, type, payment method, masked card, gateway message and status.
- `givingfuel_list_subscriptions`: List recurring gifts. List recurring donations (subscriptions): amount, schedule, status, last and next payment date, payments remaining, form and donor email. Filter by form, status, donor, or next/last payment date.
- `givingfuel_get_subscription`: Get recurring gift. One recurring donation by id: amount, schedule, status, last and next payment, payments remaining.
- `givingfuel_list_customers`: List donors. List customer records (donors): id, email, billing name and address, lifetime amount, created and updated dates. Filter by email or dates. New donors can take up to 5 minutes to appear.
- `givingfuel_get_customer`: Get donor. One donor (customer record) by id: email, billing details and total amount.
- `givingfuel_list_coupons`: List coupons. List GivingFuel coupons: account-wide ones, or only those of one form when form\_id is given. Shows discounts, codes, availability, redeemed count and expiry.
- `givingfuel_get_coupon`: Get coupon. One coupon by id with its discounts, codes, availability and redeemed counts.

### Changes data (2)

- `givingfuel_create_coupon`: Create coupon. WRITE: create a discount coupon in the live GivingFuel account (it can be redeemed by donors right away). One discount (fixed amount or percent) and one or more codes; optionally limited to one form, to a number of uses, and to an expiry date. Not idempotent: calling it twice creates two coupons.
- `givingfuel_delete_coupon`: Delete coupon. WRITE: permanently delete a coupon from the live GivingFuel account; its codes stop working immediately and this cannot be undone. Show the coupon (givingfuel\_get\_coupon) and get the user's approval first, then call with confirm: true. GET /coupons/{id}, then DELETE /coupons/{id}.

### Your UsefulAPI plan (4)

- `givingfuel_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `givingfuel_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GivingFuel tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `givingfuel_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GivingFuel (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `givingfuel_cancel_subscription`: Cancel the paid plan. Cancel every paid GivingFuel subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run givingfuel\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GivingFuel in Claude or ChatGPT?

Add up donations by form. Find all donations from one donor. Check which recurring gifts are due soon. Review your coupons and how often they were used. Create or delete a discount coupon. Check the limited-quantity items of a form. See [what you can do](https://usefulapi.io/givingfuel/#uses) for the details.

### Is this an official GivingFuel product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GivingFuel. The server calls the GivingFuel API with your own GivingFuel access, so it sees only the data that your account can see.

### How do I connect GivingFuel to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GivingFuel by UsefulAPI** and the URL `https://givingfuel.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GivingFuel API key**. Then turn on **GivingFuel by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http givingfuel https://givingfuel.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/givingfuel/#connect).

### How do I connect GivingFuel to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GivingFuel by UsefulAPI** and the URL `https://givingfuel.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GivingFuel API key**. Then install **GivingFuel by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GivingFuel MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GivingFuel API key**. See [Before you connect](https://usefulapi.io/givingfuel/#setup) for where to find it.

### Do I put my GivingFuel key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GivingFuel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GivingFuel credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GivingFuel API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GivingFuel.

### Can the AI change my GivingFuel data?

Yes, if you approve it. 2 of the 15 GivingFuel tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`givingfuel_usage_status` is free). They do not change the limits of the GivingFuel API, which still apply. Each subscription covers this GivingFuel server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `givingfuel_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `givingfuel_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `givingfuel_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GivingFuel tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `givingfuel_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GivingFuel MCP server page](https://usefulapi.io/givingfuel/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
