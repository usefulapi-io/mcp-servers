# Elite EXTRA MCP server

> Read customers, dealers, drivers, vehicles, rates, orders and returns in Elite EXTRA. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Elite EXTRA).

- Server URL: https://elite-extra.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/elite-extra/

## Connect Elite EXTRA to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Elite EXTRA by UsefulAPI, URL https://elite-extra.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Elite%20EXTRA%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Felite-extra.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http elite-extra https://elite-extra.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install elite-extra@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Elite EXTRA by UsefulAPI' https://elite-extra.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add elite-extra --url https://elite-extra.usefulapi.io/mcp`, then `codex mcp login elite-extra`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Elite EXTRA by UsefulAPI, URL https://elite-extra.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Elite EXTRA by UsefulAPI, URL https://elite-extra.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://elite-extra.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elite EXTRA site**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The site is the first part of your EXTRA address (`https://**yoursite**.eliteextra.com`). Use a user name and password of your EXTRA site that is allowed to use the API; ask your EXTRA administrator if you are not sure. This server only reads data: it creates, changes and deletes nothing. Requested data passes to your chosen AI client and its LLM provider. Change the password in EXTRA to stop access from this server.

## Example requests

- Which drivers are linked to dealer 3, and which vehicles do they drive?
- Show the order status changes since my last check.
- List the vehicle rates, then show the rate of vehicle 31.
- Show the return reasons, then the return with id 92.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Elite EXTRA server only.

## Tools (21)

### Read only (17)

- `eliteextra_list_store_endpoints`: List store endpoints. Map each store id of a multi-instance client to the EXTRA instance URL that holds it. Read-only.
- `eliteextra_list_customers`: List customers. List customer records of this site. Read-only.
- `eliteextra_get_customer`: Get customer. Get one customer record by id. Read-only.
- `eliteextra_list_dealers`: List dealers. List dealers (the branches or rental locations of the site). Read-only.
- `eliteextra_get_dealer`: Get dealer. Get one dealer by id. Read-only.
- `eliteextra_list_drivers`: List drivers. List drivers of the site (the vendor returns 100 by default). Read-only.
- `eliteextra_get_driver`: Get driver. Get one driver by id, optionally with related records (for example dealers). Read-only.
- `eliteextra_list_vehicles`: List vehicles. List vehicles (the fleet) of the site. Read-only.
- `eliteextra_get_vehicle`: Get vehicle. Get one vehicle by id, optionally with related records (for example dealer, rate). Read-only.
- `eliteextra_list_vehicle_rates`: List vehicle rates. List the vehicle rates (price groups) of the site. Read-only.
- `eliteextra_get_vehicle_rate`: Get vehicle rate. Get one vehicle rate by id. Read-only.
- `eliteextra_list_fuels`: List fuels. List fuel records of the site. Read-only.
- `eliteextra_get_fuel`: Get fuel. Get one fuel record by id. Read-only.
- `eliteextra_list_orders`: List orders. List orders of the site, optionally filtered by invoice code. Read-only.
- `eliteextra_list_order_status`: List order status. List order status records. With recents=true the vendor returns only changes since the last request, so a call can change what the next call returns. Read-only otherwise.
- `eliteextra_get_return`: Get return. Get one return order by id. Read-only.
- `eliteextra_list_return_reasons`: List return reasons. List the reasons a return can carry. Read-only.

### Your UsefulAPI plan (4)

- `eliteextra_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `eliteextra_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Elite EXTRA tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `eliteextra_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Elite EXTRA (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `eliteextra_cancel_subscription`: Cancel the paid plan. Cancel every paid Elite EXTRA subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run eliteextra\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Elite EXTRA in Claude or ChatGPT?

Look up dealers and drivers. Review the fleet and vehicle rates. Track order status changes. Check returns and return reasons. Find a customer record. See [what you can do](https://usefulapi.io/elite-extra/#uses) for the details.

### Is this an official Elite EXTRA product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Elite EXTRA. The server calls the Elite EXTRA API with your own Elite EXTRA access, so it sees only the data that your account can see.

### How do I connect Elite EXTRA to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Elite EXTRA by UsefulAPI** and the URL `https://elite-extra.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Elite EXTRA site**, **API user name** and **API user password**. Then turn on **Elite EXTRA by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http elite-extra https://elite-extra.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/elite-extra/#connect).

### How do I connect Elite EXTRA to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Elite EXTRA by UsefulAPI** and the URL `https://elite-extra.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Elite EXTRA site**, **API user name** and **API user password**. Then install **Elite EXTRA by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Elite EXTRA MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Elite EXTRA site**, **API user name** and **API user password**. See [Before you connect](https://usefulapi.io/elite-extra/#setup) for where to find them.

### Do I put my Elite EXTRA key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elite EXTRA site**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Elite EXTRA credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Elite EXTRA API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Elite EXTRA.

### Can the AI change my Elite EXTRA data?

All 17 Elite EXTRA tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`eliteextra_usage_status` is free). They do not change the limits of the Elite EXTRA API, which still apply. Each subscription covers this Elite EXTRA server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `eliteextra_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `eliteextra_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `eliteextra_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Elite EXTRA tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `eliteextra_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Elite EXTRA MCP server page](https://usefulapi.io/elite-extra/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
