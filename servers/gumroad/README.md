# Gumroad MCP server

> Read products, sales, subscribers and offer codes; verify, enable and disable product licenses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Gumroad).

- Server URL: https://gumroad.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gumroad/

## Connect Gumroad to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Gumroad by UsefulAPI, URL https://gumroad.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Gumroad%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgumroad.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gumroad https://gumroad.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gumroad@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Gumroad by UsefulAPI' https://gumroad.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gumroad --url https://gumroad.usefulapi.io/mcp`, then `codex mcp login gumroad`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Gumroad by UsefulAPI, URL https://gumroad.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Gumroad by UsefulAPI, URL https://gumroad.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gumroad.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gumroad access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Gumroad → **Settings → Advanced → Applications**, then generate an access token. Your access token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What were my sales last week, by product?
- Is this license key valid for my product? Show the purchase it belongs to.
- Create a 25% offer code BLACKFRIDAY for my ebook.
- List our membership products so I can choose one to review its subscribers.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Gumroad server only.

## Tools (24)

### Read only (13)

- `gumroad_get_user`: Get user. Get the authenticated user associated with the current Gumroad access token.
- `gumroad_list_products`: List products. List all of the authenticated user's products.
- `gumroad_get_product`: Get product. Get a single product by id.
- `gumroad_list_sales`: List sales. List/filter the authenticated user's successful sales, most recent first. Supports date, email, product/order filters and cursor pagination via page\_key.
- `gumroad_get_sale`: Get sale. Get a single sale by id.
- `gumroad_list_subscribers`: List subscribers. List a membership/subscription product's subscribers, optionally filtered by buyer email.
- `gumroad_get_subscriber`: Get subscriber. Get a single subscriber by id.
- `gumroad_list_offer_codes`: List offer codes. List a product's offer codes (discount codes).
- `gumroad_get_offer_code`: Get offer code. Get a single offer code on a product by id.
- `gumroad_list_variant_categories`: List variant categories. List a product's variant categories (option groups).
- `gumroad_get_variant_category`: Get variant category. Get a single variant category on a product by id.
- `gumroad_list_custom_fields`: List custom fields. List a product's custom fields (extra fields collected at checkout).
- `gumroad_list_resource_subscriptions`: List resource subscriptions. List the authenticated user's resource subscriptions (webhooks) for a given resource/event name.

### Changes data (7)

- `gumroad_verify_license`: Verify license. Verify a license key for a product (checks validity and returns purchase details). By default this does NOT increment the uses count; with increment\_uses\_count: true it records a use (a write).
- `gumroad_enable_product`: Enable product. Enable (publish) a product so it can be sold.
- `gumroad_disable_product`: Disable product. Disable (unpublish) a product so it can no longer be sold.
- `gumroad_create_offer_code`: Create offer code. Create a new offer code (discount code) on a product.
- `gumroad_update_offer_code`: Update offer code. Update an existing offer code on a product (its code text and/or its max purchase count).
- `gumroad_enable_license`: Enable license. Enable a product's license key.
- `gumroad_disable_license`: Disable license. Disable a product's license key.

### Your UsefulAPI plan (4)

- `gumroad_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gumroad_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Gumroad tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gumroad_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Gumroad (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gumroad_cancel_subscription`: Cancel the paid plan. Cancel every paid Gumroad subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gumroad\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Gumroad in Claude or ChatGPT?

Look up sales by date, product or buyer email. Check a license key or record a use. Create or change an offer code. Review the subscribers of a membership product. Publish or unpublish products; enable or disable licenses. See [what you can do](https://usefulapi.io/gumroad/#uses) for the details.

### Is this an official Gumroad product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Gumroad. The server calls the Gumroad API with your own Gumroad access, so it sees only the data that your account can see.

### How do I connect Gumroad to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Gumroad by UsefulAPI** and the URL `https://gumroad.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Gumroad access token**. Then turn on **Gumroad by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gumroad https://gumroad.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gumroad/#connect).

### How do I connect Gumroad to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Gumroad by UsefulAPI** and the URL `https://gumroad.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Gumroad access token**. Then install **Gumroad by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Gumroad MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Gumroad access token**. See [Before you connect](https://usefulapi.io/gumroad/#setup) for where to find it.

### Do I put my Gumroad key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Gumroad access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Gumroad credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Gumroad API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Gumroad.

### Can the AI change my Gumroad data?

Yes, if you approve it. 7 of the 20 Gumroad tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gumroad_usage_status` is free). They do not change the limits of the Gumroad API, which still apply. Each subscription covers this Gumroad server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gumroad_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gumroad_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gumroad_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Gumroad tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gumroad_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Gumroad MCP server page](https://usefulapi.io/gumroad/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
