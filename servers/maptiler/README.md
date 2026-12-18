# MapTiler MCP server

> Geocoding, elevation, IP geolocation and coordinate transforms from the MapTiler Cloud API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MapTiler).

- Server URL: https://maptiler.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/maptiler/

## Connect MapTiler to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MapTiler by UsefulAPI, URL https://maptiler.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MapTiler%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmaptiler.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http maptiler https://maptiler.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install maptiler@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MapTiler by UsefulAPI' https://maptiler.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add maptiler --url https://maptiler.usefulapi.io/mcp`, then `codex mcp login maptiler`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MapTiler by UsefulAPI, URL https://maptiler.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MapTiler by UsefulAPI, URL https://maptiler.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://maptiler.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MapTiler API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in MapTiler Cloud → **Account → API keys** ([cloud.maptiler.com/account/keys](https://cloud.maptiler.com/account/keys/)). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the coordinates of 12 Rue de Rivoli, Paris.
- What address is at latitude 48.8584 and longitude 2.2945?
- How high above sea level is the summit of Snowdon?
- Convert the coordinates 530000, 180000 from British National Grid to latitude and longitude.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this MapTiler server only.

## Tools (12)

### Read only (8)

- `maptiler_geocode`: Forward geocode (search place by name). Search for a place, address, or POI by name and get matching locations as GeoJSON features. e.g. 'Zurich' or '1600 Pennsylvania Ave'.
- `maptiler_reverse_geocode`: Reverse geocode (place at coordinates). Find the place(s) at a given longitude/latitude, returned as GeoJSON features. API: GET /geocoding/{longitude},{latitude}.json.
- `maptiler_batch_geocode`: Batch forward geocode. Forward-geocode up to 50 queries in one request. Returns a JSON ARRAY of GeoJSON FeatureCollections, one per query, in order. API: GET /geocoding/{q1;q2;...}.json.
- `maptiler_geolocate_ip`: Geolocate IP address. Geolocates the IP address making the request — from a hosted Worker this is the server's egress IP, not the end-user's. API: GET /geolocation/ip.json.
- `maptiler_get_elevation`: Get elevation at coordinates. Look up ground elevation at up to 50 coordinates. Returns an array of \[lng, lat, elevation\] triples.
- `maptiler_transform_coordinates`: Transform coordinates between CRS. Transform up to 50 coordinate pairs from a source coordinate reference system to a target one (EPSG codes).
- `maptiler_search_coordinate_systems`: Search coordinate reference systems. Search MapTiler's CRS/EPSG database by free text or key:value filters (e.g. 'code:4326', 'kind:CRS-PROJCRS').
- `maptiler_get_data_features`: Get dataset features (GeoJSON). Fetch the GeoJSON FeatureCollection of a MapTiler-hosted dataset by its data id.

### Your UsefulAPI plan (4)

- `maptiler_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `maptiler_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MapTiler tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `maptiler_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MapTiler (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `maptiler_cancel_subscription`: Cancel the paid plan. Cancel every paid MapTiler subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run maptiler\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MapTiler in Claude or ChatGPT?

Find coordinates for a place or address, or the reverse. Geocode a list of addresses in one go. Look up the elevation of points. Convert coordinates between coordinate systems. Read the features of a hosted dataset. See [what you can do](https://usefulapi.io/maptiler/#uses) for the details.

### Is this an official MapTiler product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MapTiler. The server calls the MapTiler API with your own MapTiler access, so it sees only the data that your account can see.

### How do I connect MapTiler to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MapTiler by UsefulAPI** and the URL `https://maptiler.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MapTiler API key**. Then turn on **MapTiler by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http maptiler https://maptiler.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/maptiler/#connect).

### How do I connect MapTiler to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MapTiler by UsefulAPI** and the URL `https://maptiler.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MapTiler API key**. Then install **MapTiler by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MapTiler MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MapTiler API key**. See [Before you connect](https://usefulapi.io/maptiler/#setup) for where to find it.

### Do I put my MapTiler key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MapTiler API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MapTiler credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MapTiler API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MapTiler.

### Can the AI change my MapTiler data?

All 8 MapTiler tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`maptiler_usage_status` is free). They do not change the limits of the MapTiler API, which still apply. Each subscription covers this MapTiler server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `maptiler_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `maptiler_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `maptiler_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MapTiler tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `maptiler_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MapTiler MCP server page](https://usefulapi.io/maptiler/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
