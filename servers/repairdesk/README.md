# RepairDesk MCP server

> Read tickets, customers, stock and invoices; add confirmed internal ticket notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RepairDesk).

- Server URL: https://repairdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/repairdesk/

## Connect RepairDesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RepairDesk by UsefulAPI, URL https://repairdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RepairDesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frepairdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http repairdesk https://repairdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install repairdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RepairDesk by UsefulAPI' https://repairdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add repairdesk --url https://repairdesk.usefulapi.io/mcp`, then `codex mcp login repairdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RepairDesk by UsefulAPI, URL https://repairdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RepairDesk by UsefulAPI, URL https://repairdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://repairdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RepairDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in **Store → General Settings → Other Information → API KEY**. Your RepairDesk subscription must include API access. Reset the API key in RepairDesk to revoke this connection. RepairDesk documents API-key deprecation as expected, with no published date; its OAuth clients are store-specific. Billing and usage are per API key: resetting or replacing it creates a separate identity. Requested business/customer data passes through UsefulAPI to your chosen AI client and its model provider. This is an independent integration.

## Example requests

- Find repair ticket T-15423 and show its customer, device, status and recent notes.
- Which tickets are waiting for parts, and what appointments are coming up?
- Look up this part by SKU and show available stock.
- Show the amount due on this invoice.
- After I review the text, add an internal note to the selected ticket.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this RepairDesk server only.

## Tools (21)

### Read only (16)

- `repairdesk_list_customers`: List customers. Search customer records by keyword or referral source. Returns one page.
- `repairdesk_get_customer`: Get a customer. Get one customer using its ID from customer or ticket lookup.
- `repairdesk_list_tickets`: List repair tickets. Find ticket/order numbers, customer/device context, status and assignments. keyword searches the ticket list. Returns one page (page defaults0).
- `repairdesk_get_ticket`: Get a repair ticket. Read ticket summary, customer, repair devices, notes, line items and invoice context. GET /tickets/{Ticket-Id}. The vendor checks store ownership, including transfers into this store.
- `repairdesk_list_invoices`: List invoices. Search invoice numbers and customers; inspect totals, paid status and available balances. One page (page defaults0).
- `repairdesk_get_invoice`: Get an invoice. Read a single invoice; no payment or invoice creation occurs.
- `repairdesk_get_invoice_due`: Get invoice amount due. Read outstanding invoice amount and paid flag.
- `repairdesk_list_inventory`: Search inventory. Look up inventory by ID, name or SKU in keyword. Returns the vendor's items list; this endpoint documents pagesize but no page parameter.
- `repairdesk_list_devices`: List device models. Read device catalogue by manufacturer/brand or device name.
- `repairdesk_list_parts`: List repair parts. Read parts names, SKU, stock and pricing.
- `repairdesk_list_statuses`: List ticket statuses. Find the store's available ticket status names.
- `repairdesk_list_repair_categories`: List repair categories. Read available repair categories.
- `repairdesk_list_networks`: List networks. Read the device network catalogue.
- `repairdesk_get_inventory_options`: Read inventory options. Read available item conditions and physical storage locations.
- `repairdesk_list_employees`: List repair staff. Read only staff ID, display name and role for assignment lookup. Access PINs, permissions, private employee data and payroll are omitted.
- `repairdesk_list_appointments`: List appointments and leads. Search leads/appointments with customer/device context and assignment. Returns one page.

### Changes data (1)

- `repairdesk_add_internal_ticket_note`: Add an internal ticket note. Append an internal note (type0) after explicit confirmation. First reads the ticket and verifies its ID and optional repair/device line ID. No status, timer, messaging, payment or delete endpoint is called. POST /ticket/addnote. On an uncertain response, inspect notes before retrying; writes are attempted once.

### Your UsefulAPI plan (4)

- `repairdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `repairdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RepairDesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `repairdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RepairDesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `repairdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid RepairDesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run repairdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RepairDesk in Claude or ChatGPT?

Get up to speed on a repair. Review upcoming appointments. Check parts and stock. Answer an invoice balance question. Record a confirmed internal note. See [what you can do](https://usefulapi.io/repairdesk/#uses) for the details.

### Is this an official RepairDesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RepairDesk. The server calls the RepairDesk API with your own RepairDesk access, so it sees only the data that your account can see.

### How do I connect RepairDesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RepairDesk by UsefulAPI** and the URL `https://repairdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RepairDesk API key**. Then turn on **RepairDesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http repairdesk https://repairdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/repairdesk/#connect).

### How do I connect RepairDesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RepairDesk by UsefulAPI** and the URL `https://repairdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RepairDesk API key**. Then install **RepairDesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RepairDesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RepairDesk API key**. See [Before you connect](https://usefulapi.io/repairdesk/#setup) for where to find it.

### Do I put my RepairDesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RepairDesk API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RepairDesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RepairDesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RepairDesk.

### Can the AI change my RepairDesk data?

Yes, if you approve it. 1 of the 17 RepairDesk tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`repairdesk_usage_status` is free). They do not change the limits of the RepairDesk API, which still apply. Each subscription covers this RepairDesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `repairdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `repairdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `repairdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RepairDesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `repairdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RepairDesk MCP server page](https://usefulapi.io/repairdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
