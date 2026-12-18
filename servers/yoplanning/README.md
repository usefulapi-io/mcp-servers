# YoPlanning MCP server

> Read orders, payments, clients and sessions; add clients and block staff time in YoPlanning. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by YoPlanning).

- Server URL: https://yoplanning.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/yoplanning/

## Connect YoPlanning to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name YoPlanning by UsefulAPI, URL https://yoplanning.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=YoPlanning%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fyoplanning.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http yoplanning https://yoplanning.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install yoplanning@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'YoPlanning by UsefulAPI' https://yoplanning.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add yoplanning --url https://yoplanning.usefulapi.io/mcp`, then `codex mcp login yoplanning`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name YoPlanning by UsefulAPI, URL https://yoplanning.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name YoPlanning by UsefulAPI, URL https://yoplanning.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://yoplanning.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **YoPlanning API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Yoplanning preferences, section **API YoPlanning**. Team ID is optional: leave it empty when your token sees one team. Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which online slots for the yoga class are still bookable next week, and how many places are left?
- List the orders created in the last 7 days, with their payments.
- Find the client with the email address in my note and show their bookings.
- Block Anna for leave from 2 to 6 March.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this YoPlanning server only.

## Tools (29)

### Read only (21)

- `yoplanning_list_teams`: List teams. List the teams this API token can see, with id, name and country. Use it to find the team id.
- `yoplanning_get_team`: Get team. Get the connected team: name, address, currency, country, language and tax settings.
- `yoplanning_list_products`: List products. List the team's products (the activity or service templates behind sessions).
- `yoplanning_get_product`: Get product. Get one product by id, with its duration, capacity and price settings.
- `yoplanning_list_online_products`: List online products. List the products sold on the online booking engine, with prices and sale settings.
- `yoplanning_get_online_product`: Get online product. Get one online product by id.
- `yoplanning_list_availabilities`: List availabilities. List the bookable time slots of one online product, with remaining places.
- `yoplanning_get_session`: Get session. Get one scheduled session by id: start and end, staff, clients and product.
- `yoplanning_get_session_group`: Get session group. Get one session group (a multi-day or recurring booking made of sessions) by id.
- `yoplanning_list_orders`: List orders. List orders. Lists only confirmed orders unless booking\_status is set (use all for every status).
- `yoplanning_get_order`: Get order. Get one order by id, with its items and payments.
- `yoplanning_list_order_payments`: List order payments. List the payments recorded on one order.
- `yoplanning_list_payments`: List payments. List payments across the team, with filters by client, order, status and creation date.
- `yoplanning_get_payment`: Get payment. Get one payment by id: amount, method, status and fees.
- `yoplanning_list_clients`: List clients. Search the team's clients by name, email, phone, city or country.
- `yoplanning_get_client`: Get client. Get one client by id: contact details, language and status.
- `yoplanning_list_members`: List members. List the team members (staff who run sessions).
- `yoplanning_list_attendances`: List attendances. List staff attendances (time worked), filtered by teacher and start date.
- `yoplanning_list_resources`: List resources. List bookable resources (rooms, equipment, vouchers and similar), with names and prices.
- `yoplanning_list_unavailabilities`: List unavailabilities. List blocked periods for staff (leave, closures), filtered by date and staff member.
- `yoplanning_list_cart_rules`: List cart rules. List discount rules applied to online carts, with their validity dates.

### Changes data (4)

- `yoplanning_create_client`: Create client. WRITE: create a client in the team. Sends the fields you give; the id is generated here.
- `yoplanning_update_client`: Update client. WRITE: change the fields you give on one client. Reads the client first and sends it back with your changes. It is not conditional: a change made by someone else between the read and the write can be overwritten. YoPlanning API: GET then PUT /teams/{teamId}/clients/{id}/.
- `yoplanning_create_unavailability`: Create unavailability. WRITE: block a staff member for a period (leave, closure). Dates use the team's local time.
- `yoplanning_cancel_order`: Cancel order. WRITE, DESTRUCTIVE: cancel an order. An on-hold order is deleted and its places are released. A confirmed order becomes CANCELLED; its payments are kept and nothing is refunded.

### Your UsefulAPI plan (4)

- `yoplanning_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `yoplanning_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the YoPlanning tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `yoplanning_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for YoPlanning (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `yoplanning_cancel_subscription`: Cancel the paid plan. Cancel every paid YoPlanning subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run yoplanning\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with YoPlanning in Claude or ChatGPT?

Check the bookable slots of an online product. Review confirmed orders and their payments. Find a client by name, email or phone. Add a client or update their details. Block a staff member for leave. See [what you can do](https://usefulapi.io/yoplanning/#uses) for the details.

### Is this an official YoPlanning product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by YoPlanning. The server calls the YoPlanning API with your own YoPlanning access, so it sees only the data that your account can see.

### How do I connect YoPlanning to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **YoPlanning by UsefulAPI** and the URL `https://yoplanning.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **YoPlanning API token**. Then turn on **YoPlanning by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http yoplanning https://yoplanning.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/yoplanning/#connect).

### How do I connect YoPlanning to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **YoPlanning by UsefulAPI** and the URL `https://yoplanning.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **YoPlanning API token**. Then install **YoPlanning by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted YoPlanning MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **YoPlanning API token**. See [Before you connect](https://usefulapi.io/yoplanning/#setup) for where to find it.

### Do I put my YoPlanning key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **YoPlanning API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my YoPlanning credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the YoPlanning API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in YoPlanning.

### Can the AI change my YoPlanning data?

Yes, if you approve it. 4 of the 25 YoPlanning tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`yoplanning_usage_status` is free). They do not change the limits of the YoPlanning API, which still apply. Each subscription covers this YoPlanning server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `yoplanning_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `yoplanning_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `yoplanning_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a YoPlanning tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `yoplanning_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [YoPlanning MCP server page](https://usefulapi.io/yoplanning/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
