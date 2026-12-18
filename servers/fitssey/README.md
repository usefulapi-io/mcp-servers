# Fitssey MCP server

> Read Fitssey schedules, class capacity, stock, pass pricing, sales and attendance reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fitssey).

- Server URL: https://fitssey.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fitssey/

## Connect Fitssey to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fitssey by UsefulAPI, URL https://fitssey.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fitssey%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffitssey.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fitssey https://fitssey.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fitssey@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fitssey by UsefulAPI' https://fitssey.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fitssey --url https://fitssey.usefulapi.io/mcp`, then `codex mcp login fitssey`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fitssey by UsefulAPI, URL https://fitssey.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fitssey by UsefulAPI, URL https://fitssey.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fitssey.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fitssey Studio UUID** and **Fitssey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a dedicated key in Studio → Integrations → API Keys. Find the Studio UUID in Studio → Your Studio → UUID. Calls read one page or a bounded date range; reports omit customer names and contact details.

Create a separate key in **Studio → Integrations → API Keys**. Copy the Studio UUID from **Studio → Your Studio → UUID**. This connector is read-only and excludes private notes, health details, livestream secrets and customer contact details. Billing and usage are per Studio UUID and API key; replacing the key creates a separate identity without automatic plan or usage transfer. Fitssey applies API limits and lockouts; each tool reads one page or a bounded date range, with no automatic retries.

## Example requests

- Show the class schedule and remaining capacity for this week.
- Compare the prices and session allowances of my passes.
- List low-stock studio products.
- Read the first page of sales for this month, then tell me whether more pages remain.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Studio UUID and API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Studio UUID and API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Studio UUID and API key, 1,000,000 tool calls / month

Each paid plan covers this Fitssey server only.

## Tools (19)

### Read only (15)

- `fitssey_list_classes`: List classes. Read one page of the class catalog and categories. Excludes descriptions and private notes.
- `fitssey_list_locations`: List locations. Read studio locations, business addresses and rooms. Excludes entrance instructions and phone details.
- `fitssey_list_staff`: List staff. Read one page of studio staff IDs and names; optionally filter by role. Excludes contact and profile details.
- `fitssey_list_products`: List products. Read one page of products with SKU, stock and prices in the vendor’s smallest currency unit.
- `fitssey_get_product`: Get product. Read one product’s stock, SKU and price. Excludes private notes.
- `fitssey_list_pricing_options`: List pricing options. Read pass catalog, session allowance and prices in the vendor’s smallest currency unit.
- `fitssey_get_pricing_option`: Get pricing option. Read one pass offering and its session, expiry and price settings. Excludes private notes.
- `fitssey_list_contracts`: List contracts. Read contract catalog IDs, names and online-sale flags. Excludes private notes and payment details.
- `fitssey_get_contract`: Get contract. Read one contract’s ID, name and online-sale flag; no payment or bank details.
- `fitssey_get_schedule`: Get schedule. Read scheduled classes and remaining capacities for a date range of at most 31 days. No bookings are changed.
- `fitssey_list_courses`: List courses. Read online-bookable courses and their scheduled sessions for a date range of at most 31 days.
- `fitssey_get_schedule_event`: Get schedule event. Read one scheduled event, capacities and assigned teachers. Excludes livestream URLs, passwords and private notes.
- `fitssey_get_client_visits_report`: Get client visits report. Read one page of class visits for at most 31 days, with client IDs, pass and payment status. Excludes names, emails and private notes. This page is not a complete attendance total.
- `fitssey_get_sales_report`: Get sales report. Read one page of sales for at most 31 days, preserving vendor monetary numbers. Excludes customer names, emails, addresses and invoice tax identifiers. This page is not total revenue.
- `fitssey_get_active_passes_report`: Get active passes report. Read one page of active client passes with client IDs and validity; cached by Fitssey for five minutes. Interpret remain with sessionType: limitedVisits counts visits, limitedTime counts minutes, and -1 means no session limit. Excludes names and emails. This page is not a full membership total.

### Your UsefulAPI plan (4)

- `fitssey_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fitssey_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fitssey tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fitssey_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fitssey (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fitssey_cancel_subscription`: Cancel the paid plan. Cancel every paid Fitssey subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fitssey\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fitssey in Claude or ChatGPT?

Review upcoming class capacity. Compare pass offerings. Check studio product stock. Inspect recorded sales. Review active passes and attendance. See [what you can do](https://usefulapi.io/fitssey/#uses) for the details.

### Is this an official Fitssey product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fitssey. The server calls the Fitssey API with your own Fitssey access, so it sees only the data that your account can see.

### How do I connect Fitssey to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fitssey by UsefulAPI** and the URL `https://fitssey.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fitssey Studio UUID** and **Fitssey API key**. Then turn on **Fitssey by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fitssey https://fitssey.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fitssey/#connect).

### How do I connect Fitssey to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fitssey by UsefulAPI** and the URL `https://fitssey.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fitssey Studio UUID** and **Fitssey API key**. Then install **Fitssey by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fitssey MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fitssey Studio UUID** and **Fitssey API key**. See [Before you connect](https://usefulapi.io/fitssey/#setup) for where to find them.

### Do I put my Fitssey key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fitssey Studio UUID** and **Fitssey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fitssey credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fitssey API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fitssey.

### Can the AI change my Fitssey data?

All 15 Fitssey tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fitssey_usage_status` is free). They do not change the limits of the Fitssey API, which still apply. Each subscription covers this Fitssey server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fitssey_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fitssey_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fitssey_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fitssey tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fitssey_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fitssey MCP server page](https://usefulapi.io/fitssey/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
