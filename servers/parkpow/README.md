# ParkPow MCP server

> Read vehicles, visits and occupancy; edit vehicle records and tags, and add comments in ParkPow. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ParkPow).

- Server URL: https://parkpow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/parkpow/

## Connect ParkPow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ParkPow by UsefulAPI, URL https://parkpow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ParkPow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fparkpow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http parkpow https://parkpow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install parkpow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ParkPow by UsefulAPI' https://parkpow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add parkpow --url https://parkpow.usefulapi.io/mcp`, then `codex mcp login parkpow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ParkPow by UsefulAPI, URL https://parkpow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ParkPow by UsefulAPI, URL https://parkpow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://parkpow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ParkPow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get it from the ParkPow **API token page** (app.parkpow.com/accounts/token/). The token is used only to call the ParkPow API on your behalf and to derive a private account id. Plate and vehicle records are personal data: use them only as your privacy notice allows.

## Example requests

- Which vehicles visited our main car park this week?
- Find every visit for the plate AB12 CDE in the last 30 days.
- How many spaces are free at each of our parking sites right now?
- Add a comment to vehicle 123 that its permit has expired.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ParkPow server only.

## Tools (15)

### Read only (8)

- `parkpow_list_vehicles`: List vehicles. List vehicles in the account with make, model, colour, type, payment status and tags. Plate match is case-insensitive and exact unless you use license\_plate\_contains.
- `parkpow_list_visits`: List visits. List vehicle visits (camera sightings with plate, times and score), filterable by period, plate, site and vehicle details. Use start and end to keep the period small: pages past 100 fail, so use parkpow\_list\_visits\_large for big exports.
- `parkpow_list_visits_large`: List visits (large exports). List vehicle visits with cursor pagination, for large exports where parkpow\_list\_visits stops at page 100. Pass the cursor from the previous reply.
- `parkpow_get_visit`: Get a visit. Get one visit by id: vehicle, start and end cameras, times, duration, score and plate images.
- `parkpow_list_sites`: List sites. List parking lots (sites) with their cameras, number of parking spaces, current occupancy and occupancy percentage.
- `parkpow_get_site_occupancy`: Get site occupancy. Get the live parking occupancy of one site: total spaces, free spaces and current occupancy. Read-only, though ParkPow takes it as a POST.
- `parkpow_list_vehicle_tags`: List vehicle tags. List the vehicle tags defined in the account (ids and names).
- `parkpow_list_vehicle_comments`: List vehicle comments. List comments on vehicles, optionally for one vehicle id.

### Changes data (3)

- `parkpow_create_vehicle`: Create or update a vehicle. Create a vehicle, or update the existing vehicle that ParkPow matches to this plate, with the fields you send. Use it to add tenant, employee or permit data (field1 to field6 are free-text custom fields).
- `parkpow_set_vehicle_tag`: Set or clear a vehicle tag. Set a tag on a vehicle (checked = true) or clear it (checked = false). Repeating the same call gives the same result. Get ids from parkpow\_list\_vehicles and parkpow\_list\_vehicle\_tags.
- `parkpow_add_vehicle_comment`: Add a vehicle comment. Add a comment to a vehicle. Each call adds a new comment, so repeating it adds a duplicate.

### Your UsefulAPI plan (4)

- `parkpow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `parkpow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ParkPow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `parkpow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ParkPow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `parkpow_cancel_subscription`: Cancel the paid plan. Cancel every paid ParkPow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run parkpow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ParkPow in Claude or ChatGPT?

Check which vehicles visited a car park. Export a large set of visits. Show live parking occupancy by site. Look up a vehicle and its notes. Record a permit or tenant on a vehicle. Add a note when a permit expires. See [what you can do](https://usefulapi.io/parkpow/#uses) for the details.

### Is this an official ParkPow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ParkPow. The server calls the ParkPow API with your own ParkPow access, so it sees only the data that your account can see.

### How do I connect ParkPow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ParkPow by UsefulAPI** and the URL `https://parkpow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ParkPow API token**. Then turn on **ParkPow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http parkpow https://parkpow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/parkpow/#connect).

### How do I connect ParkPow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ParkPow by UsefulAPI** and the URL `https://parkpow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ParkPow API token**. Then install **ParkPow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ParkPow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ParkPow API token**. See [Before you connect](https://usefulapi.io/parkpow/#setup) for where to find it.

### Do I put my ParkPow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ParkPow API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ParkPow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ParkPow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ParkPow.

### Can the AI change my ParkPow data?

Yes, if you approve it. 3 of the 11 ParkPow tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`parkpow_usage_status` is free). They do not change the limits of the ParkPow API, which still apply. Each subscription covers this ParkPow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `parkpow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `parkpow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `parkpow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ParkPow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `parkpow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ParkPow MCP server page](https://usefulapi.io/parkpow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
