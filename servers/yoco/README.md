# Yoco MCP server

> Read payments, orders, refunds and payouts; create or delete payment links in Yoco. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Yoco).

- Server URL: https://yoco.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/yoco/

## Connect Yoco to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Yoco by UsefulAPI, URL https://yoco.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Yoco%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyoco.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http yoco https://yoco.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install yoco@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Yoco by UsefulAPI' https://yoco.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add yoco --url https://yoco.usefulapi.io/mcp`, then `codex mcp login yoco`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Yoco by UsefulAPI, URL https://yoco.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Yoco by UsefulAPI, URL https://yoco.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://yoco.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Yoco personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a personal application in the Yoco Developer Console (developer.yoco.com/ui) and copy its API key. Grant the business read scopes you need; add **business/orders:write** only if you want to create or delete payment links. Yoco shows the key once. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Show me the last 10 successful payments.
- Which orders are still open at the Main location?
- List the refunds from last week and their status.
- What is in our most recent payout, and which payments make it up?
- Create a R250.00 payment link for a deposit for Jane Smith.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Yoco server only.

## Tools (21)

### Read only (15)

- `yoco_list_payments`: List payments. List card payments for the business with status, amount, fees and refund totals. Filter by status or created/updated date.
- `yoco_get_payment`: Get a payment. Fetch one payment by id, including its refunds and processing fees.
- `yoco_list_orders`: List orders. List point-of-sale and online orders with status, amounts and line items. Filter by status, location or date.
- `yoco_get_order`: Get an order. Fetch one order by id, with its line items, taxes, discounts and amounts.
- `yoco_list_refunds`: List refunds. List refunds with status and amount. Filter by status or created/updated date.
- `yoco_get_refund`: Get a refund. Fetch one refund by id.
- `yoco_list_payouts`: List payouts. List payouts to the business bank account with status and amount.
- `yoco_get_payout`: Get a payout. Fetch one payout by id.
- `yoco_list_payout_entries`: List payout entries. List the entries that make up one payout (payments, refunds and fees), to reconcile a bank deposit.
- `yoco_list_payment_links`: List payment links. List payment links with status (pending, paid, cancelled).
- `yoco_get_payment_link`: Get a payment link. Fetch one payment link by id, including its public URL and status.
- `yoco_list_items`: List catalogue items. List catalogue items (products and services) with price and category.
- `yoco_get_item`: Get a catalogue item. Fetch one catalogue item by id, with its variants and options.
- `yoco_list_locations`: List locations. List the business locations (shops or sites) with status.
- `yoco_get_location`: Get a location. Fetch one business location by id.

### Changes data (2)

- `yoco_create_payment_link`: Create a payment link. Create a payment link that a customer can pay online. The amount is in the smallest currency unit (cents for ZAR). Creates a real, payable link.
- `yoco_delete_payment_link`: Delete a payment link. Delete a payment link so customers can no longer pay it. This cannot be undone.

### Your UsefulAPI plan (4)

- `yoco_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `yoco_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Yoco tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `yoco_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Yoco (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `yoco_cancel_subscription`: Cancel the paid plan. Cancel every paid Yoco subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run yoco\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Yoco in Claude or ChatGPT?

Check recent card payments and their fees. Match a bank deposit to its payouts. Find orders by status or location. Review refunds from a period. Create a payment link for a deposit. Delete a payment link that is no longer valid. See [what you can do](https://usefulapi.io/yoco/#uses) for the details.

### Is this an official Yoco product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Yoco. The server calls the Yoco API with your own Yoco access, so it sees only the data that your account can see.

### How do I connect Yoco to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Yoco by UsefulAPI** and the URL `https://yoco.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Yoco personal API key**. Then turn on **Yoco by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http yoco https://yoco.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/yoco/#connect).

### How do I connect Yoco to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Yoco by UsefulAPI** and the URL `https://yoco.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Yoco personal API key**. Then install **Yoco by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Yoco MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Yoco personal API key**. See [Before you connect](https://usefulapi.io/yoco/#setup) for where to find it.

### Do I put my Yoco key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Yoco personal API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Yoco credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Yoco API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Yoco.

### Can the AI change my Yoco data?

Yes, if you approve it. 2 of the 17 Yoco tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`yoco_usage_status` is free). They do not change the limits of the Yoco API, which still apply. Each subscription covers this Yoco server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `yoco_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `yoco_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `yoco_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Yoco tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `yoco_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Yoco MCP server page](https://usefulapi.io/yoco/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
