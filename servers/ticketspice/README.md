# TicketSpice MCP server

> Read TicketSpice forms, orders, tickets, customers, coupons; create or delete coupons. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TicketSpice).

- Server URL: https://ticketspice.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ticketspice/

## Connect TicketSpice to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TicketSpice by UsefulAPI, URL https://ticketspice.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TicketSpice%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fticketspice.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ticketspice https://ticketspice.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ticketspice@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TicketSpice by UsefulAPI' https://ticketspice.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ticketspice --url https://ticketspice.usefulapi.io/mcp`, then `codex mcp login ticketspice`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TicketSpice by UsefulAPI, URL https://ticketspice.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TicketSpice by UsefulAPI, URL https://ticketspice.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ticketspice.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TicketSpice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in your TicketSpice dashboard under **Account settings → Integrations**. The key gives access to your whole account's data (buyer names, emails and addresses included), so only connect an AI assistant you trust. Your key is used only to call the TicketSpice API on your behalf; it is never shown to anyone.

## Example requests

- How many tickets did we sell for the fall concert this week, and what revenue is that?
- Show the attendee list for my event with check-in (scan) status.
- Find all orders and tickets bought with jane@example.com.
- Create a 20% coupon with the code EARLYBIRD for my concert event.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this TicketSpice server only.

## Tools (19)

### Read only (13)

- `ticketspice_list_forms`: List events. List the account's TicketSpice forms (ticketed events / order pages): id, name, status (open, closed, scheduled or archived), created and updated dates. Use the form ids to filter orders, tickets and transactions.
- `ticketspice_get_form`: Get event. One form by id: name, status, accounting reference, time zone and its field layout.
- `ticketspice_get_form_inventory`: Get form inventory. Inventory items of a form (limited-quantity items): path, name, sold and remaining quantity.
- `ticketspice_list_orders`: List orders. List orders (one per checkout): order number, buyer billing name and address, form, total, currency and status, newest or oldest first. Filter by event (form), status, buyer email, customer id, order number or dates.
- `ticketspice_get_order`: Get order. One order by id with the buyer's billing details, event, totals and status. Set include\_tickets to embed the order's tickets and include\_transactions its payments (charges and refunds).
- `ticketspice_list_transactions`: List transactions. List payment transactions (money movements): amount, currency, type (charge, refund, voucher), payment method, masked card, status, form and buyer email. Filter by type, method, form, order, donor or dates.
- `ticketspice_get_transaction`: Get transaction. One transaction by id: amounts, type, payment method, masked card, gateway message and status.
- `ticketspice_list_tickets`: List tickets. List sold tickets (one record per ticket): id, buyer billing name, event, ticket level, amount, fee, total, status, scan count and last scan time, event date. Filter by event (form), status, order, buyer email, customer id or dates. Use it for attendee lists and check-in status.
- `ticketspice_get_ticket`: Get ticket. One ticket by id: buyer, event, level, amount, fee, total, status, scan count, last scan time and the buyer's form answers.
- `ticketspice_list_customers`: List customers. List customer records (buyers): id, email, billing name and address, total spent, created and updated dates. Filter by email or dates. New customers can take up to 5 minutes to appear.
- `ticketspice_get_customer`: Get customer. One customer record by id: email, billing details and total of the customer's transactions.
- `ticketspice_list_coupons`: List coupons. List TicketSpice coupons: account-wide ones, or only those of one form when form\_id is given. Shows discounts, codes, availability, redeemed count and expiry.
- `ticketspice_get_coupon`: Get coupon. One coupon by id with its discounts, codes, availability and redeemed counts.

### Changes data (2)

- `ticketspice_create_coupon`: Create coupon. WRITE: create a discount coupon in the live TicketSpice account (it can be redeemed by ticket buyers right away). One discount (fixed amount or percent) and one or more codes; optionally limited to one form, to a number of uses, and to an expiry date. Not idempotent: calling it twice creates two coupons.
- `ticketspice_delete_coupon`: Delete coupon. WRITE: permanently delete a coupon from the live TicketSpice account; its codes stop working immediately and this cannot be undone. Show the coupon (ticketspice\_get\_coupon) and get the user's approval first, then call with confirm: true. GET /coupons/{id}, then DELETE /coupons/{id}.

### Your UsefulAPI plan (4)

- `ticketspice_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ticketspice_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TicketSpice tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ticketspice_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TicketSpice (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ticketspice_cancel_subscription`: Cancel the paid plan. Cancel every paid TicketSpice subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ticketspice\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TicketSpice in Claude or ChatGPT?

Check ticket sales and revenue for an event. Build an attendee list with check-in status. Find everything one buyer purchased. See how much limited inventory is left. Review the coupons of an event. Create or remove a discount coupon. See [what you can do](https://usefulapi.io/ticketspice/#uses) for the details.

### Is this an official TicketSpice product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TicketSpice. The server calls the TicketSpice API with your own TicketSpice access, so it sees only the data that your account can see.

### How do I connect TicketSpice to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TicketSpice by UsefulAPI** and the URL `https://ticketspice.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TicketSpice API key**. Then turn on **TicketSpice by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ticketspice https://ticketspice.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ticketspice/#connect).

### How do I connect TicketSpice to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TicketSpice by UsefulAPI** and the URL `https://ticketspice.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TicketSpice API key**. Then install **TicketSpice by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TicketSpice MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TicketSpice API key**. See [Before you connect](https://usefulapi.io/ticketspice/#setup) for where to find it.

### Do I put my TicketSpice key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TicketSpice API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TicketSpice credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TicketSpice API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TicketSpice.

### Can the AI change my TicketSpice data?

Yes, if you approve it. 2 of the 15 TicketSpice tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ticketspice_usage_status` is free). They do not change the limits of the TicketSpice API, which still apply. Each subscription covers this TicketSpice server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ticketspice_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ticketspice_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ticketspice_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TicketSpice tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ticketspice_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TicketSpice MCP server page](https://usefulapi.io/ticketspice/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
