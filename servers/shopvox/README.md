# ShopVOX MCP server

> Read quotes, invoices and sales leads; write companies, contacts, leads and notes in ShopVOX. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShopVOX).

- Server URL: https://shopvox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shopvox/

## Connect ShopVOX to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShopVOX by UsefulAPI, URL https://shopvox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShopVOX%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshopvox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shopvox https://shopvox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shopvox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShopVOX by UsefulAPI' https://shopvox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shopvox --url https://shopvox.usefulapi.io/mcp`, then `codex mcp login shopvox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShopVOX by UsefulAPI, URL https://shopvox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShopVOX by UsefulAPI, URL https://shopvox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shopvox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShopVOX AuthToken** and **ShopVOX AccountID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find them in shopVOX under your profile's **API credentials** (the AuthToken and AccountID). The API needs the Pro plan; sales leads, quotes, orders, invoices and payments need the Paid API add-on. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which sales leads in our pipeline are expected to close this month?
- Show me the open invoices for the customer Acme and their total balance.
- Add a note to the company Riverside Plumbing that the quote was approved by phone.
- List the contacts at Oak Street Builders who have an e-mail address.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShopVOX server only.

## Tools (27)

### Read only (16)

- `shopvox_verify_connection`: Verify connection. Check that the AuthToken and AccountID work. Returns the user name and the account name.
- `shopvox_list_companies`: List companies. List companies. Send at least one of name, active or tag, or ShopVOX returns 401. Pro plan.
- `shopvox_get_company`: Get a company. Get one company with its contacts, addresses, emails and phones.
- `shopvox_list_contacts`: List contacts. List contacts. Send at least one filter (company\_id, active, name, search, with\_email, cportal) or ShopVOX returns 401. Pro plan.
- `shopvox_get_contact`: Get a contact. Get one contact.
- `shopvox_list_quotes`: List quotes. List quotes. Paid API plan.
- `shopvox_get_quote`: Get a quote. Get one quote with its lines and totals. Paid API plan.
- `shopvox_list_sales_orders`: List sales orders. List sales orders, optionally by tag or by txn date range (yyyy-mm-dd). Paid API plan.
- `shopvox_get_sales_order`: Get a sales order. Get one sales order. Paid API plan.
- `shopvox_list_invoices`: List invoices. List invoices, optionally by tag. Paid API plan.
- `shopvox_get_invoice`: Get an invoice. Get one invoice with its lines and balance. Paid API plan.
- `shopvox_list_payments`: List payments. List payments, optionally by tag. Paid API plan.
- `shopvox_list_sales_leads`: List sales leads. List sales leads, optionally by tag or active flag. Paid API plan.
- `shopvox_get_sales_lead`: Get a sales lead. Get one sales lead with its stage, pipeline and sales rep. Paid API plan.
- `shopvox_get_pipeline_board`: Get the pipeline board. Get the sales pipeline stages with their leads. Paid API plan.
- `shopvox_list_notes`: List notes. List notes, oldest first. Send a parent type with a parent id, or send content. Without a filter, ShopVOX may answer 401; on accounts without the index API flag it returns only 5 notes. Pro plan.

### Changes data (7)

- `shopvox_create_company`: Create a company. Create a company. Pro plan.
- `shopvox_update_company`: Update a company. Change the fields you send on a company. Fields you leave out keep their value. Pro plan.
- `shopvox_create_contact`: Create a contact. Create a contact. Pass company\_id, or company\_name to find or create the company by name. Pro plan.
- `shopvox_update_contact`: Update a contact. Change the fields you send on a contact. Fields you leave out keep their value. Pro plan.
- `shopvox_create_sales_lead`: Create a sales lead. Create a sales lead. Paid API plan.
- `shopvox_update_sales_lead`: Update a sales lead. Change the fields you send on a sales lead. Fields you leave out keep their value. Paid API plan.
- `shopvox_create_note`: Create a note. Add a note to one record: a company, contact, sales lead, sales order, invoice, quote or job. Pro plan.

### Your UsefulAPI plan (4)

- `shopvox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shopvox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShopVOX tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shopvox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShopVOX (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shopvox_cancel_subscription`: Cancel the paid plan. Cancel every paid ShopVOX subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shopvox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShopVOX in Claude or ChatGPT?

Review the sales pipeline. Read invoices and their balances. Review quotes and their totals. Update a sales lead after a call. Add a new customer contact. See [what you can do](https://usefulapi.io/shopvox/#uses) for the details.

### Is this an official ShopVOX product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShopVOX. The server calls the ShopVOX API with your own ShopVOX access, so it sees only the data that your account can see.

### How do I connect ShopVOX to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShopVOX by UsefulAPI** and the URL `https://shopvox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShopVOX AuthToken** and **ShopVOX AccountID**. Then turn on **ShopVOX by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shopvox https://shopvox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shopvox/#connect).

### How do I connect ShopVOX to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShopVOX by UsefulAPI** and the URL `https://shopvox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShopVOX AuthToken** and **ShopVOX AccountID**. Then install **ShopVOX by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShopVOX MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShopVOX AuthToken** and **ShopVOX AccountID**. See [Before you connect](https://usefulapi.io/shopvox/#setup) for where to find them.

### Do I put my ShopVOX key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShopVOX AuthToken** and **ShopVOX AccountID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShopVOX credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShopVOX API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShopVOX.

### Can the AI change my ShopVOX data?

Yes, if you approve it. 7 of the 23 ShopVOX tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shopvox_usage_status` is free). They do not change the limits of the ShopVOX API, which still apply. Each subscription covers this ShopVOX server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shopvox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shopvox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shopvox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShopVOX tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shopvox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShopVOX MCP server page](https://usefulapi.io/shopvox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
