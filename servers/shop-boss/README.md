# Shop Boss MCP server

> Read repair orders, appointments, customers, vehicles, parts and shop reference data. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Shop Boss).

- Server URL: https://shop-boss.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shop-boss/

## Connect Shop Boss to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Shop Boss by UsefulAPI, URL https://shop-boss.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Shop%20Boss%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshop-boss.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shop-boss https://shop-boss.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shop-boss@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Shop Boss by UsefulAPI' https://shop-boss.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shop-boss --url https://shop-boss.usefulapi.io/mcp`, then `codex mcp login shop-boss`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Shop Boss by UsefulAPI, URL https://shop-boss.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Shop Boss by UsefulAPI, URL https://shop-boss.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shop-boss.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop Boss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Request an API key from **support@shopbosspro.com**, describing the resources you need. The default scopes include appointments, customers, employees, repair orders and vehicles; other resources may need additional permissions. Your selected records pass through UsefulAPI to your chosen AI assistant and its model provider. Revoke the key through Shop Boss to stop access. Usage and billing are per API key: replacing the key starts a separate identity. This is an independent integration.

## Example requests

- Find this customer's repair orders and vehicle details.
- Show upcoming appointments for the selected date range.
- Review recommended repairs for this vehicle before drafting a follow-up.
- Which parts are available and which are below their reorder level?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Shop Boss server only.

## Tools (19)

### Read only (15)

- `shopboss_list_appointments`: List appointments. Review appointments, scheduled dates, customer and vehicle references. Dates use YYYY-MM-DD. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_customers`: List customers. Find customers by ID, name, email or phone and review their contact and account context. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_vehicles`: List vehicles. Find vehicles by ID, owner, VIN, make, model or year. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_repair_orders`: List repair orders. Review repair orders with customer, vehicle, complaint and status context. Filter by order ID, customer or VIN. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_order_parts`: List repair-order parts. Review parts, quantities, prices and ordering context associated with repair orders. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_parts`: List inventory parts. Review inventory availability, reorder levels and part details. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_part_sales`: List part sales. Review part-sale balances and statuses without taking payments or changing sales. Part-sale IDs may be negative, as shown in the vendor reference. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_recommended_repairs`: List recommended repairs. Review recommended or previously declined work for a customer or vehicle. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_canned_jobs`: List canned jobs. Look up predefined automotive services and their pricing context. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_employees`: List employee directory. Look up employee names, job descriptions, mechanic numbers and active status. Payroll, home addresses and emergency contacts are omitted. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_suppliers`: List suppliers. Review supplier contact details and terms; account numbers are omitted. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_bays`: List service bays. List available service bays for appointment planning. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_complaint_categories`: List complaint categories. Look up the shop's repair complaint categories. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_shop_hours`: List shop hours. Review the shop's configured opening and closing hours. Read-only. Resource permissions depend on your Shop Boss API key.
- `shopboss_list_sources`: List customer sources. Review the shop's configured customer and appointment source labels. Read-only. Resource permissions depend on your Shop Boss API key.

### Your UsefulAPI plan (4)

- `shopboss_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shopboss_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Shop Boss tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shopboss_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Shop Boss (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shopboss_cancel_subscription`: Cancel the paid plan. Cancel every paid Shop Boss subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shopboss\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Shop Boss in Claude or ChatGPT?

Prepare for a customer visit. Review the appointment schedule. Check parts for a repair order. Prepare a recommended-work follow-up. See [what you can do](https://usefulapi.io/shop-boss/#uses) for the details.

### Is this an official Shop Boss product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Shop Boss. The server calls the Shop Boss API with your own Shop Boss access, so it sees only the data that your account can see.

### How do I connect Shop Boss to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Shop Boss by UsefulAPI** and the URL `https://shop-boss.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Shop Boss API key**. Then turn on **Shop Boss by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shop-boss https://shop-boss.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shop-boss/#connect).

### How do I connect Shop Boss to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Shop Boss by UsefulAPI** and the URL `https://shop-boss.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Shop Boss API key**. Then install **Shop Boss by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Shop Boss MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Shop Boss API key**. See [Before you connect](https://usefulapi.io/shop-boss/#setup) for where to find it.

### Do I put my Shop Boss key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Shop Boss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Shop Boss credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Shop Boss API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Shop Boss.

### Can the AI change my Shop Boss data?

All 15 Shop Boss tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shopboss_usage_status` is free). They do not change the limits of the Shop Boss API, which still apply. Each subscription covers this Shop Boss server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shopboss_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shopboss_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shopboss_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Shop Boss tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shopboss_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Shop Boss MCP server page](https://usefulapi.io/shop-boss/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
