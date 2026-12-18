# Navixy MCP server

> Read assets, devices, live positions, trips and stops; list geofences in Navixy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Navixy).

- Server URL: https://navixy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/navixy/

## Connect Navixy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Navixy by UsefulAPI, URL https://navixy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Navixy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnavixy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http navixy https://navixy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install navixy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Navixy by UsefulAPI' https://navixy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add navixy --url https://navixy.usefulapi.io/mcp`, then `codex mcp login navixy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Navixy by UsefulAPI, URL https://navixy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Navixy by UsefulAPI, URL https://navixy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://navixy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Navixy API key (starts with nvx_)** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Navixy Console under **API keys** (the organization owner or an administrator does this). It starts with **nvx_**. Choose the region where your organization is hosted. Paste the workspace ID only if the key covers several workspaces.

## Example requests

- Which of our vehicles are moving right now, and which are parked?
- Which devices in our workspace are offline since yesterday?
- Show the trips and stops of asset 42 for yesterday.
- List our geofences and points of interest.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Navixy server only.

## Tools (15)

### Read only (11)

- `navixy_get_workspace`: Get the workspace. Show the workspace that the API key reaches: its id, title, whether it is active, and its organization id. Good first call to confirm the connection. Navixy GraphQL: bdr.workspace.
- `navixy_list_assets`: List assets. List the assets (vehicles, equipment and other tracked objects) in the workspace, with their type and primary device. Filter by title or asset type. Navixy GraphQL: bdr.assets.
- `navixy_get_asset`: Get an asset. Get one asset by id: its type, its primary device with status, and the asset groups it belongs to. Navixy GraphQL: bdr.asset.
- `navixy_list_devices`: List devices. List the GPS trackers and sensors in the workspace, with their status, model, vendor and the asset they are linked to. Filter by title, identifier (such as an IMEI) or status. Navixy GraphQL: bdr.devices.
- `navixy_get_device`: Get a device. Get one device by id: its status, model, vendor, type, identifiers (such as IMEI) and the asset it is linked to. Navixy GraphQL: bdr.device.
- `navixy_list_asset_groups`: List asset groups. List the asset groups of the workspace (typed, colour-coded collections of assets for fleet segmentation). Filter by title. Navixy GraphQL: bdr.assetGroups.
- `navixy_list_geo_objects`: List geofences and points of interest. List the geofences, points of interest and routes of the workspace, with their type. The geometry is not returned. Navixy GraphQL: bdr.geoObjects.
- `navixy_list_asset_states`: List live asset states. List the live state of assets: last position, speed, motion (moving, stopped, parked), connectivity (online, offline, never reported) and recent readings of the primary device. Use the filters to find, for example, all offline vehicles. Navixy GraphQL: tracking.assetStates.
- `navixy_get_asset_state`: Get the live state of an asset. Get the live state of one asset: position, speed, motion, connectivity, readings and recent events of every linked device. Navixy GraphQL: tracking.assetState.
- `navixy_get_device_state`: Get the live state of a device. Get the live state of one device (GPS tracker or sensor): position, speed, motion, connectivity, readings and recent events. Navixy GraphQL: tracking.deviceState.
- `navixy_get_asset_timeline`: Get the trips and stops of an asset. Get the trips (tracks) and stops of an asset in a time range, with distance, driving time, stop time and the start and end points. Route points are not returned. The range is limited by the vendor. Navixy GraphQL: tracking.assetTimeline.

### Your UsefulAPI plan (4)

- `navixy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `navixy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Navixy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `navixy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Navixy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `navixy_cancel_subscription`: Cancel the paid plan. Cancel every paid Navixy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run navixy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Navixy in Claude or ChatGPT?

See which vehicles are moving now. Find devices that went offline. Review the trips and stops of a vehicle. List geofences and asset groups. See [what you can do](https://usefulapi.io/navixy/#uses) for the details.

### Is this an official Navixy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Navixy. The server calls the Navixy API with your own Navixy access, so it sees only the data that your account can see.

### How do I connect Navixy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Navixy by UsefulAPI** and the URL `https://navixy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Navixy API key (starts with nvx_)** and **Region**. Then turn on **Navixy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http navixy https://navixy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/navixy/#connect).

### How do I connect Navixy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Navixy by UsefulAPI** and the URL `https://navixy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Navixy API key (starts with nvx_)** and **Region**. Then install **Navixy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Navixy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Navixy API key (starts with nvx_)** and **Region**. See [Before you connect](https://usefulapi.io/navixy/#setup) for where to find them.

### Do I put my Navixy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Navixy API key (starts with nvx_)** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Navixy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Navixy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Navixy.

### Can the AI change my Navixy data?

All 11 Navixy tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`navixy_usage_status` is free). They do not change the limits of the Navixy API, which still apply. Each subscription covers this Navixy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `navixy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `navixy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `navixy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Navixy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `navixy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Navixy MCP server page](https://usefulapi.io/navixy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
