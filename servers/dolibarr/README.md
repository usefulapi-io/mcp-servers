# Dolibarr MCP server

> Read third parties, invoices, orders and products; create third parties and contacts in Dolibarr. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dolibarr).

- Server URL: https://dolibarr.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dolibarr/

## Connect Dolibarr to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dolibarr by UsefulAPI, URL https://dolibarr.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dolibarr%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdolibarr.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dolibarr https://dolibarr.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dolibarr@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dolibarr by UsefulAPI' https://dolibarr.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dolibarr --url https://dolibarr.usefulapi.io/mcp`, then `codex mcp login dolibarr`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dolibarr by UsefulAPI, URL https://dolibarr.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dolibarr by UsefulAPI, URL https://dolibarr.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dolibarr.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dolibarr address** and **Dolibarr API key (Key for API)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Address:** the https address you log in at, for example `https://erp.example.com`. A subfolder such as `https://example.com/dolibarr` works. Your Dolibarr must answer on public HTTPS. **API key:** enable the **API REST** module (Setup → Modules), then open your user (Home → Users & Groups) and copy **Key for API**. The key acts with that user's permissions, so a dedicated user with limited rights is safer. It is used only to call your Dolibarr on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customer invoices are still unpaid, and how much is due on each one?
- Show the commercial proposals that were sent this month and are not accepted yet.
- What is the stock level of the product with reference ABC-100?
- Create a new customer named Acme Ltd with this e-mail address and phone number.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dolibarr server only.

## Tools (24)

### Read only (18)

- `dolibarr_get_current_user`: Get current user. The Dolibarr user that the API key belongs to: id, login, name, admin flag, entity and last login. Use it to confirm the connection.
- `dolibarr_list_thirdparties`: List third parties. List customers, prospects and suppliers (third parties) with name, contact details, codes and status. mode: 0 all, 1 customers, 2 prospects, 3 neither, 4 suppliers.
- `dolibarr_get_thirdparty`: Get third party. One third party by id, with all its fields (addresses, codes, payment terms, flags).
- `dolibarr_list_contacts`: List contacts. List contacts (people) of third parties: name, e-mail, phone and the third party they belong to (socid).
- `dolibarr_get_contact`: Get contact. One contact by id, with all its fields.
- `dolibarr_list_products`: List products and services. List products and services with reference, label, prices and stock. mode: 0 all, 1 products only, 2 services only.
- `dolibarr_get_product`: Get product. One product or service by id, with all its fields.
- `dolibarr_get_product_by_ref`: Get product by reference. One product or service by its reference (the SKU-like code).
- `dolibarr_list_invoices`: List customer invoices. List customer invoices with reference, customer id, dates, totals and the amount still to pay. status: draft, unpaid, paid or cancelled.
- `dolibarr_get_invoice`: Get customer invoice. One customer invoice by id. Set with\_lines to add the invoice lines (products, quantities, prices).
- `dolibarr_get_invoice_by_ref`: Get customer invoice by reference. One customer invoice by its reference, for example FA2026-0001.
- `dolibarr_list_invoice_payments`: List invoice payments. The payments recorded against one customer invoice (date, amount, payment mode, bank account).
- `dolibarr_list_orders`: List customer orders. List customer (sales) orders with reference, customer id, date, totals and status.
- `dolibarr_get_order`: Get customer order. One customer (sales) order by id, with all its fields.
- `dolibarr_list_proposals`: List commercial proposals. List commercial proposals (quotes) with reference, customer id, date, validity end and totals.
- `dolibarr_list_projects`: List projects. List projects with reference, title, customer id, start and end dates.
- `dolibarr_get_project`: Get project. One project by id, with all its fields.
- `dolibarr_list_agenda_events`: List agenda events. List agenda events (tasks, calls, meetings) with label, type, start and end, percentage done and owner id.

### Changes data (2)

- `dolibarr_create_thirdparty`: Create third party. Create a customer, prospect or supplier (third party). Creates one record and returns its id.
- `dolibarr_create_contact`: Create contact. Create a contact (a person). With thirdparty\_id, the contact is linked to that third party. Creates one record and returns its id.

### Your UsefulAPI plan (4)

- `dolibarr_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dolibarr_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dolibarr tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dolibarr_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dolibarr (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dolibarr_cancel_subscription`: Cancel the paid plan. Cancel every paid Dolibarr subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dolibarr\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dolibarr in Claude or ChatGPT?

Find unpaid customer invoices. Review commercial proposals and their customers. Look up a product by its reference. Add a new customer and its contact person. Review projects and agenda tasks. See [what you can do](https://usefulapi.io/dolibarr/#uses) for the details.

### Is this an official Dolibarr product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dolibarr. The server calls the Dolibarr API with your own Dolibarr access, so it sees only the data that your account can see.

### How do I connect Dolibarr to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dolibarr by UsefulAPI** and the URL `https://dolibarr.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dolibarr address** and **Dolibarr API key (Key for API)**. Then turn on **Dolibarr by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dolibarr https://dolibarr.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dolibarr/#connect).

### How do I connect Dolibarr to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dolibarr by UsefulAPI** and the URL `https://dolibarr.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dolibarr address** and **Dolibarr API key (Key for API)**. Then install **Dolibarr by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dolibarr MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dolibarr address** and **Dolibarr API key (Key for API)**. See [Before you connect](https://usefulapi.io/dolibarr/#setup) for where to find them.

### Do I put my Dolibarr key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dolibarr address** and **Dolibarr API key (Key for API)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dolibarr credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dolibarr API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dolibarr.

### Can the AI change my Dolibarr data?

Yes, if you approve it. 2 of the 20 Dolibarr tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dolibarr_usage_status` is free). They do not change the limits of the Dolibarr API, which still apply. Each subscription covers this Dolibarr server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dolibarr_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dolibarr_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dolibarr_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dolibarr tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dolibarr_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dolibarr MCP server page](https://usefulapi.io/dolibarr/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
