# Channel Pilot Pro MCP server

> Read feeds and product data; create, update and delete products in Channel Pilot Pro. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Channel Pilot Pro).

- Server URL: https://channel-pilot-pro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/channel-pilot-pro/

## Connect Channel Pilot Pro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Channel Pilot Pro by UsefulAPI, URL https://channel-pilot-pro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Channel%20Pilot%20Pro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchannel-pilot-pro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http channel-pilot-pro https://channel-pilot-pro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install channel-pilot-pro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Channel Pilot Pro by UsefulAPI' https://channel-pilot-pro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add channel-pilot-pro --url https://channel-pilot-pro.usefulapi.io/mcp`, then `codex mcp login channel-pilot-pro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Channel Pilot Pro by UsefulAPI, URL https://channel-pilot-pro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Channel Pilot Pro by UsefulAPI, URL https://channel-pilot-pro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://channel-pilot-pro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Merchant ID** and **Product API Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Channel Pilot Pro → **Shop Settings → Shop Credentials**. The pair works for one shop only. Your credentials are used only to call the Product API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which Product API feeds does our shop have, and is the last upload imported?
- Update the price and stock of SKU MYARTICLE-1 in feed 7.
- Show what we sent for offsets 100 to 120 in feed 7.
- Remove the discontinued SKUs from feed 7.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Channel Pilot Pro server only.

## Tools (9)

### Read only (3)

- `channelpilotpro_list_feeds`: List Product API feeds. List the Product API feeds of a Channel Pilot Pro shop, with each feed's feed\_id and unique\_article\_identifier. Use this first to find the feed\_id.
- `channelpilotpro_get_feed_status`: Get feed status. Get the status of a Product API feed: last\_requested\_offset (last upload) and last\_imported\_offset (last update available in Channel Pilot Pro), plus article\_count.
- `channelpilotpro_get_feed_data`: Read feed data by offset. Read the product data a feed stored for an inclusive offset range. Use it to check what was sent. Data is kept for three days.

### Changes data (2)

- `channelpilotpro_upsert_products`: Create or update products (PATCH). Create or update products in a feed. Only the fields you send change; missing products are created (operation PATCH\_OR\_CREATE). Repeating the same call gives the same result. Check the import with channelpilotpro\_get\_feed\_status.
- `channelpilotpro_delete_products`: Delete products. Delete products from a feed (operation DELETE). Send only the identifier fields (for example sku) of each product. The products are removed from the shop data in Channel Pilot Pro.

### Your UsefulAPI plan (4)

- `channelpilotpro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `channelpilotpro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Channel Pilot Pro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `channelpilotpro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Channel Pilot Pro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `channelpilotpro_cancel_subscription`: Cancel the paid plan. Cancel every paid Channel Pilot Pro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run channelpilotpro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Channel Pilot Pro in Claude or ChatGPT?

Check whether the last upload was imported. Check what a feed stored. Update prices and stock by SKU. Remove discontinued products from a feed. See [what you can do](https://usefulapi.io/channel-pilot-pro/#uses) for the details.

### Is this an official Channel Pilot Pro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Channel Pilot Pro. The server calls the Channel Pilot Pro API with your own Channel Pilot Pro access, so it sees only the data that your account can see.

### How do I connect Channel Pilot Pro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Channel Pilot Pro by UsefulAPI** and the URL `https://channel-pilot-pro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API Merchant ID** and **Product API Token**. Then turn on **Channel Pilot Pro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http channel-pilot-pro https://channel-pilot-pro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/channel-pilot-pro/#connect).

### How do I connect Channel Pilot Pro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Channel Pilot Pro by UsefulAPI** and the URL `https://channel-pilot-pro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API Merchant ID** and **Product API Token**. Then install **Channel Pilot Pro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Channel Pilot Pro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API Merchant ID** and **Product API Token**. See [Before you connect](https://usefulapi.io/channel-pilot-pro/#setup) for where to find them.

### Do I put my Channel Pilot Pro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API Merchant ID** and **Product API Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Channel Pilot Pro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Channel Pilot Pro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Channel Pilot Pro.

### Can the AI change my Channel Pilot Pro data?

Yes, if you approve it. 2 of the 5 Channel Pilot Pro tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`channelpilotpro_usage_status` is free). They do not change the limits of the Channel Pilot Pro API, which still apply. Each subscription covers this Channel Pilot Pro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `channelpilotpro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `channelpilotpro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `channelpilotpro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Channel Pilot Pro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `channelpilotpro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Channel Pilot Pro MCP server page](https://usefulapi.io/channel-pilot-pro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
