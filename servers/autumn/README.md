# Autumn MCP server

> Read customers, plans, balances & invoices; track usage and attach plans. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Autumn).

- Server URL: https://autumn.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/autumn/

## Connect Autumn to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Autumn by UsefulAPI, URL https://autumn.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Autumn%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fautumn.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http autumn https://autumn.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install autumn@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Autumn by UsefulAPI' https://autumn.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add autumn --url https://autumn.usefulapi.io/mcp`, then `codex mcp login autumn`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Autumn by UsefulAPI, URL https://autumn.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Autumn by UsefulAPI, URL https://autumn.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://autumn.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Autumn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Autumn dashboard → **Developer → API keys** (looks like `am_sk_live_…` / `am_sk_test_…`). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers have an active subscription, and which plan is each on?
- Which plans do we offer, and what features does each include?
- Does Acme Ltd still have enough credits left for one more report?
- Show me the latest invoices we issued to customers.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Autumn server only.

## Tools (22)

### Read only (12)

- `autumn_get_customer`: Get a customer. Fetch a single Autumn customer by id, optionally expanding related data (invoices, entities, subscriptions, balances).
- `autumn_list_customers`: List customers. List/filter customers with cursor pagination. Autumn API: POST /v1/customers.list. Returns { list, next\_cursor }.
- `autumn_check`: Check feature access / balance. READ-ONLY entitlement check: does a customer have access to (or enough balance of) a feature? Autumn API: POST /v1/balances.check. This tool never records usage — it does not expose send\_event or lock.
- `autumn_list_invoices`: List invoices. List invoices with cursor pagination and optional filters. Autumn API: POST /v1/invoices.list. Returns { list, next\_cursor }.
- `autumn_get_entity`: Get an entity. Fetch a single entity (e.g. a seat) belonging to a customer.
- `autumn_list_entities`: List entities. List a customer's entities with cursor pagination and optional filters. Autumn API: POST /v1/entities.list. Returns { list, next\_cursor }.
- `autumn_list_features`: List features. List all features in the current environment. Autumn API: POST /v1/features.list. Returns { list }.
- `autumn_get_feature`: Get a feature. Fetch a single feature by id.
- `autumn_list_plans`: List plans. List all plans (products) in the current environment. Autumn API: POST /v1/plans.list. Returns { list }.
- `autumn_get_plan`: Get a plan. Fetch a single plan by id (optionally a specific version).
- `autumn_preview_attach`: Preview attaching a plan. Preview the cost/effect of attaching a plan to a customer WITHOUT charging or changing anything. Read-only.
- `autumn_request`: Raw read request. Power-user escape hatch: POST to any Autumn read/preview endpoint not wrapped by a dedicated tool. READ-ONLY — the path is validated to only allow .get / .list / .check / .preview\_\* actions; write actions are rejected. Autumn API: POST {path}.

### Changes data (6)

- `autumn_get_or_create_customer`: Get or create a customer. MUTATES Autumn billing data — fetches a customer by id, creating them if they do not exist.
- `autumn_update_customer`: Update a customer. MUTATES Autumn billing data — partially updates a customer. Only provided fields change.
- `autumn_track_usage`: Track usage. MUTATES Autumn billing data — records a usage event (deducts/credits a feature balance). Provide EITHER feature\_id OR event\_name.
- `autumn_attach_plan`: Attach a plan. MUTATES Autumn billing data — attaches (subscribes) a plan to a customer; may create an invoice / return a payment URL. Autumn API: POST /v1/billing.attach. Returns { customer\_id, invoice, payment\_url, required\_action }.
- `autumn_create_entity`: Create an entity. MUTATES Autumn billing data — creates an entity (e.g. a seat) under a customer, tied to a feature.
- `autumn_open_customer_portal`: Open customer billing portal. MUTATES Autumn billing data — creates a Stripe billing-portal session for a customer to manage their subscription. Autumn API: POST /v1/billing.open\_customer\_portal. Returns { customer\_id, url }.

### Your UsefulAPI plan (4)

- `autumn_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `autumn_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Autumn tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `autumn_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Autumn (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `autumn_cancel_subscription`: Cancel the paid plan. Cancel every paid Autumn subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run autumn\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Autumn in Claude or ChatGPT?

List customers and the plan each one is on. Check if a customer can use a feature. Compare your plans and the features they include. Review recent invoices and who they went to. Preview a plan change, then attach the plan. See [what you can do](https://usefulapi.io/autumn/#uses) for the details.

### Is this an official Autumn product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Autumn. The server calls the Autumn API with your own Autumn access, so it sees only the data that your account can see.

### How do I connect Autumn to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Autumn by UsefulAPI** and the URL `https://autumn.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Autumn API key**. Then turn on **Autumn by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http autumn https://autumn.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/autumn/#connect).

### How do I connect Autumn to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Autumn by UsefulAPI** and the URL `https://autumn.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Autumn API key**. Then install **Autumn by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Autumn MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Autumn API key**. See [Before you connect](https://usefulapi.io/autumn/#setup) for where to find it.

### Do I put my Autumn key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Autumn API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Autumn credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Autumn API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Autumn.

### Can the AI change my Autumn data?

Yes, if you approve it. 6 of the 18 Autumn tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`autumn_usage_status` is free). They do not change the limits of the Autumn API, which still apply. Each subscription covers this Autumn server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `autumn_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `autumn_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `autumn_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Autumn tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `autumn_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Autumn MCP server page](https://usefulapi.io/autumn/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
