# Agro API MCP server

> Read satellite, NDVI, weather and soil data; create and delete fields in Agro API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Agro API).

- Server URL: https://agro-api.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agro-api/

## Connect Agro API to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Agro API by UsefulAPI, URL https://agro-api.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Agro%20API%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagro-api.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agro-api https://agro-api.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agro-api@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Agro API by UsefulAPI' https://agro-api.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agro-api --url https://agro-api.usefulapi.io/mcp`, then `codex mcp login agro-api`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Agro API by UsefulAPI, URL https://agro-api.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Agro API by UsefulAPI, URL https://agro-api.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agro-api.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Agro API account on the **API keys** tab. The key is sent only to api.agromonitoring.com on your behalf, is never shown to anyone and is never written to a log.

## Example requests

- List my fields and their areas in hectares.
- Show the NDVI history of my field 'north meadow' for the last 60 days.
- What is the 5-day weather forecast at latitude 52.37, longitude 4.89?
- Find satellite images of my field from last month and summarise the dates.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Agro API server only.

## Tools (21)

### Read only (14)

- `agroapi_list_polygons`: List polygons. List your polygons with id, name, area in hectares and centre. Start here to find a polygon id for the other tools.
- `agroapi_get_polygon`: Get a polygon. Get one polygon by id: geometry, name, area and centre.
- `agroapi_search_images`: Search satellite images. Find satellite images (Landsat-8 and Sentinel-2) of a polygon between two Unix times, with each image date and its image, tile and statistics links. The API key is removed from the links; add your own appid to open them.
- `agroapi_get_ndvi_history`: Get NDVI history. Get NDVI (vegetation index) statistics for a polygon over a time range. Choose the satellite with type: l8 (Landsat-8) or s2 (Sentinel-2). The vendor limits the long archive to its Corporate account.
- `agroapi_get_current_weather`: Get current weather. Get the current weather at a latitude and longitude.
- `agroapi_get_forecast_weather`: Get weather forecast. Get the 5-day weather forecast with 3-hour steps at a latitude and longitude.
- `agroapi_get_historical_weather`: Get historical weather. Get past weather at a latitude and longitude between two Unix times. Not in the free account.
- `agroapi_get_accumulated_temperature`: Get accumulated temperature. Get the accumulated temperature (growing degree sum above a threshold) at a latitude and longitude between two Unix times. Not in the free account.
- `agroapi_get_accumulated_precipitation`: Get accumulated precipitation. Get the accumulated precipitation at a latitude and longitude between two Unix times. Not in the free account.
- `agroapi_get_current_soil`: Get current soil data. Get the current soil temperature and moisture for a polygon.
- `agroapi_get_historical_soil`: Get historical soil data. Get soil temperature and moisture for a polygon between two Unix times. Not in the free account.
- `agroapi_get_current_uvi`: Get current UV index. Get the current UV index for a polygon.
- `agroapi_get_forecast_uvi`: Get UV index forecast. Get the UV index forecast for a polygon. cnt limits the number of values.
- `agroapi_get_historical_uvi`: Get historical UV index. Get the UV index for a polygon between two Unix times. Not in the free account.

### Changes data (3)

- `agroapi_create_polygon`: Create a polygon. Create a polygon (a field) from a GeoJSON Feature with a Polygon geometry, in \[longitude, latitude\] order. The vendor blocks a duplicate unless duplicated=true. Writes to your account.
- `agroapi_update_polygon`: Rename a polygon. Change the name of one polygon. Writes to your account.
- `agroapi_delete_polygon`: Delete a polygon. Delete one polygon from your account. This cannot be undone through the API.

### Your UsefulAPI plan (4)

- `agroapi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agroapi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Agro API tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agroapi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Agro API (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agroapi_cancel_subscription`: Cancel the paid plan. Cancel every paid Agro API subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agroapi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Agro API in Claude or ChatGPT?

List fields and their size in hectares. Track crop health with satellite images and NDVI. Check the weather at a farm location. Read soil and UV data for a field. Add a new field from its boundary. See [what you can do](https://usefulapi.io/agro-api/#uses) for the details.

### Is this an official Agro API product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Agro API. The server calls the Agro API API with your own Agro API access, so it sees only the data that your account can see.

### How do I connect Agro API to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Agro API by UsefulAPI** and the URL `https://agro-api.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Agro API key**. Then turn on **Agro API by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agro-api https://agro-api.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agro-api/#connect).

### How do I connect Agro API to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Agro API by UsefulAPI** and the URL `https://agro-api.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Agro API key**. Then install **Agro API by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Agro API MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Agro API key**. See [Before you connect](https://usefulapi.io/agro-api/#setup) for where to find it.

### Do I put my Agro API key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Agro API credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Agro API API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Agro API.

### Can the AI change my Agro API data?

Yes, if you approve it. 3 of the 17 Agro API tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agroapi_usage_status` is free). They do not change the limits of the Agro API API, which still apply. Each subscription covers this Agro API server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agroapi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agroapi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agroapi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Agro API tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agroapi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Agro API MCP server page](https://usefulapi.io/agro-api/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
