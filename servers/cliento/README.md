# Cliento MCP server

> Review Cliento locations, staff, resources, services, products and stock. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Cliento).

- Server URL: https://cliento.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cliento/

## Connect Cliento to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Cliento by UsefulAPI, URL https://cliento.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Cliento%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcliento.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cliento https://cliento.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cliento@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Cliento by UsefulAPI' https://cliento.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cliento --url https://cliento.usefulapi.io/mcp`, then `codex mcp login cliento`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Cliento by UsefulAPI, URL https://cliento.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Cliento by UsefulAPI, URL https://cliento.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cliento.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cliento API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create an API key on your Cliento account page with the read scopes you need: staff:read, resources:read, services:read, products:read and stock:read. Optional product cost fields also need stock:cost. Scopes are fixed when a key is created. The Cliento API is currently Preview and may change. Billing and usage are per API key; rotating the key creates a separate identity. No customer, booking, recipe or health-record tools are provided.

## Example requests

- List the locations available to my Cliento API key.
- Show the product stock balances at this location.
- Compare service prices and durations across resources.
- List recent stock movements for this product.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Cliento server only.

## Tools (22)

### Read only (18)

- `cliento_list_locations`: List locations. Preview API: Locations accessible to this API key, with name, currency and time zone. Read-only; this API may change without a version bump.
- `cliento_get_location`: Get location. Preview API: One location, with name, currency and time zone. Read-only; this API may change without a version bump.
- `cliento_list_staff`: List staff. Preview API: Staff IDs, optional names and linked resource IDs. Omits PIN settings and secrets. Requires staff:read. Read-only; this API may change without a version bump.
- `cliento_list_resources`: List resources. Preview API: Bookable resource catalog and online-booking settings; no bookings or availability. Requires resources:read. Read-only; this API may change without a version bump.
- `cliento_get_resource`: Get resource. Preview API: One resource, including its status and online-booking settings. Requires resources:read. Read-only; this API may change without a version bump.
- `cliento_list_resource_groups`: List resource groups. Preview API: Resource headings in display order. Requires resources:read. Read-only; this API may change without a version bump.
- `cliento_list_services`: List services. Preview API: Service catalog, durations, prices, VAT and per-resource overrides. Omits free-text descriptions. Requires services:read. Read-only; this API may change without a version bump.
- `cliento_get_service`: Get service. Preview API: One service and its per-resource overrides, excluding free-text descriptions. Requires services:read. Read-only; this API may change without a version bump.
- `cliento_list_service_groups`: List service groups. Preview API: Service headings and their add-on marker. Requires services:read. Read-only; this API may change without a version bump.
- `cliento_list_resource_services`: List resource services. Preview API: Services as this resource offers them, including its duration, price and override settings. Requires services:read. Read-only; this API may change without a version bump.
- `cliento_list_products`: List products. Preview API: Product catalog and current stock balances. Cost fields appear only with stock:cost; omitted balances mean the product is not stock-tracked. Requires products:read. Read-only; this API may change without a version bump.
- `cliento_get_product`: Get product. Preview API: One product and its current stock balance, when tracked. Cost fields need stock:cost. Requires products:read. Read-only; this API may change without a version bump.
- `cliento_list_stock_movements`: List stock movements. Preview API: Stock changes, oldest first, omitting comments, visit/external references, colour-mix links and free-text reasons. Movements may appear about ten seconds after creation. Requires stock:read. Read-only; this API may change without a version bump.
- `cliento_list_merchants`: List merchants. Preview API: Legal sellers at the location, with optional company registration numbers. No payment or gift-card data. Read-only; this API may change without a version bump.
- `cliento_list_colour_bar_ranges`: List colour bar ranges. Preview API: Supplier range catalog and pack-size/list-price settings; no personal recipes or colour mixes. Requires products:read. Read-only; this API may change without a version bump.
- `cliento_get_colour_bar_range`: Get colour bar range. Preview API: One supplier range and its catalog settings; no personal recipes or colour mixes. Requires products:read. Read-only; this API may change without a version bump.
- `cliento_list_colour_bar_items`: List colour bar items. Preview API: Shade/item catalog, barcodes and pack balances. Choose at most one of rangeId, ean or articleNumber; no recipe or mix data. Requires products:read. Read-only; this API may change without a version bump.
- `cliento_get_colour_bar_item`: Get colour bar item. Preview API: One colour-bar stock item and its pack balances; no personal recipes or mixes. Requires products:read. Read-only; this API may change without a version bump.

### Your UsefulAPI plan (4)

- `cliento_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cliento_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Cliento tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cliento_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Cliento (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cliento_cancel_subscription`: Cancel the paid plan. Cancel every paid Cliento subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cliento\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Cliento in Claude or ChatGPT?

Compare service prices and durations. Review tracked product stock. Trace recorded stock changes. Inspect resource configuration. Review colour bar inventory. See [what you can do](https://usefulapi.io/cliento/#uses) for the details.

### Is this an official Cliento product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Cliento. The server calls the Cliento API with your own Cliento access, so it sees only the data that your account can see.

### How do I connect Cliento to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Cliento by UsefulAPI** and the URL `https://cliento.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cliento API key**. Then turn on **Cliento by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cliento https://cliento.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cliento/#connect).

### How do I connect Cliento to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Cliento by UsefulAPI** and the URL `https://cliento.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cliento API key**. Then install **Cliento by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Cliento MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cliento API key**. See [Before you connect](https://usefulapi.io/cliento/#setup) for where to find it.

### Do I put my Cliento key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cliento API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Cliento credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Cliento API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Cliento.

### Can the AI change my Cliento data?

All 18 Cliento tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cliento_usage_status` is free). They do not change the limits of the Cliento API, which still apply. Each subscription covers this Cliento server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cliento_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cliento_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cliento_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Cliento tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cliento_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Cliento MCP server page](https://usefulapi.io/cliento/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
