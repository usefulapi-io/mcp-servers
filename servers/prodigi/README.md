# Prodigi MCP server

> Read Prodigi print orders, tracking and product details; compare quotes without placing orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Prodigi).

- Server URL: https://prodigi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/prodigi/

## Connect Prodigi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Prodigi by UsefulAPI, URL https://prodigi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Prodigi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprodigi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http prodigi https://prodigi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install prodigi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Prodigi by UsefulAPI' https://prodigi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add prodigi --url https://prodigi.usefulapi.io/mcp`, then `codex mcp login prodigi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Prodigi by UsefulAPI, URL https://prodigi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Prodigi by UsefulAPI, URL https://prodigi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://prodigi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Prodigi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use your Prodigi Print API v4 key and select its matching sandbox or live environment. This connector only reads data and calculates quotes; the underlying key also permits paid orders outside this connector. Regenerating the key starts a separate usage and subscription identity.

In the [Prodigi dashboard](https://dashboard.prodigi.com) (or the [sandbox dashboard](https://sandbox-beta-dashboard.pwinty.com)) click the **gear icon → Show API key**. Sandbox and live keys are different: choose the matching environment. Start with the sandbox, which charges and fulfils nothing. Your API key can authorize paid orders in Prodigi even though this connector exposes no order mutations. Connect only if you authorize UsefulAPI to store and use that key on your behalf. Usage and subscriptions are separate for each environment and API key; rotating a key creates a new identity.

## Example requests

- List my ten most recent print orders and tell me whether more pages remain.
- Show the production status and shipment tracking for a Prodigi order ID I provide.
- Look up the available attributes and print areas for a product SKU I provide.
- Quote five copies of a product SKU to ship to GB without placing an order.
- Calculate a photobook spine width using its SKU, destination country and page count.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per environment and API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per environment and API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per environment and API key, 1,000,000 tool calls / month

Each paid plan covers this Prodigi server only.

## Tools (10)

### Read only (6)

- `prodigi_list_orders`: List orders. List print orders of this Prodigi account, newest first (sorted by order id, descending), with status stage, items, shipments and charges. Filter by status, creation time, Prodigi order ids or your own merchant references. Paging: top (1-100, default 10) and skip; the reply has has\_more and next\_skip. Recipient names and addresses are real customer data.
- `prodigi_get_order`: Get order. One print order by Prodigi order id: status stage and per-step details (asset download, production, shipping), issues, charges, shipments with tracking, recipient, items with print assets and costs, metadata. The webhook callbackUrl is reduced to its host.
- `prodigi_get_order_actions`: Get order actions. Which changes Prodigi still allows on an order right now (cancel, change recipient details, change shipping method, change metadata), each with isAvailable (Yes/No). Only reports availability; it changes nothing.
- `prodigi_create_quote`: Get a price quote. Price a print order WITHOUT creating or charging one: item cost, shipping (per shipping method, or all methods when none is given), branding inserts, tax and total, with carrier, fulfilment lab and unit costs, in the account's currency unless currency\_code is set. Each item needs a sku, copies and the print areas (assets, e.g. printArea 'default'); books take pageCount. Items with problems come back as outcome CreatedWithIssues. POST /quotes (read-only: nothing is saved or billed).
- `prodigi_get_product`: Get product details. Details of one Prodigi product by SKU: description, dimensions, the attribute names and allowed values (size, wrap, colour...), print areas and which are required, and variants with the countries each ships to and the print-area pixel sizes. Use it to build valid quote requests.
- `prodigi_get_spine_width`: Get book spine width. Calculate the spine width in mm of a book product for a page count (for cover artwork). A pure calculation: nothing is created or charged.

### Your UsefulAPI plan (4)

- `prodigi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `prodigi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Prodigi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `prodigi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Prodigi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `prodigi_cancel_subscription`: Cancel the paid plan. Cancel every paid Prodigi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run prodigi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Prodigi in Claude or ChatGPT?

Track print orders and shipments. Compare shipping quotes before ordering. Check product requirements for a quote. Inspect available order actions. Calculate a photobook spine width. See [what you can do](https://usefulapi.io/prodigi/#uses) for the details.

### Is this an official Prodigi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Prodigi. The server calls the Prodigi API with your own Prodigi access, so it sees only the data that your account can see.

### How do I connect Prodigi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Prodigi by UsefulAPI** and the URL `https://prodigi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment** and **Prodigi API key**. Then turn on **Prodigi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http prodigi https://prodigi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/prodigi/#connect).

### How do I connect Prodigi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Prodigi by UsefulAPI** and the URL `https://prodigi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment** and **Prodigi API key**. Then install **Prodigi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Prodigi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment** and **Prodigi API key**. See [Before you connect](https://usefulapi.io/prodigi/#setup) for where to find them.

### Do I put my Prodigi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Prodigi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Prodigi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Prodigi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Prodigi.

### Can the AI change my Prodigi data?

All 6 Prodigi tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`prodigi_usage_status` is free). They do not change the limits of the Prodigi API, which still apply. Each subscription covers this Prodigi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `prodigi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `prodigi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `prodigi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Prodigi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `prodigi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Prodigi MCP server page](https://usefulapi.io/prodigi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
