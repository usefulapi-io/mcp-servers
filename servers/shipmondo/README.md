# Shipmondo MCP server

> Read shipments, sales orders, carriers, balances and statistics in Shipmondo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shipmondo).

- Server URL: https://shipmondo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipmondo/

## Connect Shipmondo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shipmondo by UsefulAPI, URL https://shipmondo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shipmondo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipmondo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipmondo https://shipmondo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipmondo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shipmondo by UsefulAPI' https://shipmondo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipmondo --url https://shipmondo.usefulapi.io/mcp`, then `codex mcp login shipmondo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shipmondo by UsefulAPI, URL https://shipmondo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shipmondo by UsefulAPI, URL https://shipmondo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipmondo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shipmondo environment**, **API username** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Shipmondo open **Settings → Integrations → API** and create an API user. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which shipments did we send to Germany last week, and with which carriers?
- Show the status and documents of shipment 123456.
- How many shipments did we capture per carrier in November, grouped by carrier?
- List the sales orders that are still waiting for a shipment.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Shipmondo server only.

## Tools (18)

### Read only (14)

- `shipmondo_get_account`: Get account. Return the Shipmondo account this API key belongs to: name, address and contact details.
- `shipmondo_get_account_balance`: Get account balance. Return the current prepaid balance of the Shipmondo account.
- `shipmondo_list_ledger_entries`: List balance movements. List the balance movements of the account: refills, payments and label or subscription charges, each with the balance after it. Use before\_id to page backwards by id. With page, per\_page is capped at 50.
- `shipmondo_list_shipments`: List shipments. List shipments, filtered by order id, package number, carrier, countries, creation time or reference. Good first call to find a parcel.
- `shipmondo_get_shipment`: Get shipment. Return one shipment: carrier, product, sender, receiver, parcels, price and documents.
- `shipmondo_get_shipment_statistics`: Get shipment statistics. Aggregate counts and metrics of captured shipments for a period, optionally grouped by carrier, product or country. Counts exclude refunded and cancelled shipments.
- `shipmondo_list_sales_orders`: List sales orders. List sales orders (the order flow: picking, packing, shipments and payment), filtered by order id, reference, archive state or time.
- `shipmondo_get_sales_order`: Get sales order. Return one sales order with its lines, payment state, fulfillments and shipments.
- `shipmondo_list_carriers`: List carriers. List the carriers the account can ship with for a receiver country (and optional sender country).
- `shipmondo_list_products`: List shipping products. List the shipping products and services available to the account, filtered by carrier or country pair. Product codes are needed to book a shipment.
- `shipmondo_list_pickup_requests`: List pickup requests. List the carrier pickups the account has requested, optionally by carrier.
- `shipmondo_list_waybills`: List bulk waybills. List bulk waybills (carrier handover documents that group shipments). The PDF content is not returned.
- `shipmondo_list_return_portals`: List return portals. List the return portals of the account, optionally only active ones.
- `shipmondo_list_webhooks`: List webhooks. List the webhooks that send Shipmondo events to a URL of the customer, optionally only active ones.

### Your UsefulAPI plan (4)

- `shipmondo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipmondo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shipmondo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipmondo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shipmondo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipmondo_cancel_subscription`: Cancel the paid plan. Cancel every paid Shipmondo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipmondo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shipmondo in Claude or ChatGPT?

Trace a shipment and its documents. Count captured shipments per carrier. Review sales orders and their shipments. Check the prepaid balance and its movements. Check pickups, waybills and return portals. See [what you can do](https://usefulapi.io/shipmondo/#uses) for the details.

### Is this an official Shipmondo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shipmondo. The server calls the Shipmondo API with your own Shipmondo access, so it sees only the data that your account can see.

### How do I connect Shipmondo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shipmondo by UsefulAPI** and the URL `https://shipmondo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shipmondo environment**, **API username** and **API key**. Then turn on **Shipmondo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipmondo https://shipmondo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipmondo/#connect).

### How do I connect Shipmondo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shipmondo by UsefulAPI** and the URL `https://shipmondo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shipmondo environment**, **API username** and **API key**. Then install **Shipmondo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shipmondo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shipmondo environment**, **API username** and **API key**. See [Before you connect](https://usefulapi.io/shipmondo/#setup) for where to find them.

### Do I put my Shipmondo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shipmondo environment**, **API username** and **API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shipmondo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shipmondo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shipmondo.

### Can the AI change my Shipmondo data?

All 14 Shipmondo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipmondo_usage_status` is free). They do not change the limits of the Shipmondo API, which still apply. Each subscription covers this Shipmondo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipmondo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipmondo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipmondo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shipmondo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipmondo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shipmondo MCP server page](https://usefulapi.io/shipmondo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
