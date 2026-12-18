# RaspberryPints MCP server

> Read taps, beers and pours; add beers and tap them in RaspberryPints. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RaspberryPints).

- Server URL: https://raspberrypints.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/raspberrypints/

## Connect RaspberryPints to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RaspberryPints by UsefulAPI, URL https://raspberrypints.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RaspberryPints%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fraspberrypints.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http raspberrypints https://raspberrypints.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install raspberrypints@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RaspberryPints by UsefulAPI' https://raspberrypints.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add raspberrypints --url https://raspberrypints.usefulapi.io/mcp`, then `codex mcp login raspberrypints`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RaspberryPints by UsefulAPI, URL https://raspberrypints.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RaspberryPints by UsefulAPI, URL https://raspberrypints.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://raspberrypints.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brewery ID** and **Partner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the RaspberryPints admin panel under **API Keys** (Owner access). The brewery ID is shown on the same page. The Partner API needs an active **Professional** license. Your key is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which beers are on tap at our brewery right now?
- Show the pours recorded today and which tap each came from.
- Put the Hazy IPA on tap 5 with a 1984 oz keg.
- List our beers and their ABV, IBU and style.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this RaspberryPints server only.

## Tools (19)

### Read only (10)

- `raspberrypints_get_brewery`: Get the brewery. Get the brewery that the API key belongs to: name, subdomain and type. Good first call to confirm the connection.
- `raspberrypints_list_beers`: List beers. List the beers in the brewery's menu: name, style, ABV, IBU, SRM, price and externalId.
- `raspberrypints_get_beer`: Get a beer. Get one beer by its RaspberryPints beer id.
- `raspberrypints_get_beer_by_external_id`: Get a beer by external id. Get one beer by the externalId your system set on it.
- `raspberrypints_list_taps`: List taps. List the brewery's taps with the beer on each tap and the active keg session (volume start and remaining).
- `raspberrypints_get_tap`: Get a tap. Get one tap with its beer and active keg session.
- `raspberrypints_get_tap_by_external_id`: Get a tap by external id. Get one tap by the externalId your system set on it.
- `raspberrypints_get_taplist`: Get the taplist. Get the brewery's taplist: its taplist id and brewery id.
- `raspberrypints_list_pours`: List pours. List recorded pours, newest first. Pass 'since' (ISO 8601) for incremental sync, and 'tap\_id' to scope to one tap.
- `raspberrypints_get_pour_by_external_id`: Get a pour by external id. Get one recorded pour by the externalId your system set on it.

### Changes data (5)

- `raspberrypints_create_beer`: Create a beer. Add a beer to the brewery's menu. Name, style, ABV, IBU, SRM and brewery name are required.
- `raspberrypints_update_beer`: Update a beer. Update a beer on the brewery's menu. The API requires name, style, ABV, IBU, SRM and brewery name on every update: read the beer first and resend them.
- `raspberrypints_create_tap`: Create a tap. Add a tap to a taplist. The license tier caps the tap count: at the cap the API returns TAP\_LIMIT\_EXCEEDED.
- `raspberrypints_tap_beer`: Tap a beer. Put a beer on a tap and start a keg session. A tap with an active session returns 409: untap it first.
- `raspberrypints_untap_tap`: Untap a tap. Remove the current beer and its session from a tap.

### Your UsefulAPI plan (4)

- `raspberrypints_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `raspberrypints_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RaspberryPints tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `raspberrypints_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RaspberryPints (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `raspberrypints_cancel_subscription`: Cancel the paid plan. Cancel every paid RaspberryPints subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run raspberrypints\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RaspberryPints in Claude or ChatGPT?

Check what is on tap right now. Review recent pours for one tap. Look up beers by style, ABV and IBU. Add a beer to the menu and put it on tap. Swap the beer on a tap. See [what you can do](https://usefulapi.io/raspberrypints/#uses) for the details.

### Is this an official RaspberryPints product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RaspberryPints. The server calls the RaspberryPints API with your own RaspberryPints access, so it sees only the data that your account can see.

### How do I connect RaspberryPints to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RaspberryPints by UsefulAPI** and the URL `https://raspberrypints.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Brewery ID** and **Partner API key**. Then turn on **RaspberryPints by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http raspberrypints https://raspberrypints.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/raspberrypints/#connect).

### How do I connect RaspberryPints to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RaspberryPints by UsefulAPI** and the URL `https://raspberrypints.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Brewery ID** and **Partner API key**. Then install **RaspberryPints by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RaspberryPints MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Brewery ID** and **Partner API key**. See [Before you connect](https://usefulapi.io/raspberrypints/#setup) for where to find them.

### Do I put my RaspberryPints key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Brewery ID** and **Partner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RaspberryPints credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RaspberryPints API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RaspberryPints.

### Can the AI change my RaspberryPints data?

Yes, if you approve it. 5 of the 15 RaspberryPints tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`raspberrypints_usage_status` is free). They do not change the limits of the RaspberryPints API, which still apply. Each subscription covers this RaspberryPints server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `raspberrypints_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `raspberrypints_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `raspberrypints_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RaspberryPints tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `raspberrypints_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RaspberryPints MCP server page](https://usefulapi.io/raspberrypints/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
