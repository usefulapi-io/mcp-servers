# Vindi MCP server

> Read subscriptions, bills and charges; create customers and cancel subscriptions in Vindi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vindi).

- Server URL: https://vindi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vindi/

## Connect Vindi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vindi by UsefulAPI, URL https://vindi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vindi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvindi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vindi https://vindi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vindi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vindi by UsefulAPI' https://vindi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vindi --url https://vindi.usefulapi.io/mcp`, then `codex mcp login vindi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vindi by UsefulAPI, URL https://vindi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vindi by UsefulAPI, URL https://vindi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vindi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vindi API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Copy the API key from your Vindi account. Your key is used only to call the Vindi API on your behalf; it is never shown to anyone.

## Example requests

- Which subscriptions are past due, and which customers they belong to?
- Show me the bills and charges of customer 1042 from this month.
- List our plans and how many subscriptions each one has.
- Create a customer named Acme Ltda with the e-mail billing@acme.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vindi server only.

## Tools (18)

### Read only (11)

- `vindi_get_merchant`: Get merchant. Fetch the Vindi merchant (your company) that this API key belongs to: id, name, registry code, e-mail and status.
- `vindi_list_customers`: List customers. List customers (clients) with page, per\_page, a search query and sorting. Use an id from the reply with vindi\_get\_customer.
- `vindi_get_customer`: Get customer. Fetch one customer by id: name, e-mail, registry code, address, phones and status.
- `vindi_list_subscriptions`: List subscriptions. List subscriptions (recurring plans of customers) with page, per\_page, a search query and sorting. Use an id with vindi\_get\_subscription.
- `vindi_get_subscription`: Get subscription. Fetch one subscription by id: status, plan, customer, billing dates, interval and current period.
- `vindi_list_bills`: List bills. List bills (invoices to charge a customer) with page, per\_page, a search query and sorting. Use an id with vindi\_get\_bill.
- `vindi_get_bill`: Get bill. Fetch one bill by id: amount, status, due and billing dates, customer, subscription and its charges.
- `vindi_list_charges`: List charges. List charges (payment attempts for a bill) with page, per\_page, a search query and sorting. Use an id with vindi\_get\_charge.
- `vindi_get_charge`: Get charge. Fetch one charge by id: amount, status, due and paid dates, payment method, attempts and last transaction.
- `vindi_list_plans`: List plans. List plans (the recurring price templates for subscriptions) with page, per\_page, a search query and sorting.
- `vindi_get_plan`: Get plan. Fetch one plan by id: name, interval, billing cycles, status and its plan items.

### Changes data (3)

- `vindi_create_customer`: Create customer. Create a customer in your Vindi account. It only adds the customer record; it charges nothing.
- `vindi_update_customer`: Update customer. Update one customer by id. The name is always sent (Vindi requires it); omitted optional fields keep their current values.
- `vindi_end_subscription`: Cancel a subscription. Cancel one Vindi subscription by id (stops its future charges). This cancels the customer's Vindi subscription only, not your UsefulAPI plan. cancel\_bills is passed to Vindi as is.

### Your UsefulAPI plan (4)

- `vindi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vindi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vindi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vindi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vindi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vindi_cancel_subscription`: Cancel the paid plan. Cancel every paid Vindi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vindi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vindi in Claude or ChatGPT?

Find subscriptions by status and their customers. Review bills and charges for one customer. Compare the recurring plans. Add a new customer record. Update a customer or cancel a subscription. See [what you can do](https://usefulapi.io/vindi/#uses) for the details.

### Is this an official Vindi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vindi. The server calls the Vindi API with your own Vindi access, so it sees only the data that your account can see.

### How do I connect Vindi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vindi by UsefulAPI** and the URL `https://vindi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vindi API key** and **Environment**. Then turn on **Vindi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vindi https://vindi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vindi/#connect).

### How do I connect Vindi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vindi by UsefulAPI** and the URL `https://vindi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vindi API key** and **Environment**. Then install **Vindi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vindi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vindi API key** and **Environment**. See [Before you connect](https://usefulapi.io/vindi/#setup) for where to find them.

### Do I put my Vindi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vindi API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vindi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vindi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vindi.

### Can the AI change my Vindi data?

Yes, if you approve it. 3 of the 14 Vindi tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vindi_usage_status` is free). They do not change the limits of the Vindi API, which still apply. Each subscription covers this Vindi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vindi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vindi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vindi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vindi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vindi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vindi MCP server page](https://usefulapi.io/vindi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
