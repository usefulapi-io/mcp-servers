# DecoNetwork MCP server

> Read production orders, mark orders produced or shipped, and add internal notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DecoNetwork).

- Server URL: https://deconetwork.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/deconetwork/

## Connect DecoNetwork to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DecoNetwork by UsefulAPI, URL https://deconetwork.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DecoNetwork%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdeconetwork.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http deconetwork https://deconetwork.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install deconetwork@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DecoNetwork by UsefulAPI' https://deconetwork.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add deconetwork --url https://deconetwork.usefulapi.io/mcp`, then `codex mcp login deconetwork`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DecoNetwork by UsefulAPI, URL https://deconetwork.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DecoNetwork by UsefulAPI, URL https://deconetwork.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://deconetwork.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DecoNetwork site**, **Staff username** and **Staff password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The site is the first part of your DecoNetwork address (`https://**yourshop**.secure-decoration.com`). DecoNetwork has no API token: the API signs in with a staff login. Create a dedicated staff account in Admin → Account → Staff Accounts (it needs administrator access), and an administrator must turn on the API in Admin → Apps Store (Data Management API). The API is part of the Enterprise plan. Use a customer account with Enterprise API access and the Order Management API enabled. Vendor charges are separate. This initial release offers five order tools; supplier catalog/product tools and document/media links are unavailable. Requested order, customer contact/address, pricing and production data pass to your chosen AI client and LLM provider; staff credentials do not. Status tools change live production/shipping records and can email customers when explicitly requested. Credentials are sent to your DecoNetwork site using its documented username/password API, including HTTPS query parameters on order searches. Requests are never automatically retried; check DecoNetwork after an uncertain write. Disable the dedicated staff account or change its password to stop access. Site supplies usage and billing identity. Only connect data and designs you may process with your AI service.

## Example requests

- Which orders are due to ship in the next 7 days?
- Show me order INV1234 with its line items and tracking.
- List the orders placed this week that are awaiting artwork.
- Mark order INV1234 as shipped with tracking number 1Z999 and add a note about the carrier.

## Pricing

- Free: $0 per DecoNetwork site, 50 tool calls / month
- Pro: $15/mo · $150/yr per DecoNetwork site, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per DecoNetwork site, 100,000 tool calls / month
- Max: $95/mo · $950/yr per DecoNetwork site, 1,000,000 tool calls / month

Each paid plan covers this DecoNetwork server only.

## Tools (9)

### Read only (3)

- `deconetwork_search_orders`: Search orders. Search DecoNetwork orders by date ordered, date due, date shipped, date invoiced or date modified (each a from/to range) and/or invoice number. Conditions are ANDed; with no filter the last 30 days of orders (by date ordered) are returned. Returns a compact summary per order: invoice number (order\_id), job name, order and payment status in words, dates, amounts, billing and ship-to contact, shipping method, tracking numbers and line items. Use deconetwork\_get\_order for everything on one order. order\_status narrows the page after it is fetched (the vendor has no documented status filter), so it must be combined with a date range or invoice number; page with next\_offset. Max 100 rows per call; total and next\_offset page through the rest.
- `deconetwork_get_order`: Get order. One order by invoice number with everything the API holds: all line items with decoration views/areas/processes, fields and sizes, team names, payments, refunds, shipments with tracking and packages, notes, taxes, store, and (optional) workflow items and purchase-order data. Status codes are spelled out. Card numbers, coupons and credential-bearing document/media links are removed. Supplier catalog tools are unavailable. GET /api/json/manage\_orders/find (invoice number condition).
- `deconetwork_list_orders_due`: List orders due. Orders due in a date window (default: the next 7 days from today, UTC), soonest first, as compact summaries. By default cancelled, deleted and already shipped orders are left out, so the list is the work still ahead; set include\_closed to see them. Use to answer 'what has to ship this week?'. GET /api/json/manage\_orders/find (date due condition).

### Changes data (2)

- `deconetwork_update_order_status`: Mark order produced or shipped. WRITE: move a whole order, one line item or part of a line item to 'produced' or 'shipped'. Cannot be undone through the API. With new\_status shipped you can store a tracking number (shipping\_code). contact\_customer=true makes DecoNetwork EMAIL THE CUSTOMER about the change (only when the whole order changes status); it defaults to false, so set it only when the user asked to notify the customer. Give order\_line\_id to change one line, plus workflow\_item\_id (and optionally qty) to change part of it.
- `deconetwork_add_order_note`: Add internal note to order. WRITE: add an INTERNAL note (visible to staff, not sent to the customer) to an order, or to one line item with order\_line\_id. Each call adds a new note, so do not repeat it.

### Your UsefulAPI plan (4)

- `deconetwork_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deconetwork_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DecoNetwork tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deconetwork_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DecoNetwork (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deconetwork_cancel_subscription`: Cancel the paid plan. Cancel every paid DecoNetwork subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deconetwork\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DecoNetwork in Claude or ChatGPT?

Review upcoming work. Inspect an order. Search recent orders. Mark confirmed production or shipping progress. Record an internal handoff note. See [what you can do](https://usefulapi.io/deconetwork/#uses) for the details.

### Is this an official DecoNetwork product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DecoNetwork. The server calls the DecoNetwork API with your own DecoNetwork access, so it sees only the data that your account can see.

### How do I connect DecoNetwork to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DecoNetwork by UsefulAPI** and the URL `https://deconetwork.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DecoNetwork site**, **Staff username** and **Staff password**. Then turn on **DecoNetwork by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http deconetwork https://deconetwork.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/deconetwork/#connect).

### How do I connect DecoNetwork to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DecoNetwork by UsefulAPI** and the URL `https://deconetwork.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DecoNetwork site**, **Staff username** and **Staff password**. Then install **DecoNetwork by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DecoNetwork MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DecoNetwork site**, **Staff username** and **Staff password**. See [Before you connect](https://usefulapi.io/deconetwork/#setup) for where to find them.

### Do I put my DecoNetwork key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DecoNetwork site**, **Staff username** and **Staff password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DecoNetwork credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DecoNetwork API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DecoNetwork.

### Can the AI change my DecoNetwork data?

Yes, if you approve it. 2 of the 5 DecoNetwork tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deconetwork_usage_status` is free). They do not change the limits of the DecoNetwork API, which still apply. Each subscription covers this DecoNetwork server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deconetwork_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deconetwork_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deconetwork_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DecoNetwork tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deconetwork_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DecoNetwork MCP server page](https://usefulapi.io/deconetwork/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
