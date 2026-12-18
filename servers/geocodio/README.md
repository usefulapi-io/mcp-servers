# Geocodio MCP server

> Geocode and reverse-geocode addresses, measure distances, and manage lists in Geocodio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Geocodio).

- Server URL: https://geocodio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/geocodio/

## Connect Geocodio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Geocodio by UsefulAPI, URL https://geocodio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Geocodio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgeocodio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http geocodio https://geocodio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install geocodio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Geocodio by UsefulAPI' https://geocodio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add geocodio --url https://geocodio.usefulapi.io/mcp`, then `codex mcp login geocodio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Geocodio by UsefulAPI, URL https://geocodio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Geocodio by UsefulAPI, URL https://geocodio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://geocodio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Geocodio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one at dash.geocod.io/apikey. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What are the coordinates of 1600 Pennsylvania Ave NW, Washington DC?
- Geocode this list of 500 customer addresses and tell me how many failed.
- Which address is at coordinates 38.886672, -77.094735?
- How far is each of our five branches from 1109 N Highland St, Arlington VA, by driving?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Geocodio server only.

## Tools (15)

### Read only (10)

- `geocodio_geocode_address`: Geocode one address. Forward geocoding: turn one address into coordinates and standard address parts. Pass q, or the parts (street, city, state\_province, postal\_code).
- `geocodio_geocode_batch`: Geocode many addresses. Batch forward geocoding for up to 1000 addresses in one call. Geocodio REST: POST /geocode with a JSON array. Each address and each field is one lookup.
- `geocodio_reverse_coordinates`: Reverse geocode one point. Reverse geocoding: turn one latitude and longitude into the nearest address.
- `geocodio_reverse_batch`: Reverse geocode many points. Batch reverse geocoding for up to 1000 'lat,lng' strings in one call. Geocodio REST: POST /reverse with a JSON array.
- `geocodio_parse_address`: Parse an address. Split one free-form address into its components (street, city, state, zip).
- `geocodio_distance_from_origin`: Distances from one origin. Distance and drive time from one origin to up to many destinations. Addresses or 'lat,lng' strings work.
- `geocodio_distance_matrix`: Distance matrix. Distances between many origins and many destinations, or one-to-one pairs. Geocodio REST: POST /distance-matrix. Each origin-destination pair is one lookup.
- `geocodio_list_spreadsheets`: List uploaded spreadsheets. Show the geocoding lists (uploaded spreadsheets) on the account, one page at a time. Geocodio REST: GET /lists. Needs a key with list access.
- `geocodio_get_list_status`: Get list status. Show the processing status of one geocoding list (WAITING, PROCESSING, COMPLETED or FAILED).
- `geocodio_download_list_results`: Download list results. Download the results of a COMPLETED geocoding list as CSV text. Geocodio REST: GET /lists/{id}/download. Large lists can exceed the result cap.

### Changes data (1)

- `geocodio_delete_list`: Delete a list. Delete one geocoding list and its results from the account. This cannot be undone.

### Your UsefulAPI plan (4)

- `geocodio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `geocodio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Geocodio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `geocodio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Geocodio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `geocodio_cancel_subscription`: Cancel the paid plan. Cancel every paid Geocodio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run geocodio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Geocodio in Claude or ChatGPT?

Geocode a customer address. Geocode a batch of addresses. Find the address at a point. Measure distances to branches. Check the results of uploaded lists. Delete an old geocoding list. See [what you can do](https://usefulapi.io/geocodio/#uses) for the details.

### Is this an official Geocodio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Geocodio. The server calls the Geocodio API with your own Geocodio access, so it sees only the data that your account can see.

### How do I connect Geocodio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Geocodio by UsefulAPI** and the URL `https://geocodio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Geocodio API key**. Then turn on **Geocodio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http geocodio https://geocodio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/geocodio/#connect).

### How do I connect Geocodio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Geocodio by UsefulAPI** and the URL `https://geocodio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Geocodio API key**. Then install **Geocodio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Geocodio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Geocodio API key**. See [Before you connect](https://usefulapi.io/geocodio/#setup) for where to find it.

### Do I put my Geocodio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Geocodio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Geocodio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Geocodio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Geocodio.

### Can the AI change my Geocodio data?

Yes, if you approve it. 1 of the 11 Geocodio tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`geocodio_usage_status` is free). They do not change the limits of the Geocodio API, which still apply. Each subscription covers this Geocodio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `geocodio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `geocodio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `geocodio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Geocodio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `geocodio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Geocodio MCP server page](https://usefulapi.io/geocodio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
