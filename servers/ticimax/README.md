# Ticimax MCP server

> Read orders, products, stock and members; update order status and invoice numbers in Ticimax. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ticimax).

- Server URL: https://ticimax.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ticimax/

## Connect Ticimax to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ticimax by UsefulAPI, URL https://ticimax.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ticimax%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fticimax.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ticimax https://ticimax.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ticimax@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ticimax by UsefulAPI' https://ticimax.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ticimax --url https://ticimax.usefulapi.io/mcp`, then `codex mcp login ticimax`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ticimax by UsefulAPI, URL https://ticimax.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ticimax by UsefulAPI, URL https://ticimax.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ticimax.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store address** and **WS code (UyeKodu)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the code in your Ticimax admin panel under **Ayarlar → WS Yetki Kodu Yönetimi → Yeni Ekle**. Give it the permissions you want the AI to have (reading orders, products and members; changing order status and invoice numbers is optional) and leave the IP restriction empty, because requests come from shared servers. The store address is your shop's web address, for example www.yourstore.com. The code is used only to call your store's Ticimax web service on your behalf; it is never shown to anyone.

## Example requests

- Which orders from the last 7 days are paid but not yet shipped?
- How many products in my store are out of stock?
- Show the stock and price of the product with barcode 8690000000001.
- Mark order 5012 as shipped with tracking number 1234567890.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ticimax server only.

## Tools (21)

### Read only (15)

- `ticimax_list_orders`: List orders. List or search the store's orders, newest first: customer, totals, status, payment status, shipping company and tracking number, delivery and invoice address. Filter by status, payment status/type, customer (member id or phone), order number, invoice or tracking number, and creation or update date. Line items and payments are only included when asked for (include\_items / include\_payments; they make replies much larger, so use a small limit). SOAP SiparisServis.SelectSiparis.
- `ticimax_get_order`: Get order. One order by its internal order id, with line items, payments, shipping and invoice details. SOAP SiparisServis.SelectSiparis (filtered to one id).
- `ticimax_list_order_items`: List order line items. The line items of one order: product, stock code, barcode, quantity, price, VAT, status and shipping tracking per line. An empty list can also mean that the WS code may not read orders. SOAP SiparisServis.SelectSiparisUrun.
- `ticimax_list_order_payments`: List order payments. The payments of one order: type, amount, instalments, bank, approval state and date. An empty list can also mean that the WS code may not read orders. SOAP SiparisServis.SelectSiparisOdeme.
- `ticimax_list_order_shipments`: List order shipments. The shipping packages of one order: carrier, tracking number and link, packed products, date. An empty list can also mean that the order has no package yet or that the WS code may not read orders. SOAP SiparisServis.SelectSiparisKargoPaket.
- `ticimax_list_order_statuses`: List order statuses. The store's order status names and numbers (the values behind order\_status). SOAP SiparisServis.SelectSiparisDurumlari.
- `ticimax_list_payment_types`: List payment types. The store's payment type names and numbers (the values behind payment\_type). SOAP SiparisServis.SelectOdemeTipleri.
- `ticimax_list_products`: List products. List or search product cards with their variants (stock code, barcode, price, discounted price, VAT, stock per variant), category, brand, supplier, images and page URL. Marketplace settings and price-group copies are left out and long descriptions are cut. Filter by status, barcode, stock code, category, brand, supplier, discount, stock level and dates. SOAP UrunServis.SelectUrun.
- `ticimax_count_products`: Count products. How many products match the filters (same filters as ticimax\_list\_products). SOAP UrunServis.SelectUrunCount.
- `ticimax_list_variants`: List product variants (stock and prices). List variants (the sellable units: size, colour...) with stock code, barcode, stock quantity, price, discounted price, VAT and options. Look one up by barcode or stock code, list the variants of a product card, or find recently changed stock. SOAP UrunServis.SelectVaryasyon.
- `ticimax_list_categories`: List categories. The store's product categories (id, parent id, name, page URL, active, sort order), or one category by id. SOAP UrunServis.SelectKategori.
- `ticimax_list_brands`: List brands. The store's product brands (id, name, page URL, active), or one brand by id. SOAP UrunServis.SelectMarka.
- `ticimax_list_suppliers`: List suppliers. The store's suppliers (id, name, e-mail, active), or one supplier by id. SOAP UrunServis.SelectTedarikci.
- `ticimax_list_members`: List members (customers). List the store's registered members (customers): name, e-mail, phone, city, member type, registration and last login date, e-mail/SMS consent. Filter by e-mail, phone, member id, customer code, status, shopping history, city and registration date. Passwords are never returned. An empty list can also mean that the WS code may not read members. Personal data: use only what the task needs. SOAP UyeServis.SelectUyeler.
- `ticimax_list_member_addresses`: List member addresses. The saved delivery/invoice addresses of one member (recipient, address, city, postal code, company and tax details). An empty list can also mean that the WS code may not read members. Personal data: use only what the task needs. SOAP UyeServis.SelectUyeAdres.

### Changes data (2)

- `ticimax_update_order_status`: Update order status. WRITE: move an order forward in the fulfilment flow (the current status is read first; going back, or moving a cancelled, returned or delivered order, is refused): Onaylandi (approved), Paketleniyor (packing), TedarikEdiliyor (being supplied), KargoyaVerildi (shipped; add the tracking number and link) or TeslimEdildi (delivered). Ticimax applies its normal side effects (stock, shipping, customer e-mail only if notify\_customer is true). Cancelling, returning, refunding and deleting orders are not offered. SOAP SiparisServis.SetSiparisDurum.
- `ticimax_set_invoice_number`: Set order invoice number. WRITE: record the invoice number of an order (replaces a previous one). SOAP SiparisServis.SetFaturaNo.

### Your UsefulAPI plan (4)

- `ticimax_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ticimax_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ticimax tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ticimax_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ticimax (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ticimax_cancel_subscription`: Cancel the paid plan. Cancel every paid Ticimax subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ticimax\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ticimax in Claude or ChatGPT?

Find paid orders not yet shipped. Check the shipments of an order. Check stock and price by barcode. Count products that match a filter. Move an order to shipped. Record an invoice number on an order. See [what you can do](https://usefulapi.io/ticimax/#uses) for the details.

### Is this an official Ticimax product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ticimax. The server calls the Ticimax API with your own Ticimax access, so it sees only the data that your account can see.

### How do I connect Ticimax to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ticimax by UsefulAPI** and the URL `https://ticimax.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store address** and **WS code (UyeKodu)**. Then turn on **Ticimax by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ticimax https://ticimax.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ticimax/#connect).

### How do I connect Ticimax to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ticimax by UsefulAPI** and the URL `https://ticimax.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store address** and **WS code (UyeKodu)**. Then install **Ticimax by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ticimax MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store address** and **WS code (UyeKodu)**. See [Before you connect](https://usefulapi.io/ticimax/#setup) for where to find them.

### Do I put my Ticimax key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store address** and **WS code (UyeKodu)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ticimax credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ticimax API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ticimax.

### Can the AI change my Ticimax data?

Yes, if you approve it. 2 of the 17 Ticimax tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ticimax_usage_status` is free). They do not change the limits of the Ticimax API, which still apply. Each subscription covers this Ticimax server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ticimax_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ticimax_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ticimax_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ticimax tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ticimax_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ticimax MCP server page](https://usefulapi.io/ticimax/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
