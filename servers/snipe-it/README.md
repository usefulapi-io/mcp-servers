# Snipe-IT MCP server

> Find assets, users and licenses, and check assets out or in in Snipe-IT. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Snipe-IT).

- Server URL: https://snipe-it.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/snipe-it/

## Connect Snipe-IT to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Snipe-IT by UsefulAPI, URL https://snipe-it.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Snipe-IT%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsnipe-it.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http snipe-it https://snipe-it.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install snipe-it@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Snipe-IT by UsefulAPI' https://snipe-it.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add snipe-it --url https://snipe-it.usefulapi.io/mcp`, then `codex mcp login snipe-it`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Snipe-IT by UsefulAPI, URL https://snipe-it.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Snipe-IT by UsefulAPI, URL https://snipe-it.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://snipe-it.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Snipe-IT address** and **Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Snipe-IT: your **account menu (top right) → Manage API Keys → Create new token**. The token acts with your permissions, so a dedicated Snipe-IT user makes its activity easy to track. The address is the one you log in at, for example `https://assets.example.com`: a public `https://` address on the standard port, without a path. Snipe-IT must be reachable from the internet. Your token is used only to call the Snipe-IT API on your behalf; it is never shown to anyone.

## Example requests

- Which assets are checked out to Sam Ortiz right now?
- Find the laptop with serial number C02XYZ and show its status.
- List the software licenses that are almost out of seats.
- Check out asset ASSET-0042 to the London office.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Snipe-IT server only.

## Tools (23)

### Read only (17)

- `snipeit_get_me`: Get the connected user. Get the Snipe-IT user this connection acts as: name, username, department, location and permissions. Good first call to confirm the connection.
- `snipeit_list_hardware`: List assets. List assets (hardware), with status, model, location and assignment. Filter by model, category, location, company, status or assignee.
- `snipeit_get_hardware`: Get an asset. Get one asset by its numeric id: asset tag, serial, model, status, assignment, custom fields and checkout history.
- `snipeit_find_hardware_by_tag`: Find an asset by asset tag. Find one asset by its asset tag, for example ASSET-0001.
- `snipeit_find_hardware_by_serial`: Find an asset by serial number. Find one asset by its serial number.
- `snipeit_list_overdue_audits`: List overdue asset audits. List assets whose physical audit is overdue.
- `snipeit_list_users`: List users. List the users (people) in Snipe-IT, with department and location. Search by name, username, email or employee number.
- `snipeit_get_user`: Get a user. Get one user by numeric id, with department, location, groups and permissions.
- `snipeit_list_user_assets`: List assets assigned to a user. List the assets currently checked out to one user.
- `snipeit_list_licenses`: List software licenses. List software licenses with seat counts and expiry.
- `snipeit_get_license`: Get a software license. Get one software license by numeric id: seats, product key holder, expiry and supplier.
- `snipeit_list_license_seats`: List license seats. List the seats of one software license and who holds each seat.
- `snipeit_list_models`: List asset models. List asset models (the product definitions that assets are created from).
- `snipeit_list_categories`: List categories. List categories (asset, accessory, consumable, component or license).
- `snipeit_list_locations`: List locations. List locations (sites, buildings or rooms) with their addresses.
- `snipeit_list_status_labels`: List status labels. List status labels (for example Ready to Deploy, Deployed, Broken, Archived) with their ids. Use the ids for status filters and checkouts.
- `snipeit_get_activity_report`: Get the activity report. Read the activity log: who checked out, edited or deleted what, and when. Filter by target or item.

### Changes data (2)

- `snipeit_checkout_hardware`: Check out an asset. Check an asset out to a user, another asset or a location. Changes who holds the asset and sets its status label.
- `snipeit_checkin_hardware`: Check in an asset. Check an asset back in: it leaves its holder and gets the status label you give.

### Your UsefulAPI plan (4)

- `snipeit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `snipeit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Snipe-IT tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `snipeit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Snipe-IT (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `snipeit_cancel_subscription`: Cancel the paid plan. Cancel every paid Snipe-IT subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run snipeit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Snipe-IT in Claude or ChatGPT?

Find an asset and its current holder. List what one person holds. Find licenses that are almost out of seats. Check an asset out or back in. Find assets with overdue audits. See [what you can do](https://usefulapi.io/snipe-it/#uses) for the details.

### Is this an official Snipe-IT product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Snipe-IT. The server calls the Snipe-IT API with your own Snipe-IT access, so it sees only the data that your account can see.

### How do I connect Snipe-IT to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Snipe-IT by UsefulAPI** and the URL `https://snipe-it.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Snipe-IT address** and **Personal API token**. Then turn on **Snipe-IT by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http snipe-it https://snipe-it.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/snipe-it/#connect).

### How do I connect Snipe-IT to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Snipe-IT by UsefulAPI** and the URL `https://snipe-it.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Snipe-IT address** and **Personal API token**. Then install **Snipe-IT by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Snipe-IT MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Snipe-IT address** and **Personal API token**. See [Before you connect](https://usefulapi.io/snipe-it/#setup) for where to find them.

### Do I put my Snipe-IT key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Snipe-IT address** and **Personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Snipe-IT credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Snipe-IT API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Snipe-IT.

### Can the AI change my Snipe-IT data?

Yes, if you approve it. 2 of the 19 Snipe-IT tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`snipeit_usage_status` is free). They do not change the limits of the Snipe-IT API, which still apply. Each subscription covers this Snipe-IT server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `snipeit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `snipeit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `snipeit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Snipe-IT tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `snipeit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Snipe-IT MCP server page](https://usefulapi.io/snipe-it/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
