# Dwolla MCP server

> Read accounts, customers, transfers, mass payments and alerts in Dwolla. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dwolla).

- Server URL: https://dwolla.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dwolla/

## Connect Dwolla to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dwolla by UsefulAPI, URL https://dwolla.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dwolla%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdwolla.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dwolla https://dwolla.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dwolla@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dwolla by UsefulAPI' https://dwolla.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dwolla --url https://dwolla.usefulapi.io/mcp`, then `codex mcp login dwolla`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dwolla by UsefulAPI, URL https://dwolla.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dwolla by UsefulAPI, URL https://dwolla.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dwolla.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dwolla environment**, **Application key (client ID)** and **Application secret (client secret)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Dwolla dashboard open **Applications** and copy the key and secret. Sandbox and production keys differ, so pick the matching environment. Production keys work only after Dwolla approves the application. Keep the application's IP allowlist empty, because this server calls Dwolla from changing addresses. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which transfers failed this week, and why did each one fail?
- Show the balance of our main Dwolla funding source.
- List the customers still waiting for identity verification.
- Which mass payment batches are still pending, and how many items are unprocessed?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dwolla server only.

## Tools (29)

### Read only (25)

- `dwolla_get_account`: Get the account. Retrieve the application's own Dwolla account: status, type and balance links.
- `dwolla_list_account_transfers`: List account transfers. List and search transfers on the application's account, newest first. Filter by status, date range or amount.
- `dwolla_list_account_funding_sources`: List account funding sources. List the funding sources (balances and bank accounts) of the application's account.
- `dwolla_list_account_mass_payments`: List account mass payments. List the mass payment batches sent from the application's account.
- `dwolla_search_customers`: Search customers. Search and list customers (personal and business) of the application. Use the search text or a status filter.
- `dwolla_get_customer`: Get a customer. Retrieve one customer: name, type, status and verification details.
- `dwolla_list_customer_transfers`: List customer transfers. List and search transfers that belong to one customer.
- `dwolla_list_customer_funding_sources`: List customer funding sources. List one customer's funding sources (bank accounts and cards).
- `dwolla_list_customer_mass_payments`: List customer mass payments. List mass payments that one customer took part in.
- `dwolla_list_customer_beneficial_owners`: List beneficial owners. List the beneficial owners recorded for a business customer. Contains personal data.
- `dwolla_get_beneficial_ownership_status`: Get beneficial ownership status. Retrieve whether a business customer has certified its beneficial ownership.
- `dwolla_list_customer_documents`: List customer documents. List the verification documents uploaded for a customer, with their review status.
- `dwolla_get_document`: Get a verification document. Retrieve one verification document's metadata and review status.
- `dwolla_get_funding_source`: Get a funding source. Retrieve one funding source (bank account, card or balance): type, status and name.
- `dwolla_get_funding_source_balance`: Get a funding source balance. Retrieve the balance of one funding source (a Dwolla balance).
- `dwolla_get_transfer`: Get a transfer. Retrieve one transfer: amount, status, source, destination and timestamps.
- `dwolla_get_transfer_failure`: Get a transfer failure reason. Explain why one transfer failed: the Dwolla code and a plain description.
- `dwolla_list_transfer_fees`: List transfer fees. List the fees charged on one transfer.
- `dwolla_get_mass_payment`: Get a mass payment. Retrieve one mass payment batch: status, totals and funding source.
- `dwolla_list_mass_payment_items`: List mass payment items. List the individual payments in one mass payment batch, with optional status filter.
- `dwolla_list_events`: List events. List recent platform events (for example transfer and customer status changes), newest first.
- `dwolla_get_event`: Get an event. Retrieve one platform event with its resource link.
- `dwolla_list_alerts`: List alerts. List the application's alerts (for example failed deposits), open or resolved.
- `dwolla_list_webhook_subscriptions`: List webhook subscriptions. List the webhook subscriptions of the application: target URL and paused state.
- `dwolla_list_business_classifications`: List business classifications. List the business classifications Dwolla accepts when a business customer is created.

### Your UsefulAPI plan (4)

- `dwolla_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dwolla_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dwolla tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dwolla_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dwolla (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dwolla_cancel_subscription`: Cancel the paid plan. Cancel every paid Dwolla subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dwolla\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dwolla in Claude or ChatGPT?

Find failed transfers and the reason for each one. Check the balance of a funding source. Track mass payment batches that are still pending. Find customers still waiting for verification. Review open alerts and recent platform events. See [what you can do](https://usefulapi.io/dwolla/#uses) for the details.

### Is this an official Dwolla product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dwolla. The server calls the Dwolla API with your own Dwolla access, so it sees only the data that your account can see.

### How do I connect Dwolla to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dwolla by UsefulAPI** and the URL `https://dwolla.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dwolla environment**, **Application key (client ID)** and **Application secret (client secret)**. Then turn on **Dwolla by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dwolla https://dwolla.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dwolla/#connect).

### How do I connect Dwolla to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dwolla by UsefulAPI** and the URL `https://dwolla.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dwolla environment**, **Application key (client ID)** and **Application secret (client secret)**. Then install **Dwolla by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dwolla MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dwolla environment**, **Application key (client ID)** and **Application secret (client secret)**. See [Before you connect](https://usefulapi.io/dwolla/#setup) for where to find them.

### Do I put my Dwolla key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dwolla environment**, **Application key (client ID)** and **Application secret (client secret)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dwolla credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dwolla API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dwolla.

### Can the AI change my Dwolla data?

All 25 Dwolla tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dwolla_usage_status` is free). They do not change the limits of the Dwolla API, which still apply. Each subscription covers this Dwolla server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dwolla_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dwolla_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dwolla_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dwolla tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dwolla_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dwolla MCP server page](https://usefulapi.io/dwolla/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
