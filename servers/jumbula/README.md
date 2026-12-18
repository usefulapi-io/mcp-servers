# Jumbula MCP server

> Read orders, forms, installments, families and payments; create and update coupons in Jumbula. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Jumbula).

- Server URL: https://jumbula.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/jumbula/

## Connect Jumbula to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Jumbula by UsefulAPI, URL https://jumbula.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jumbula%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjumbula.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http jumbula https://jumbula.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install jumbula@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Jumbula by UsefulAPI' https://jumbula.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add jumbula --url https://jumbula.usefulapi.io/mcp`, then `codex mcp login jumbula`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Jumbula by UsefulAPI, URL https://jumbula.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Jumbula by UsefulAPI, URL https://jumbula.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://jumbula.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jumbula client ID**, **Jumbula client secret**, **Jumbula username (email)** and **Jumbula password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Jumbula's documented sign-in needs the user's username and password with the client credentials. The password is stored only in your encrypted MCP connection and is used to sign in to Jumbula on each tool call. Client credentials need an Ascend or Enterprise plan.

## Example requests

- Which families still owe an installment this month?
- Find the order for jane.doe@example.com and show its registration form.
- How many registrations does our summer camp have this season?
- Create a 15% coupon called EARLYBIRD that is valid until the end of January.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Jumbula server only.

## Tools (17)

### Read only (11)

- `jumbula_search_orders`: Search orders. Search registration orders by season, program, status, family name, email, confirmation id or date range. Returns order details. Filters are optional. Jumbula: POST /v2/orders (a read-only search).
- `jumbula_count_orders_by_program`: Count registration orders by program. Get Jumbula's original, canceled, transferred and total registration order counts grouped by program. Filter by season, program, or schedule. These are order counts, so the reply does not include capacity or open spots.
- `jumbula_get_order`: Get an order. Get one order by id. Use include to add nested data such as the form or installments.
- `jumbula_get_order_forms`: Get an order's forms. Get the registration form answers for one order.
- `jumbula_get_order_waiver`: Get a waiver. Get one signed waiver (legal agreement) by its id.
- `jumbula_list_order_transactions`: List payment transactions. List payment transactions for orders, with amount, date and status. Use it to check payments or investigate a disputed charge.
- `jumbula_list_installments`: List installments. List payment installments for orders: due dates, amounts, status and payment errors. Use it to find overdue or failed installments.
- `jumbula_search_families`: Search families. Search family accounts by parent email, phone, participant name, external id or business. Returns the matching families. Jumbula: POST /v1/Family/GetAllFamily (a read-only search).
- `jumbula_get_family`: Get a family. Get one family account by id, with its contact details and linked records.
- `jumbula_list_family_participants`: List a family's participants. List the participants (children or students) in one family.
- `jumbula_list_family_parents`: List a family's parents. List the parents and guardians in one family.

### Changes data (2)

- `jumbula_create_coupon`: Create a coupon. Create a discount coupon code that families enter at checkout. This is a live change: it can cut real prices.
- `jumbula_update_coupon`: Update a coupon. Change the fields you pass on an existing coupon. Fields you leave out stay as they are. This is a live change to a discount in use.

### Your UsefulAPI plan (4)

- `jumbula_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `jumbula_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Jumbula tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `jumbula_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Jumbula (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `jumbula_cancel_subscription`: Cancel the paid plan. Cancel every paid Jumbula subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run jumbula\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Jumbula in Claude or ChatGPT?

Find overdue and failed installment payments. Look up an order and its registration form. Check the payments behind a disputed charge. Find a family and its participants and parents. Review the registrations for a season or program. Create or change a discount coupon. See [what you can do](https://usefulapi.io/jumbula/#uses) for the details.

### Is this an official Jumbula product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Jumbula. The server calls the Jumbula API with your own Jumbula access, so it sees only the data that your account can see.

### How do I connect Jumbula to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Jumbula by UsefulAPI** and the URL `https://jumbula.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Jumbula client ID**, **Jumbula client secret**, **Jumbula username (email)** and **Jumbula password**. Then turn on **Jumbula by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http jumbula https://jumbula.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/jumbula/#connect).

### How do I connect Jumbula to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Jumbula by UsefulAPI** and the URL `https://jumbula.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Jumbula client ID**, **Jumbula client secret**, **Jumbula username (email)** and **Jumbula password**. Then install **Jumbula by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Jumbula MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Jumbula client ID**, **Jumbula client secret**, **Jumbula username (email)** and **Jumbula password**. See [Before you connect](https://usefulapi.io/jumbula/#setup) for where to find them.

### Do I put my Jumbula key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Jumbula client ID**, **Jumbula client secret**, **Jumbula username (email)** and **Jumbula password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Jumbula credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Jumbula API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Jumbula.

### Can the AI change my Jumbula data?

Yes, if you approve it. 2 of the 13 Jumbula tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`jumbula_usage_status` is free). They do not change the limits of the Jumbula API, which still apply. Each subscription covers this Jumbula server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `jumbula_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `jumbula_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `jumbula_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Jumbula tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `jumbula_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Jumbula MCP server page](https://usefulapi.io/jumbula/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
