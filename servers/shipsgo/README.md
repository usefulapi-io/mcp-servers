# ShipsGo MCP server

> Track ocean containers and air cargo, read their routes, and manage shipments in ShipsGo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ShipsGo).

- Server URL: https://shipsgo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/shipsgo/

## Connect ShipsGo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ShipsGo by UsefulAPI, URL https://shipsgo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ShipsGo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fshipsgo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http shipsgo https://shipsgo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install shipsgo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ShipsGo by UsefulAPI' https://shipsgo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add shipsgo --url https://shipsgo.usefulapi.io/mcp`, then `codex mcp login shipsgo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ShipsGo by UsefulAPI, URL https://shipsgo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ShipsGo by UsefulAPI, URL https://shipsgo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://shipsgo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipsGo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your ShipsGo dashboard, in the **ShipsGo API** section. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Where is our ocean container MSCU1234567 right now?
- List all ocean shipments that are still sailing, with their carriers.
- Start tracking booking MEDUQY000000 with carrier MSCU.
- Show the route of our air shipment with AWB 333-88888888.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ShipsGo server only.

## Tools (17)

### Read only (7)

- `shipsgo_list_ocean_carriers`: List ocean carriers. List the ocean carriers ShipsGo supports, with their SCAC codes and status. Use the codes in ocean shipment tools.
- `shipsgo_list_ocean_shipments`: List ocean shipments. List ocean container shipments on the account with status, carrier, route and dates. Filter by status, carrier, reference or container number. A sub-account with the Co-Worker role sees only its own shipments.
- `shipsgo_get_ocean_shipment`: Get an ocean shipment. Get one ocean shipment with its status, containers, carrier and movement events.
- `shipsgo_get_ocean_route`: Get an ocean shipment route. Get the route of one ocean shipment as GeoJSON (ports and track points).
- `shipsgo_list_air_shipments`: List air shipments. List air cargo shipments on the account with status and dates. Filter by status, reference or AWB number. A sub-account with the Co-Worker role sees only its own shipments.
- `shipsgo_get_air_shipment`: Get an air shipment. Get one air shipment with its status, movements and AWB details.
- `shipsgo_get_air_route`: Get an air shipment route. Get the route of one air shipment as GeoJSON (airports and track points).

### Changes data (6)

- `shipsgo_create_ocean_shipment`: Create an ocean shipment. Start tracking an ocean shipment by booking number or container number. Creating a shipment uses account credits (HTTP 402 when none are left). A repeat with the same reference and booking number (or container number when no booking number is given) returns HTTP 409 with the existing shipment, at no cost.
- `shipsgo_update_ocean_shipment`: Update an ocean shipment. Change the reference of an ocean shipment. Only the reference can be changed here.
- `shipsgo_delete_ocean_shipment`: Delete an ocean shipment. Delete an ocean shipment from the account. Tracking stops and the shipment cannot be restored by this server.
- `shipsgo_create_air_shipment`: Create an air shipment. Start tracking an air cargo shipment by AWB number. Creating a shipment uses account credits (HTTP 402 when none are left). A repeat with the same AWB number (and the same reference, when one is given) returns HTTP 409 with the existing shipment, at no cost.
- `shipsgo_update_air_shipment`: Update an air shipment. Change the reference of an air shipment. Only the reference can be changed here.
- `shipsgo_delete_air_shipment`: Delete an air shipment. Delete an air shipment from the account. Tracking stops and the shipment cannot be restored by this server.

### Your UsefulAPI plan (4)

- `shipsgo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `shipsgo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ShipsGo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `shipsgo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ShipsGo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `shipsgo_cancel_subscription`: Cancel the paid plan. Cancel every paid ShipsGo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run shipsgo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ShipsGo in Claude or ChatGPT?

Start tracking an ocean shipment. Read the route of a shipment. List ocean shipments by status or carrier. Find an air cargo shipment by its AWB number. Change the reference of a shipment. Delete a shipment after approval. See [what you can do](https://usefulapi.io/shipsgo/#uses) for the details.

### Is this an official ShipsGo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ShipsGo. The server calls the ShipsGo API with your own ShipsGo access, so it sees only the data that your account can see.

### How do I connect ShipsGo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ShipsGo by UsefulAPI** and the URL `https://shipsgo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ShipsGo API token**. Then turn on **ShipsGo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http shipsgo https://shipsgo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/shipsgo/#connect).

### How do I connect ShipsGo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ShipsGo by UsefulAPI** and the URL `https://shipsgo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ShipsGo API token**. Then install **ShipsGo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ShipsGo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ShipsGo API token**. See [Before you connect](https://usefulapi.io/shipsgo/#setup) for where to find it.

### Do I put my ShipsGo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ShipsGo API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ShipsGo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ShipsGo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ShipsGo.

### Can the AI change my ShipsGo data?

Yes, if you approve it. 6 of the 13 ShipsGo tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`shipsgo_usage_status` is free). They do not change the limits of the ShipsGo API, which still apply. Each subscription covers this ShipsGo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `shipsgo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `shipsgo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `shipsgo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ShipsGo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `shipsgo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ShipsGo MCP server page](https://usefulapi.io/shipsgo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
