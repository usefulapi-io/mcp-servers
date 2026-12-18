# AbaNinja MCP server

> Read invoices, customers, products and employees in AbaNinja. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AbaNinja).

- Server URL: https://abaninja.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/abaninja/

## Connect AbaNinja to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AbaNinja by UsefulAPI, URL https://abaninja.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AbaNinja%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fabaninja.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http abaninja https://abaninja.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install abaninja@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AbaNinja by UsefulAPI' https://abaninja.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add abaninja --url https://abaninja.usefulapi.io/mcp`, then `codex mcp login abaninja`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AbaNinja by UsefulAPI, URL https://abaninja.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AbaNinja by UsefulAPI, URL https://abaninja.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://abaninja.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AbaNinja API token** and **Account uuid**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in AbaNinja under **Settings → Automation → API Tokens** (a paid account is required). Give it the **profile** scope and the scopes you need (customers, products, time-tracking). Copy the account uuid from **Account Information** on the same page. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are still unpaid, and how old are they?
- Show me the invoices changed in the last 7 days.
- Find the customer with the VAT number CHE-123.456.789 and list their contacts.
- Which products are archived, and what is the price of the consulting hour?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AbaNinja server only.

## Tools (15)

### Read only (11)

- `abaninja_get_profile`: Get my profile. Return the AbaNinja profile of the user who owns the API token (name, email, role). Requires the profile scope.
- `abaninja_list_accounts`: List accounts. List the AbaNinja accounts this API token can access, with their uuid, name and role. Use it to find the account uuid. Requires the profile scope.
- `abaninja_list_invoices`: List invoices. List invoices of the account (number, customer, dates, amounts, status), newest first. Set updated\_since to get only recent changes. Results are under data.documents. Requires the customers scope.
- `abaninja_get_invoice`: Get invoice. Return one invoice with its line items, customer, amounts and status. Requires the customers scope.
- `abaninja_get_document_statistics`: Get document statistics. Return counts of saved documents for the account and where they are stored. Useful as a quick summary of the account's document volume.
- `abaninja_list_companies`: List company customers. List company customers (name, customer number, VAT number, currency, contacts, addresses, payment terms). The API reference lists no extra scope for it.
- `abaninja_get_company`: Get company customer. Return one company customer by uuid, with contacts, addresses, tags and payment terms.
- `abaninja_list_persons`: List person customers. List person customers (first and last name, customer number, contacts, addresses, payment terms).
- `abaninja_list_products`: List products. List products and services (product key, name, price, tax rate, unit, archived status). Filter by product\_key or set is\_archived. Requires the products scope.
- `abaninja_get_product`: Get product. Return one product by uuid, with its price, tax rate, unit, group and translations. Requires the products scope.
- `abaninja_list_employees`: List employees. List time-tracking employees of the account (name, job title, employee group, active status). Set only\_inactive to list former employees. Requires the time-tracking scope.

### Your UsefulAPI plan (4)

- `abaninja_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `abaninja_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AbaNinja tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `abaninja_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AbaNinja (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `abaninja_cancel_subscription`: Cancel the paid plan. Cancel every paid AbaNinja subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run abaninja\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AbaNinja in Claude or ChatGPT?

Review invoices, their status and their line items. Catch up on invoices changed in a set period. Look up a customer and its contacts. Review products, services and their prices. Check the employees in time tracking. See [what you can do](https://usefulapi.io/abaninja/#uses) for the details.

### Is this an official AbaNinja product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AbaNinja. The server calls the AbaNinja API with your own AbaNinja access, so it sees only the data that your account can see.

### How do I connect AbaNinja to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AbaNinja by UsefulAPI** and the URL `https://abaninja.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AbaNinja API token** and **Account uuid**. Then turn on **AbaNinja by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http abaninja https://abaninja.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/abaninja/#connect).

### How do I connect AbaNinja to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AbaNinja by UsefulAPI** and the URL `https://abaninja.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AbaNinja API token** and **Account uuid**. Then install **AbaNinja by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AbaNinja MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AbaNinja API token** and **Account uuid**. See [Before you connect](https://usefulapi.io/abaninja/#setup) for where to find them.

### Do I put my AbaNinja key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AbaNinja API token** and **Account uuid**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AbaNinja credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AbaNinja API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AbaNinja.

### Can the AI change my AbaNinja data?

All 11 AbaNinja tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`abaninja_usage_status` is free). They do not change the limits of the AbaNinja API, which still apply. Each subscription covers this AbaNinja server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `abaninja_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `abaninja_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `abaninja_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AbaNinja tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `abaninja_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AbaNinja MCP server page](https://usefulapi.io/abaninja/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
