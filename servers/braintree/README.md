# Braintree MCP server

> Search Braintree transactions, customers and payment methods, and refund or void charges. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Braintree).

- Server URL: https://braintree.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/braintree/

## Connect Braintree to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Braintree by UsefulAPI, URL https://braintree.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Braintree%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbraintree.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http braintree https://braintree.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install braintree@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Braintree by UsefulAPI' https://braintree.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add braintree --url https://braintree.usefulapi.io/mcp`, then `codex mcp login braintree`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Braintree by UsefulAPI, URL https://braintree.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Braintree by UsefulAPI, URL https://braintree.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://braintree.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Merchant ID**, **Public key** and **Private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find these in Braintree → **Settings → API** (API Keys). Your credentials are used only to call the Braintree API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- How many transactions did we create last week, and what is the total?
- Find the failed payments from the past 7 days.
- Show saved payment methods for a customer linked to a recent payment.
- Show the payments from the past 3 days that are still waiting to settle.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Braintree server only.

## Tools (11)

### Read only (5)

- `braintree_find_transaction`: Find a transaction. Fetch one transaction by its GraphQL global ID (the opaque `id` returned by braintree\_search\_transactions, NOT the short legacy id). Uses the GraphQL `node` query. Returns amount, status, timestamps, order id, and the linked customer.
- `braintree_search_transactions`: Search transactions. Search transactions by created-at date range, status, and/or customer. Builds a TransactionSearchInput (operators: status `in`, createdAt `greaterThanOrEqualTo`/`lessThanOrEqualTo`, customer.id `is`). Returns a page of transaction nodes (id, legacyId, amount, status, createdAt). GraphQL `search { transactions }`.
- `braintree_find_customer`: Find a customer. Fetch one customer by GraphQL global Customer ID via the `node` query. Returns id, legacyId, name, company, and created-at. To also enumerate stored cards/PayPal accounts use braintree\_customer\_payment\_methods.
- `braintree_customer_payment_methods`: List a customer's payment methods. List the vaulted payment methods (credit cards, PayPal accounts, etc.) for one customer, by GraphQL global Customer ID. Returns each method's id, legacyId, usage, created-at, and detail type. GraphQL `node { ... on Customer { paymentMethods } }`.
- `braintree_list_subscriptions`: List a customer's subscription activity. List a customer's recurring / subscription payment activity. IMPORTANT: Braintree's GraphQL API does NOT expose native Subscription objects (recurring-billing management is still legacy-API only — see braintree/graphql-api issue #1). This tool therefore returns the customer's transactions (the observable evidence of subscription charges) via a TransactionSearchInput scoped to the customer; inspect each node's status/amount/createdAt to trace recurring charges. For full subscription CRUD you must use Braintree's legacy server SDK / REST API.

### Changes data (2)

- `braintree_refund_transaction`: Refund a transaction. DESTRUCTIVE. Refund a SETTLED (or settling) transaction, returning money to the customer. Use the GraphQL global transaction ID. Omit `amount` for a full refund, or pass a decimal string for a partial refund. GraphQL mutation `refundTransaction`. For transactions not yet settled, use braintree\_void\_transaction instead.
- `braintree_void_transaction`: Void a transaction. DESTRUCTIVE. Void (cancel) a transaction that has NOT yet settled — e.g. an authorization or one submitted-for-settlement. Use the GraphQL global transaction ID. GraphQL mutation `voidTransaction`. For already-settled transactions use braintree\_refund\_transaction instead.

### Your UsefulAPI plan (4)

- `braintree_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `braintree_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Braintree tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `braintree_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Braintree (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `braintree_cancel_subscription`: Cancel the paid plan. Cancel every paid Braintree subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run braintree\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Braintree in Claude or ChatGPT?

Find failed or unsettled payments in a date range. Look into one transaction and its customer. Check a customer's saved payment methods. Trace a customer's recurring charges. Refund or void a transaction. See [what you can do](https://usefulapi.io/braintree/#uses) for the details.

### Is this an official Braintree product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Braintree. The server calls the Braintree API with your own Braintree access, so it sees only the data that your account can see.

### How do I connect Braintree to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Braintree by UsefulAPI** and the URL `https://braintree.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment**, **Merchant ID**, **Public key** and **Private key**. Then turn on **Braintree by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http braintree https://braintree.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/braintree/#connect).

### How do I connect Braintree to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Braintree by UsefulAPI** and the URL `https://braintree.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment**, **Merchant ID**, **Public key** and **Private key**. Then install **Braintree by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Braintree MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment**, **Merchant ID**, **Public key** and **Private key**. See [Before you connect](https://usefulapi.io/braintree/#setup) for where to find them.

### Do I put my Braintree key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment**, **Merchant ID**, **Public key** and **Private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Braintree credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Braintree API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Braintree.

### Can the AI change my Braintree data?

Yes, if you approve it. 2 of the 7 Braintree tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`braintree_usage_status` is free). They do not change the limits of the Braintree API, which still apply. Each subscription covers this Braintree server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `braintree_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `braintree_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `braintree_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Braintree tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `braintree_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Braintree MCP server page](https://usefulapi.io/braintree/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
