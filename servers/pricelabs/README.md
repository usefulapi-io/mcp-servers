# PriceLabs MCP server

> Read listings, prices, metrics and nudges, and set date overrides and sync prices in PriceLabs. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by PriceLabs).

- Server URL: https://pricelabs.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pricelabs/

## Connect PriceLabs to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name PriceLabs by UsefulAPI, URL https://pricelabs.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PriceLabs%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpricelabs.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pricelabs https://pricelabs.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pricelabs@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'PriceLabs by UsefulAPI' https://pricelabs.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pricelabs --url https://pricelabs.usefulapi.io/mcp`, then `codex mcp login pricelabs`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name PriceLabs by UsefulAPI, URL https://pricelabs.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name PriceLabs by UsefulAPI, URL https://pricelabs.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pricelabs.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PriceLabs Customer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Turn on the API in PriceLabs → **Account Settings → API Details → Enable** (PriceLabs bills $1 per listing that syncs prices each month). Then copy the key from the same page. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my listings have no date overrides from next week onward?
- Show the current PriceLabs prices for listing 834874 for the next 14 nights.
- Set a $350 override for July 4th on listing 834874 and tell me what changed.
- List my nudges for this month and accept the ones that raise the price.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this PriceLabs server only.

## Tools (23)

### Read only (14)

- `pricelabs_list_listings`: List listings. List all listings in the account with their settings and sync state. Use pricelabs\_search\_listings for a lighter catalog.
- `pricelabs_search_listings`: Search listings (minimal). Find listings by name, city, group or PMS. Returns a lightweight catalog with listing ids and PMS names, which other tools need.
- `pricelabs_get_listing`: Get a listing. Get one listing in the account, with its current settings.
- `pricelabs_get_listing_metrics`: Get listing performance metrics. Get performance metrics (occupancy, revenue and similar) for one listing.
- `pricelabs_list_groups`: List groups. List all groups in the account.
- `pricelabs_get_group_listings`: Get listings in a group. List the listings assigned to a group or subgroup, one page at a time.
- `pricelabs_get_listing_overrides`: Get listing date overrides. Get the date specific overrides (fixed prices, percent changes, min stay) set on one listing. Without dates, returns from today on.
- `pricelabs_get_group_overrides`: Get group date overrides. Get the date specific overrides set on a group.
- `pricelabs_get_listing_prices`: Get listing prices. Get the current PriceLabs prices per night for one or more listings. Prices refresh every 24 hours. Set reason to see the pricing breakdown per date. POST /v1/listing\_prices (read only).
- `pricelabs_get_price_sync_status`: Get price sync status. Check the status of a price sync started with pricelabs\_sync\_listing\_prices.
- `pricelabs_get_reservations`: Get reservations. Get reservations received from the PMS, with rental revenue information, for a date range.
- `pricelabs_list_nudges`: List nudges. List the pricing suggestions (nudges) available for the account or one listing.
- `pricelabs_list_actions`: List actions. List the Action Center alerts and pricing recommendations for the account or one listing: missing listing information, configuration issues, availability alerts. listing\_id and pms go together.
- `pricelabs_get_listing_customizations`: Get listing customizations. Read the pricing customizations (seasonality, day-of-week, last-minute and similar rules) of one listing.

### Changes data (5)

- `pricelabs_upsert_listing_overrides`: Add or update date overrides. Add or update date specific price overrides on one listing. Changes the price the listing shows on those dates in PriceLabs and in the PMS. Set update\_children to apply it to child listings too.
- `pricelabs_delete_listing_overrides`: Delete date overrides. Delete date specific price overrides on one listing for the given dates. Prices for those dates return to the PriceLabs recommendation.
- `pricelabs_update_listing_customizations`: Update listing customizations. Create or update the pricing customizations of one listing. Changes the rules that set its prices.
- `pricelabs_sync_listing_prices`: Sync listing prices to the PMS. Queue a sync of one listing's current PriceLabs prices to its PMS now, instead of waiting for the daily sync. Sync Prices must already be on for the listing; this tool does not turn it on. Limits: 3 syncs per listing per day and 30 per billing period; failed calls count too. Returns a sync id for pricelabs\_get\_price\_sync\_status.
- `pricelabs_accept_nudge`: Accept a nudge. Accept a pricing suggestion (nudge), which applies its price change to the listing. Set update\_children to apply it to child listings too.

### Your UsefulAPI plan (4)

- `pricelabs_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pricelabs_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the PriceLabs tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pricelabs_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for PriceLabs (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pricelabs_cancel_subscription`: Cancel the paid plan. Cancel every paid PriceLabs subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pricelabs\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with PriceLabs in Claude or ChatGPT?

Find listings without date overrides from next week on. Read the current nightly prices of one listing. Review occupancy, revenue and reservations. Review nudges and accept a price change. Set or remove a date override. Sync prices to the PMS now. See [what you can do](https://usefulapi.io/pricelabs/#uses) for the details.

### Is this an official PriceLabs product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by PriceLabs. The server calls the PriceLabs API with your own PriceLabs access, so it sees only the data that your account can see.

### How do I connect PriceLabs to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **PriceLabs by UsefulAPI** and the URL `https://pricelabs.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **PriceLabs Customer API key**. Then turn on **PriceLabs by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pricelabs https://pricelabs.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pricelabs/#connect).

### How do I connect PriceLabs to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **PriceLabs by UsefulAPI** and the URL `https://pricelabs.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **PriceLabs Customer API key**. Then install **PriceLabs by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted PriceLabs MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **PriceLabs Customer API key**. See [Before you connect](https://usefulapi.io/pricelabs/#setup) for where to find it.

### Do I put my PriceLabs key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **PriceLabs Customer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my PriceLabs credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the PriceLabs API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in PriceLabs.

### Can the AI change my PriceLabs data?

Yes, if you approve it. 5 of the 19 PriceLabs tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pricelabs_usage_status` is free). They do not change the limits of the PriceLabs API, which still apply. Each subscription covers this PriceLabs server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pricelabs_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pricelabs_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pricelabs_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a PriceLabs tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pricelabs_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [PriceLabs MCP server page](https://usefulapi.io/pricelabs/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
