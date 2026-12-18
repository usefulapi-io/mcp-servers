# AssetTiger MCP server

> Find assets and stock, read asset events; create assets and check them in or out in AssetTiger. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AssetTiger).

- Server URL: https://assettiger.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/assettiger/

## Connect AssetTiger to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AssetTiger by UsefulAPI, URL https://assettiger.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AssetTiger%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fassettiger.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http assettiger https://assettiger.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install assettiger@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AssetTiger by UsefulAPI' https://assettiger.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add assettiger --url https://assettiger.usefulapi.io/mcp`, then `codex mcp login assettiger`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AssetTiger by UsefulAPI, URL https://assettiger.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AssetTiger by UsefulAPI, URL https://assettiger.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://assettiger.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AssetTiger API token** and **AssetTiger auth token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In AssetTiger open **Settings → API Configuration** and generate an **APIToken** and an **AuthToken**. The API needs a paid plan. Your tokens are used only to call your own AssetTiger account and are never shown to anyone.

## Example requests

- Which assets are checked out to Maria Jansen right now?
- List the assets in the Berlin site that are in the repair category.
- Check out asset 1042 to person 17 and send no email.
- Show the events and history of asset 2210.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AssetTiger server only.

## Tools (21)

### Read only (14)

- `assettiger_list_assets`: List assets. List assets with optional filters by category, site, location, department, person or customer, plus search and paging. Good first call to find a refId.
- `assettiger_get_asset`: Get an asset. Get one asset by refId, with its details and, if asked, its current event and custom fields.
- `assettiger_get_asset_events`: List an asset's events. List the events of one asset (check-outs, check-ins, repairs, lost, broken and others).
- `assettiger_get_asset_history`: Get an asset's history. Get the change history of one asset, optionally between two dates.
- `assettiger_list_sites`: List sites. List sites (physical places an organisation owns or rents).
- `assettiger_list_locations`: List locations in a site. List the locations (rooms, shelves, areas) inside one site.
- `assettiger_list_categories`: List categories. List asset categories.
- `assettiger_list_persons`: List persons. List persons (staff or users who can hold assets).
- `assettiger_list_customers`: List customers. List customers (external parties that can hold assets).
- `assettiger_list_departments`: List departments. List departments.
- `assettiger_list_maintenances`: List maintenance records. List maintenance records, optionally for one site or location.
- `assettiger_list_contracts`: List contracts. List contracts. Needs the Contracts feature on the customer's plan.
- `assettiger_list_inventories`: List inventory items. List consumable inventory items (stock lines), with search and paging. Needs the Inventory feature on the plan.
- `assettiger_get_inventory_stock_summary`: Get an inventory item's stock summary. Get the stock summary (quantities in and out) of one inventory item.

### Changes data (3)

- `assettiger_create_asset`: Create an asset. Create one asset in the organisation's AssetTiger account. assetTagId and description are required. Creates a new record each call, so do not retry blindly.
- `assettiger_check_out_asset`: Check out an asset. Check an asset out to a person, a customer or a site/location. Sends no email unless sendEmail is true.
- `assettiger_check_in_asset`: Check in an asset. Return a checked-out asset and optionally move it to a new site, location or department. Sends no email unless sendEmail is true.

### Your UsefulAPI plan (4)

- `assettiger_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `assettiger_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AssetTiger tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `assettiger_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AssetTiger (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `assettiger_cancel_subscription`: Cancel the paid plan. Cancel every paid AssetTiger subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run assettiger\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AssetTiger in Claude or ChatGPT?

Find the assets checked out to a person. Read the events and history of an asset. Review maintenance by site and location. Check an asset out to a person or customer. Register a new asset. See [what you can do](https://usefulapi.io/assettiger/#uses) for the details.

### Is this an official AssetTiger product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AssetTiger. The server calls the AssetTiger API with your own AssetTiger access, so it sees only the data that your account can see.

### How do I connect AssetTiger to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AssetTiger by UsefulAPI** and the URL `https://assettiger.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AssetTiger API token** and **AssetTiger auth token**. Then turn on **AssetTiger by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http assettiger https://assettiger.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/assettiger/#connect).

### How do I connect AssetTiger to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AssetTiger by UsefulAPI** and the URL `https://assettiger.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AssetTiger API token** and **AssetTiger auth token**. Then install **AssetTiger by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AssetTiger MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AssetTiger API token** and **AssetTiger auth token**. See [Before you connect](https://usefulapi.io/assettiger/#setup) for where to find them.

### Do I put my AssetTiger key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AssetTiger API token** and **AssetTiger auth token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AssetTiger credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AssetTiger API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AssetTiger.

### Can the AI change my AssetTiger data?

Yes, if you approve it. 3 of the 17 AssetTiger tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`assettiger_usage_status` is free). They do not change the limits of the AssetTiger API, which still apply. Each subscription covers this AssetTiger server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `assettiger_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `assettiger_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `assettiger_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AssetTiger tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `assettiger_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AssetTiger MCP server page](https://usefulapi.io/assettiger/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
