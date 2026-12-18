# Mirakl Seller MCP server

> Read orders, offers and messages; accept, ship, reply and update offers in Mirakl. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mirakl Seller).

- Server URL: https://mirakl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mirakl/

## Connect Mirakl Seller to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mirakl Seller by UsefulAPI, URL https://mirakl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mirakl%20Seller%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmirakl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mirakl https://mirakl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mirakl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mirakl Seller by UsefulAPI' https://mirakl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mirakl --url https://mirakl.usefulapi.io/mcp`, then `codex mcp login mirakl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mirakl Seller by UsefulAPI, URL https://mirakl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mirakl Seller by UsefulAPI, URL https://mirakl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mirakl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Marketplace** and **Shop API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your marketplace seller back office (the API section). The key is used only to call the marketplace API on your behalf; it is never shown to anyone. Give a shop id only when the key covers several shops.

## Example requests

- Which orders are waiting for my acceptance today?
- Set the tracking number for order 1234567 with carrier code FEDEX.
- Show me the messages from buyers in threads updated this week.
- Change the stock of offer 98765 to 12 units.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mirakl Seller server only.

## Tools (21)

### Read only (12)

- `mirakl_get_account`: Get shop account. Get this seller shop: its shop id, name and state. Read-only.
- `mirakl_list_channels`: List channels. List the sales channels the marketplace enables for this shop. Read-only.
- `mirakl_list_carriers`: List shipping carriers. List the shipping carriers the marketplace accepts, with their codes. Use a code with mirakl\_update\_order\_tracking. Read-only.
- `mirakl_list_reasons`: List reasons. List the reason codes the marketplace accepts (for example for refusing an order line). Pass reason\_type to narrow the list. Read-only.
- `mirakl_list_invoices`: List invoices. List the invoices the marketplace issued to this shop. Read-only. Mirakl IV01: GET /invoices. Empik does not support seller invoices. The vendor sets the call limit.
- `mirakl_list_orders`: List orders. List orders of this shop, filtered by ids, state or last update. Read-only. Do not poll: this endpoint has a call limit (about every 1 to 5 minutes), so use a date window. Buyer personal data is removed.
- `mirakl_get_order`: Get an order. Get one order with its lines, state, buyer name and shipping address. Read-only. Mirakl OR11 filtered by one order id.
- `mirakl_list_offers`: List offers. List the offers (product listings) of this shop with price, quantity and state. Read-only.
- `mirakl_get_offer`: Get an offer. Get one offer with its price, quantity, state and description. Read-only.
- `mirakl_list_returns`: List returns. List returns for this seller shop (Mirakl RT11: GET /returns). Read-only. Empik does not support seller returns. Pass the returned next\_page\_token as page\_token to continue.
- `mirakl_list_message_threads`: List message threads. List message threads (buyer and operator conversations) of this shop. Read-only. Participant fields omit display names. Thread text keeps names and masks detected email addresses and phone numbers. Mirakl M11: GET /inbox/threads. Pass the returned next\_page\_token as page\_token to continue.
- `mirakl_get_message_thread`: Get a message thread. Get one message thread with its messages and participant IDs and types for replies. Read-only. Participant fields omit display names. Thread text keeps names and masks detected email addresses and phone numbers.

### Changes data (5)

- `mirakl_accept_order_lines`: Accept or refuse order lines. WRITE: accept or refuse every line in an order that waits for acceptance (Mirakl OR21: PUT /orders/{id}/accept). Without confirm\_token it only shows a preview and sends nothing. Send only after the user approves the exact preview. Refusing a line cannot be undone here.
- `mirakl_update_order_tracking`: Set order tracking. WRITE: set the carrier and tracking number of an order (Mirakl OR23: PUT /orders/{id}/tracking). The same values can be sent again. Without confirm\_token it only shows a preview. Use a code from mirakl\_list\_carriers or supply the name of an unregistered carrier and its complete tracking URL when available.
- `mirakl_ship_order`: Mark an order shipped. WRITE: confirm that an order is shipped (Mirakl OR24: PUT /orders/{id}/ship). The order must be in state SHIPPING. Empik accepts no shipment without a tracking number: set it with mirakl\_update\_order\_tracking first. Without confirm\_token it only shows a preview.
- `mirakl_update_offer`: Update one offer's price or stock. WRITE: change the price and/or quantity (stock) of ONE offer (Mirakl OF24: POST /offers, an asynchronous import submission). The tool reads the offer first and sends back its fields, because the import resets fields left out. Without confirm\_token it previews the exact import. After confirmation the import runs in the background. Check the offer later with mirakl\_get\_offer. Do not poll.
- `mirakl_reply_to_thread`: Reply to a message thread. WRITE, CUSTOMER-VISIBLE: send a text reply in a message thread (Mirakl M12: POST /inbox/threads/{id}/message). A sent reply cannot be recalled. Read the thread first and pass its participants as recipients. Without confirm\_token it only shows a preview. Send only the exact text the user approved.

### Your UsefulAPI plan (4)

- `mirakl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mirakl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mirakl Seller tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mirakl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mirakl Seller (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mirakl_cancel_subscription`: Cancel the paid plan. Cancel every paid Mirakl Seller subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mirakl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mirakl Seller in Claude or ChatGPT?

Review the orders that wait for your acceptance. Accept or refuse the lines of an order. Ship an order with a tracking number. Check the price and stock of your offers. Change the price or stock of one offer. Answer a buyer message thread. See [what you can do](https://usefulapi.io/mirakl/#uses) for the details.

### Is this an official Mirakl Seller product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mirakl Seller. The server calls the Mirakl Seller API with your own Mirakl Seller access, so it sees only the data that your account can see.

### How do I connect Mirakl Seller to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mirakl Seller by UsefulAPI** and the URL `https://mirakl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Marketplace** and **Shop API key**. Then turn on **Mirakl Seller by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mirakl https://mirakl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mirakl/#connect).

### How do I connect Mirakl Seller to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mirakl Seller by UsefulAPI** and the URL `https://mirakl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Marketplace** and **Shop API key**. Then install **Mirakl Seller by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mirakl Seller MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Marketplace** and **Shop API key**. See [Before you connect](https://usefulapi.io/mirakl/#setup) for where to find them.

### Do I put my Mirakl Seller key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Marketplace** and **Shop API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mirakl Seller credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mirakl Seller API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mirakl Seller.

### Can the AI change my Mirakl Seller data?

Yes, if you approve it. 5 of the 17 Mirakl Seller tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mirakl_usage_status` is free). They do not change the limits of the Mirakl Seller API, which still apply. Each subscription covers this Mirakl Seller server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mirakl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mirakl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mirakl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mirakl Seller tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mirakl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mirakl Seller MCP server page](https://usefulapi.io/mirakl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
