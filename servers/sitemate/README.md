# Sitemate MCP server

> Read assets, issues, work orders, inspections and schedules in Sitemate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sitemate).

- Server URL: https://sitemate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sitemate/

## Connect Sitemate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sitemate by UsefulAPI, URL https://sitemate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sitemate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsitemate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sitemate https://sitemate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sitemate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sitemate by UsefulAPI' https://sitemate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sitemate --url https://sitemate.usefulapi.io/mcp`, then `codex mcp login sitemate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sitemate by UsefulAPI, URL https://sitemate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sitemate by UsefulAPI, URL https://sitemate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sitemate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Gearbelt workspace id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The client secret is shown only once when Flowsite generates it. It is stored **encrypted** in this connection's authorization grant and used only to request access tokens for the Gearbelt API. It is never shown to anyone; the client ID and workspace id are hashed into a private account id for usage metering.

## Example requests

- List the open work orders for the Forklift 3 asset.
- Which schedule checks are due in the next 14 days?
- Show the issues raised this month with high severity.
- Find the inspection forms for the warehouse location.
- List the assets that were archived last quarter.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sitemate server only.

## Tools (34)

### Read only (30)

- `sitemate_list_assets`: List Gearbelt assets. List assets in the Gearbelt workspace. Paginated: pass page\_cursor from the previous next link.
- `sitemate_list_issues`: List Gearbelt issues. List issues in the Gearbelt workspace. Paginated.
- `sitemate_list_work_orders`: List Gearbelt work orders. List work orders in the Gearbelt workspace. Paginated.
- `sitemate_list_inspections`: List Gearbelt inspections. List inspections in the Gearbelt workspace. Paginated.
- `sitemate_list_repairs`: List Gearbelt repairs. List repairs in the Gearbelt workspace. Paginated.
- `sitemate_list_documents`: List Gearbelt documents. List documents in the Gearbelt workspace. Paginated.
- `sitemate_list_schedules`: List Gearbelt schedules. List maintenance schedules in the Gearbelt workspace. Paginated.
- `sitemate_list_schedule_checks`: List Gearbelt schedule checks. List schedule checks (due and completed maintenance checks). Paginated.
- `sitemate_list_schedule_records`: List Gearbelt schedule records. List completed schedule records (service history). Paginated.
- `sitemate_list_locations`: List Gearbelt locations. List locations in the Gearbelt workspace. Paginated.
- `sitemate_list_forms`: List Gearbelt forms. List forms in the Gearbelt workspace. Paginated.
- `sitemate_list_users`: List Gearbelt users. List users in the Gearbelt workspace. Paginated.
- `sitemate_list_categories`: List Gearbelt categories. List categories of one kind.
- `sitemate_list_tags`: List Gearbelt tags. List tags, optionally for one entity kind.
- `sitemate_list_manufacturers`: List Gearbelt manufacturers. List manufacturers.
- `sitemate_list_units`: List Gearbelt units. List measurement units used by unit readings.
- `sitemate_list_unit_readings`: List Gearbelt unit readings. List unit readings (meter values) per asset or unit. Paginated.
- `sitemate_list_location_logs`: List Gearbelt location logs. List location logs (asset moves). Paginated.
- `sitemate_list_lists`: List Gearbelt lists. List Gearbelt lists (reusable value lists). Paginated.
- `sitemate_get_asset`: Get a Gearbelt asset. Get one asset by id.
- `sitemate_get_issue`: Get a Gearbelt issue. Get one issue by id.
- `sitemate_get_work_order`: Get a Gearbelt work order. Get one work order by id.
- `sitemate_get_inspection`: Get a Gearbelt inspection. Get one inspection by id.
- `sitemate_get_repair`: Get a Gearbelt repair. Get one repair by id.
- `sitemate_get_document`: Get a Gearbelt document. Get one document by id.
- `sitemate_get_schedule`: Get a Gearbelt schedule. Get one schedule by id.
- `sitemate_get_schedule_check`: Get a Gearbelt schedule check. Get one schedule check by id.
- `sitemate_get_location`: Get a Gearbelt location. Get one location by id.
- `sitemate_get_form`: Get a Gearbelt form. Get one form by id.
- `sitemate_resolve_qr_code`: Resolve a Gearbelt QR code. Resolve a QR-code value to the record it marks.

### Your UsefulAPI plan (4)

- `sitemate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sitemate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sitemate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sitemate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sitemate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sitemate_cancel_subscription`: Cancel the paid plan. Cancel every paid Sitemate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sitemate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sitemate in Claude or ChatGPT?

Review the work orders of a workspace. Check which schedule checks are due. Review issues and repairs. Find the record behind a QR code. Review the service history of an asset. See [what you can do](https://usefulapi.io/sitemate/#uses) for the details.

### Is this an official Sitemate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sitemate. The server calls the Sitemate API with your own Sitemate access, so it sees only the data that your account can see.

### How do I connect Sitemate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sitemate by UsefulAPI** and the URL `https://sitemate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID**, **Client secret** and **Gearbelt workspace id**. Then turn on **Sitemate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sitemate https://sitemate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sitemate/#connect).

### How do I connect Sitemate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sitemate by UsefulAPI** and the URL `https://sitemate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID**, **Client secret** and **Gearbelt workspace id**. Then install **Sitemate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sitemate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID**, **Client secret** and **Gearbelt workspace id**. See [Before you connect](https://usefulapi.io/sitemate/#setup) for where to find them.

### Do I put my Sitemate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID**, **Client secret** and **Gearbelt workspace id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sitemate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sitemate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sitemate.

### Can the AI change my Sitemate data?

All 30 Sitemate tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sitemate_usage_status` is free). They do not change the limits of the Sitemate API, which still apply. Each subscription covers this Sitemate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sitemate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sitemate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sitemate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sitemate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sitemate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sitemate MCP server page](https://usefulapi.io/sitemate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
