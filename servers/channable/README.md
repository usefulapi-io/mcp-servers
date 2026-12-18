# Channable MCP server

> Read marketplace orders and returns; send shipment, cancellation and stock updates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Channable).

- Server URL: https://channable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/channable/

## Connect Channable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Channable by UsefulAPI, URL https://channable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Channable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchannable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http channable https://channable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install channable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Channable by UsefulAPI' https://channable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add channable --url https://channable.usefulapi.io/mcp`, then `codex mcp login channable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Channable by UsefulAPI, URL https://channable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Channable by UsefulAPI, URL https://channable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://channable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Channable API token**, **Company id** and **Project id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the [Channable app](https://app.channable.com) open **Company settings → Channable API**: the company id is shown there and a **company owner** can generate the API token. The project id is in the project's **Settings**. The API is the order connection API, so the project needs an order connection. Use your own API-enabled subscription with the order-sync add-on and configured order connections; any customer-specific vendor enablement still applies. Vendor charges are separate. Requested customer contacts, addresses, orders and returns pass to your chosen AI client and LLM provider; the API token does not. Shipment, cancellation, return and stock tools can change live marketplace orders and availability; confirm the target and values before use. Mark-manual stops Channable processing without notifying the marketplace. No request is automatically retried; check Channable after an uncertain write. Revoke the token under Company settings to stop access; tokens expire after one year. Company ID supplies the usage and billing identity.

## Example requests

- List marketplace orders waiting for shipment.
- Show returns received this week.
- Check the latest stock updates for a project.
- Mark an order shipped with the confirmed carrier and tracking code.

## Pricing

- Free: $0 per Channable company, 50 tool calls / month
- Pro: $15/mo · $150/yr per Channable company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Channable company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Channable company, 1,000,000 tool calls / month

Each paid plan covers this Channable server only.

## Tools (17)

### Read only (7)

- `channable_list_orders`: List orders. List the marketplace orders of a project, newest first. Filters combine with AND; dates are read as UTC. Paged: pass next\_offset as offset (total is the size of the page, not of all orders). Reply: orders, error\_count (orders with an error), count, next\_offset.
- `channable_get_order`: Get an order. One order with its customer, addresses, items, status, fulfillments and event log. order\_id is the Channable order id (the id field from channable\_list\_orders).
- `channable_list_returns`: List returns. List the returns of a project, newest first. Dates are read as UTC. Paged: pass next\_offset as offset. Reply: returns, error\_count, count, next\_offset.
- `channable_get_return`: Get a return. One return with its item, reason, customer, status and log. return\_id is the id field from channable\_list\_returns.
- `channable_list_stock_updates`: List posted stock updates. List the offers (product stock updates) that were posted to a project, newest first: id, stock, price, title, GTIN. Paged: pass next\_offset as offset. Reply: offers, count, next\_offset.
- `channable_get_order_statistics`: Get order statistics. Order statistics of a project for a time frame: orders, ordered products, marketplace commission, shipping costs, revenue and daily revenue, per order connection and in total. Pass order\_config\_id (the order\_config\_id field of an order) for one order connection only.
- `channable_list_transporters`: List transporter codes. Channable transporter codes for shipping updates. With no argument: all codes and labels (transporter\_code is what channable\_ship\_order expects). With transporter\_code: the marketplace-specific carriers behind that code. With channel (a marketplace such as bol, amazon, ebay): the carriers that marketplace supports. Give at most one of the two. GET /v1/transporters/all | /transporter/{code} | /channel/{channel}.

### Changes data (6)

- `channable_ship_order`: Mark an order as shipped. Set an order to shipped, with tracking data. Give transporter as a Channable transporter code (channable\_list\_transporters lists them) and tracking\_code. Pass order\_item\_ids to ship only some items (the order then becomes partial; repeat with the other items later); omit it to ship the whole order. Spartoo and Veepee do not support partial shipments. POST /v1/companies/{company}/projects/{project}/orders/{order\_id}/shipment. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.
- `channable_cancel_order`: Cancel an order. Seller-side cancellation: set an order to cancelled. Pass order\_item\_ids to cancel only some items (the order then becomes partial); omit it to cancel the whole order. Amazon, Cdiscount and Spartoo do not support partial cancellations. A buyer-side cancellation must be confirmed in the marketplace seller account instead. POST /v1/companies/{company}/projects/{project}/orders/{order\_id}/cancel. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.
- `channable_mark_order_manual`: Mark an order as handled manually. Tell Channable that you handle this order yourself: Channable takes no further action on it (no status updates to the marketplace). POST /v1/companies/{company}/projects/{project}/orders/{order\_id}/manual. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.
- `channable_create_return`: Create a return for an order. Manually create a return on the marketplace for products of an order. Only Fruugo, Otto, Veepee and Zalando support this. products lists the product ids (the item id of the order), the quantity and optionally accepted or rejected. POST /v1/companies/{company}/projects/{project}/orders/{order\_id}/return. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.
- `channable_update_return_status`: Set the status of a return. Set the status of a return: accepted, rejected, repaired, keeps, exchanged, cancelled. Depending on the status the customer does or does not get their money back (accepted and cancelled differ from rejected). POST /v1/companies/{company}/projects/{project}/returns/{return\_id}/status. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.
- `channable_update_stock`: Update product stock on all marketplaces. Set the stock of up to 50 offers. Each item is the offer id as the marketplaces know it, plus the WHOLE new stock value (not a delta). Channable passes the new stock to every marketplace of the project, which changes what customers can buy. POST /v1/companies/{company}/projects/{project}/stock\_updates. Channable passes this change on to the marketplace. It cannot be undone through this API and the call is never retried; if it times out, check the order in Channable before trying again.

### Your UsefulAPI plan (4)

- `channable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `channable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Channable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `channable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Channable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `channable_cancel_subscription`: Cancel the paid plan. Cancel every paid Channable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run channable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Channable in Claude or ChatGPT?

Review unshipped orders. Review marketplace returns. Send confirmed tracking details. Set marketplace stock levels. Review order performance. See [what you can do](https://usefulapi.io/channable/#uses) for the details.

### Is this an official Channable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Channable. The server calls the Channable API with your own Channable access, so it sees only the data that your account can see.

### How do I connect Channable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Channable by UsefulAPI** and the URL `https://channable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Channable API token**, **Company id** and **Project id**. Then turn on **Channable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http channable https://channable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/channable/#connect).

### How do I connect Channable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Channable by UsefulAPI** and the URL `https://channable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Channable API token**, **Company id** and **Project id**. Then install **Channable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Channable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Channable API token**, **Company id** and **Project id**. See [Before you connect](https://usefulapi.io/channable/#setup) for where to find them.

### Do I put my Channable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Channable API token**, **Company id** and **Project id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Channable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Channable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Channable.

### Can the AI change my Channable data?

Yes, if you approve it. 6 of the 13 Channable tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`channable_usage_status` is free). They do not change the limits of the Channable API, which still apply. Each subscription covers this Channable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `channable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `channable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `channable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Channable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `channable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Channable MCP server page](https://usefulapi.io/channable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
