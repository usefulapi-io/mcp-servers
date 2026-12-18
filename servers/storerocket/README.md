# StoreRocket MCP server

> Read StoreRocket projects and store-locator locations; create and update locations. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by StoreRocket).

- Server URL: https://storerocket.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/storerocket/

## Connect StoreRocket to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name StoreRocket by UsefulAPI, URL https://storerocket.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=StoreRocket%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstorerocket.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http storerocket https://storerocket.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install storerocket@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'StoreRocket by UsefulAPI' https://storerocket.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add storerocket --url https://storerocket.usefulapi.io/mcp`, then `codex mcp login storerocket`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name StoreRocket by UsefulAPI, URL https://storerocket.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name StoreRocket by UsefulAPI, URL https://storerocket.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://storerocket.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StoreRocket API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it at **storerocket.io → API Tokens** (storerocket.io/app/api-tokens). Choose only the permissions you want the AI to have: location:read to look things up, location:update to edit, location:create to add; leave location:delete off. The API needs a project on the Business plan. Your token is used only to call the StoreRocket API on your behalf; it is never shown to anyone.

## Example requests

- List all my StoreRocket locations in Texas.
- Hide the Downtown Seattle location from the store locator.
- Change the phone number and Monday opening hours of my Portland store.
- Add a coming-soon location in Austin, hidden until it opens.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this StoreRocket server only.

## Tools (10)

### Read only (4)

- `storerocket_get_user`: Get user. The StoreRocket user the API token belongs to: id, name, email and company.
- `storerocket_list_projects`: List projects. List the StoreRocket projects (store locators) the token's user belongs to: public id, name, number of locations, status and plan. Use the id as project\_id in every location tool. Location tools need a project on the Business plan (API access).
- `storerocket_list_locations`: List locations. List the locations of a project (name, address, city, coordinates, phone, visibility, location type, marker, cover image), 25 per page by default, with optional filters on name, address, city, state, country and postal code and optional hours/filters/custom fields/calls to action. Needs the location:read permission.
- `storerocket_get_location`: Get location. One location by id, optionally with its opening hours, search filters, custom fields and calls to action. Needs the location:read permission.

### Changes data (2)

- `storerocket_create_location`: Create location. WRITE: add a location to a project's store locator. name and city are required; supply lat and lng for a precise pin (otherwise StoreRocket geocodes the address, which can be off). It appears on the live locator immediately unless visible is false, so set visible=false for a coming-soon or draft location. Opening hours: omit, or give all seven days. Creating twice makes two locations, so check storerocket\_list\_locations before retrying after an error. Needs the location:create permission.
- `storerocket_update_location`: Update location. WRITE: change selected fields of one location with a partial update (PATCH): only the fields you send change, everything else is kept. The change shows on the live locator at once. Use null to clear phone, email, url, socials or cover; hours accepts single days (hours:{mon:'09:00-17:00'}), null for a day clears it, hours:null removes the whole schedule; fields and calls\_to\_action merge by name (a null value removes that entry); filters REPLACES the list (\[\] clears it). To take a location off the locator without deleting it, set visible=false. An invalid value saves nothing. Needs the location:update permission.

### Your UsefulAPI plan (4)

- `storerocket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `storerocket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the StoreRocket tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `storerocket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for StoreRocket (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `storerocket_cancel_subscription`: Cancel the paid plan. Cancel every paid StoreRocket subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run storerocket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with StoreRocket in Claude or ChatGPT?

List the locations of a store locator. Check one location in detail. Add a new location. Change a location's phone, hours or visibility. See [what you can do](https://usefulapi.io/storerocket/#uses) for the details.

### Is this an official StoreRocket product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by StoreRocket. The server calls the StoreRocket API with your own StoreRocket access, so it sees only the data that your account can see.

### How do I connect StoreRocket to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **StoreRocket by UsefulAPI** and the URL `https://storerocket.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **StoreRocket API token**. Then turn on **StoreRocket by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http storerocket https://storerocket.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/storerocket/#connect).

### How do I connect StoreRocket to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **StoreRocket by UsefulAPI** and the URL `https://storerocket.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **StoreRocket API token**. Then install **StoreRocket by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted StoreRocket MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **StoreRocket API token**. See [Before you connect](https://usefulapi.io/storerocket/#setup) for where to find it.

### Do I put my StoreRocket key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **StoreRocket API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my StoreRocket credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the StoreRocket API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in StoreRocket.

### Can the AI change my StoreRocket data?

Yes, if you approve it. 2 of the 6 StoreRocket tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`storerocket_usage_status` is free). They do not change the limits of the StoreRocket API, which still apply. Each subscription covers this StoreRocket server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `storerocket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `storerocket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `storerocket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a StoreRocket tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `storerocket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [StoreRocket MCP server page](https://usefulapi.io/storerocket/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
