# BSS B2B Solution MCP server

> Read and manage B2B pricing rules; read and approve wholesale applicants in BSS B2B Solution. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BSS B2B Solution).

- Server URL: https://bss-b2b-solution.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bss-b2b-solution/

## Connect BSS B2B Solution to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BSS B2B Solution by UsefulAPI, URL https://bss-b2b-solution.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BSS%20B2B%20Solution%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbss-b2b-solution.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bss-b2b-solution https://bss-b2b-solution.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bss-b2b-solution@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BSS B2B Solution by UsefulAPI' https://bss-b2b-solution.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bss-b2b-solution --url https://bss-b2b-solution.usefulapi.io/mcp`, then `codex mcp login bss-b2b-solution`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BSS B2B Solution by UsefulAPI, URL https://bss-b2b-solution.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BSS B2B Solution by UsefulAPI, URL https://bss-b2b-solution.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bss-b2b-solution.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain (myshopify.com)** and **Public API access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Shopify admin: **BSS B2B Solution → Integrations → Public API → Get API key**. The Public API needs the Platinum plan. The key is used only to call the API for your store and is never shown to anyone.

## Example requests

- Which custom pricing rules apply to customers tagged b2b?
- Show the wholesale applicants waiting for approval this month.
- Find the volume pricing rules that have 10% off from 10 units.
- Search our products for ocean and show their wholesale rules.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BSS B2B Solution server only.

## Tools (15)

### Read only (8)

- `bssb2b_list_volume_pricing_rules`: List volume pricing rules. List quantity-break (volume) pricing rules for the store, with pagination, sorting and filters. Pass `ids` (max 100) to read specific rules. Returns rules with their quantity tiers and a pageInfo cursor.
- `bssb2b_list_custom_pricing_rules`: List custom pricing rules. List all custom (B2B) pricing rules of the store: discount type and value, priority, status, and the customers, tags, products and markets each rule applies to.
- `bssb2b_get_custom_pricing_rule`: Get a custom pricing rule. Get one custom pricing rule by its numeric id.
- `bssb2b_get_custom_pricing_rules_for_products`: Get custom pricing rules for products. Find which custom pricing rules apply to the given product ids or product tags.
- `bssb2b_get_custom_pricing_rules_for_customers`: Get custom pricing rules for customers. Find which custom pricing rules apply to the given customer ids or customer tags.
- `bssb2b_search_products`: Search products. Search the store's products by text. Returns one page; pass the returned cursor (afterIndex) to fetch the next page.
- `bssb2b_get_registration_form`: Get a registration form. Get a wholesale registration form definition by its numeric id: fields, labels, types and whether each is required.
- `bssb2b_list_registrations`: List wholesale registrations. List wholesale applicants filtered by status and submission date range. Use status pending to see the accounts waiting for approval.

### Changes data (3)

- `bssb2b_save_custom_pricing_rule`: Create or update a custom pricing rule. Create a custom pricing rule, or update one when `rule.id` is set. Changes live B2B prices in the store. `rule` holds the rule fields (name, priority, status, apply\_to, product\_condition\_type, product\_ids, discount\_type, discount\_value, exc\_product\_variants, ...).
- `bssb2b_delete_custom_pricing_rules`: Delete custom pricing rules. Delete one or more custom pricing rules by id. Deleted rules stop changing store prices at once.
- `bssb2b_set_registration_status`: Approve or reject wholesale applicants. Approve or reject wholesale applicants by email. Only accounts in PENDING status can change; others are not touched. Approval gives the account wholesale prices.

### Your UsefulAPI plan (4)

- `bssb2b_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bssb2b_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BSS B2B Solution tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bssb2b_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BSS B2B Solution (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bssb2b_cancel_subscription`: Cancel the paid plan. Cancel every paid BSS B2B Solution subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bssb2b\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BSS B2B Solution in Claude or ChatGPT?

Find the pricing rules for a customer tag. Find the rules that apply to a product. Review wholesale applicants waiting for approval. Approve or reject a wholesale applicant. Save or delete a custom pricing rule. See [what you can do](https://usefulapi.io/bss-b2b-solution/#uses) for the details.

### Is this an official BSS B2B Solution product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BSS B2B Solution. The server calls the BSS B2B Solution API with your own BSS B2B Solution access, so it sees only the data that your account can see.

### How do I connect BSS B2B Solution to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BSS B2B Solution by UsefulAPI** and the URL `https://bss-b2b-solution.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store domain (myshopify.com)** and **Public API access key**. Then turn on **BSS B2B Solution by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bss-b2b-solution https://bss-b2b-solution.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bss-b2b-solution/#connect).

### How do I connect BSS B2B Solution to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BSS B2B Solution by UsefulAPI** and the URL `https://bss-b2b-solution.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store domain (myshopify.com)** and **Public API access key**. Then install **BSS B2B Solution by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BSS B2B Solution MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store domain (myshopify.com)** and **Public API access key**. See [Before you connect](https://usefulapi.io/bss-b2b-solution/#setup) for where to find them.

### Do I put my BSS B2B Solution key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain (myshopify.com)** and **Public API access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BSS B2B Solution credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BSS B2B Solution API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BSS B2B Solution.

### Can the AI change my BSS B2B Solution data?

Yes, if you approve it. 3 of the 11 BSS B2B Solution tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bssb2b_usage_status` is free). They do not change the limits of the BSS B2B Solution API, which still apply. Each subscription covers this BSS B2B Solution server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bssb2b_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bssb2b_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bssb2b_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BSS B2B Solution tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bssb2b_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BSS B2B Solution MCP server page](https://usefulapi.io/bss-b2b-solution/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
