# Deftship MCP server

> Quote rates, track parcels, check balance; create orders, buy labels and void shipments in Deftship. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Deftship).

- Server URL: https://deftship.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/deftship/

## Connect Deftship to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Deftship by UsefulAPI, URL https://deftship.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Deftship%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdeftship.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http deftship https://deftship.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install deftship@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Deftship by UsefulAPI' https://deftship.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add deftship --url https://deftship.usefulapi.io/mcp`, then `codex mcp login deftship`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Deftship by UsefulAPI, URL https://deftship.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Deftship by UsefulAPI, URL https://deftship.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://deftship.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Deftship API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Deftship open **Organisation → API** and generate a token for the environment you chose. A sandbox token never charges real money. A production token buys real labels from your balance. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Quote the cheapest UPS rate for a 2 kg parcel from our Berlin warehouse to Madrid.
- How much balance is left on our Deftship account?
- Track parcel 1Z999AA10123456784 and show its label URL.
- Validate this shipping address before we create the order.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Deftship server only.

## Tools (15)

### Read only (8)

- `deftship_check_balance`: Check account balance. Return your organisation's current Deftship balance and currency. Check it before buying a label.
- `deftship_get_address_book`: Get saved addresses. Fetch your saved addresses. 'from' records give ids for from\_address\_id and return\_address\_id. 'to' records are recipients: copy their fields into to\_address, because parcel tools take a full to\_address.
- `deftship_validate_address`: Validate an address. Validate an address before shipping to avoid correction surcharges. Returns suggested address candidates and whether the address is residential. Deftship API: POST /address/validate. Does not spend money.
- `deftship_get_service_names`: List carrier services. List carrier services and their service codes. Use 'shipment' for parcel and freight services, or 'pickup' for pickup services.
- `deftship_get_carrier_status`: Get carrier status. Check the current operational status of a carrier, such as known outages or degraded service.
- `deftship_get_parcel_rates`: Get parcel rates. Quote parcel rates from the allowed carriers for a from/to address and package list. Each rate has an id (rate\_id) for deftship\_ship\_parcel. Does not spend money. Pass carrier to quote one carrier only.
- `deftship_get_parcel`: Get or track a parcel. Fetch a parcel order's status, tracking numbers and label URL. Give exactly one of shipment\_order\_id or tracking\_number.
- `deftship_list_ecommerce_parcels`: List e-commerce draft parcels. List draft parcel orders imported from connected e-commerce platforms. Returns the first page only (up to 50 drafts): narrow the date, platform or order\_number filters to reach the rest. Vendor limit: 20 requests per minute.

### Changes data (3)

- `deftship_create_parcel_order`: Create a draft parcel order. WRITE: create a draft parcel order that appears on the Open Orders page. Does not buy a label. Returns shipment\_order\_id. Pass shipment\_order\_id to update an existing draft.
- `deftship_ship_parcel`: Buy a parcel label. WRITE, SPENDS MONEY: buy the label for a rate\_id from deftship\_get\_parcel\_rates. Charges your Deftship balance. Without confirm true it only returns a preview and sends nothing. Confirm with the user first.
- `deftship_void_parcel`: Void a parcel shipment. WRITE, IRREVERSIBLE: void a parcel order by shipment\_order\_id. May incur a void fee. Without confirm true it only returns a preview and sends nothing. Confirm with the user first.

### Your UsefulAPI plan (4)

- `deftship_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deftship_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Deftship tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deftship_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Deftship (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deftship_cancel_subscription`: Cancel the paid plan. Cancel every paid Deftship subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deftship\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Deftship in Claude or ChatGPT?

Compare parcel rates before a shipment. Validate a recipient address. Track a parcel and find its label URL. Review e-commerce draft parcels. Buy a label for a quoted rate. See [what you can do](https://usefulapi.io/deftship/#uses) for the details.

### Is this an official Deftship product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Deftship. The server calls the Deftship API with your own Deftship access, so it sees only the data that your account can see.

### How do I connect Deftship to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Deftship by UsefulAPI** and the URL `https://deftship.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment** and **Deftship API token**. Then turn on **Deftship by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http deftship https://deftship.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/deftship/#connect).

### How do I connect Deftship to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Deftship by UsefulAPI** and the URL `https://deftship.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment** and **Deftship API token**. Then install **Deftship by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Deftship MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment** and **Deftship API token**. See [Before you connect](https://usefulapi.io/deftship/#setup) for where to find them.

### Do I put my Deftship key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment** and **Deftship API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Deftship credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Deftship API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Deftship.

### Can the AI change my Deftship data?

Yes, if you approve it. 3 of the 11 Deftship tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deftship_usage_status` is free). They do not change the limits of the Deftship API, which still apply. Each subscription covers this Deftship server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deftship_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deftship_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deftship_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Deftship tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deftship_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Deftship MCP server page](https://usefulapi.io/deftship/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
