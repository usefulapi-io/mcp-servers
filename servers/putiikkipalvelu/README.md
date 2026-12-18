# Putiikkipalvelu MCP server

> Search products, read categories, reviews, pages and shipping methods in Putiikkipalvelu. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Putiikkipalvelu).

- Server URL: https://putiikkipalvelu.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/putiikkipalvelu/

## Connect Putiikkipalvelu to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Putiikkipalvelu by UsefulAPI, URL https://putiikkipalvelu.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Putiikkipalvelu%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fputiikkipalvelu.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http putiikkipalvelu https://putiikkipalvelu.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install putiikkipalvelu@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Putiikkipalvelu by UsefulAPI' https://putiikkipalvelu.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add putiikkipalvelu --url https://putiikkipalvelu.usefulapi.io/mcp`, then `codex mcp login putiikkipalvelu`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Putiikkipalvelu by UsefulAPI, URL https://putiikkipalvelu.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Putiikkipalvelu by UsefulAPI, URL https://putiikkipalvelu.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://putiikkipalvelu.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Putiikkipalvelu Storefront API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Putiikkipalvelu Dashboard → **Settings → API Keys**. The key is used only to call the Storefront API on your behalf; it is never shown to anyone.

## Example requests

- What are the latest 10 products in our store?
- Search the store for rings and show the cheapest three.
- Which products in the Korut category are on sale right now?
- What shipping methods do we offer for a 2.5 kg parcel to postal code 00100?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Putiikkipalvelu server only.

## Tools (14)

### Read only (10)

- `putiikkipalvelu_get_store_config`: Get store configuration. Get the store's settings: name, contact details, currency and VAT rate, SEO data, enabled payment methods, navigation and legal pages, and active campaigns. Good first call.
- `putiikkipalvelu_list_categories`: List categories. List the category tree: top-level categories with their nested children (id, name, slug, parentId). Use the slugs with the product tools.
- `putiikkipalvelu_get_category`: Get a category. Get one category by slug (id, name, slug, parentId, children).
- `putiikkipalvelu_latest_products`: Latest products. List the newest products in the store, with price, sale price, stock quantity, images and variations.
- `putiikkipalvelu_search_products`: Search and browse products. Browse or search products with pagination. Use q for a full-text search (prefix match, all words must match), slugs to limit to a category, and sort. Returns { name, products, totalCount }.
- `putiikkipalvelu_count_products`: Count products. Count the products in a category (or in the whole store when slugs is omitted). Returns { count }.
- `putiikkipalvelu_get_product`: Get a product. Get one product by slug: description, price and sale price, stock, variations with options and SKU, categories, digital delivery info, rating and review count.
- `putiikkipalvelu_get_reviews`: Get product reviews. Get the rating summary (average, count, distribution per star) and the reviews of one product.
- `putiikkipalvelu_get_page`: Get a content page. Get one store content page by slug (for example "about", "terms"), with its text and layout blocks.
- `putiikkipalvelu_list_shipping_methods`: List shipping methods. List the shipping methods and pickup locations for a postal code. Prices are in cents; the free-shipping threshold applies when cartTotal is given.

### Your UsefulAPI plan (4)

- `putiikkipalvelu_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `putiikkipalvelu_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Putiikkipalvelu tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `putiikkipalvelu_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Putiikkipalvelu (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `putiikkipalvelu_cancel_subscription`: Cancel the paid plan. Cancel every paid Putiikkipalvelu subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run putiikkipalvelu\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Putiikkipalvelu in Claude or ChatGPT?

Check the newest products and their stock. Search a category or the whole store. Read the reviews of a product. Check the shipping options for a postal code. Read the store settings and content pages. See [what you can do](https://usefulapi.io/putiikkipalvelu/#uses) for the details.

### Is this an official Putiikkipalvelu product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Putiikkipalvelu. The server calls the Putiikkipalvelu API with your own Putiikkipalvelu access, so it sees only the data that your account can see.

### How do I connect Putiikkipalvelu to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Putiikkipalvelu by UsefulAPI** and the URL `https://putiikkipalvelu.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Putiikkipalvelu Storefront API key**. Then turn on **Putiikkipalvelu by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http putiikkipalvelu https://putiikkipalvelu.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/putiikkipalvelu/#connect).

### How do I connect Putiikkipalvelu to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Putiikkipalvelu by UsefulAPI** and the URL `https://putiikkipalvelu.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Putiikkipalvelu Storefront API key**. Then install **Putiikkipalvelu by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Putiikkipalvelu MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Putiikkipalvelu Storefront API key**. See [Before you connect](https://usefulapi.io/putiikkipalvelu/#setup) for where to find it.

### Do I put my Putiikkipalvelu key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Putiikkipalvelu Storefront API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Putiikkipalvelu credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Putiikkipalvelu API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Putiikkipalvelu.

### Can the AI change my Putiikkipalvelu data?

All 10 Putiikkipalvelu tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`putiikkipalvelu_usage_status` is free). They do not change the limits of the Putiikkipalvelu API, which still apply. Each subscription covers this Putiikkipalvelu server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `putiikkipalvelu_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `putiikkipalvelu_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `putiikkipalvelu_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Putiikkipalvelu tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `putiikkipalvelu_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Putiikkipalvelu MCP server page](https://usefulapi.io/putiikkipalvelu/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
