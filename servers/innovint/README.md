# InnoVint MCP server

> Review winery lots, vessels, analyses and work history; record analyses and add vendors. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by InnoVint).

- Server URL: https://innovint.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/innovint/

## Connect InnoVint to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name InnoVint by UsefulAPI, URL https://innovint.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=InnoVint%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finnovint.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http innovint https://innovint.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install innovint@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'InnoVint by UsefulAPI' https://innovint.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add innovint --url https://innovint.usefulapi.io/mcp`, then `codex mcp login innovint`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name InnoVint by UsefulAPI, URL https://innovint.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name InnoVint by UsefulAPI, URL https://innovint.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://innovint.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **InnoVint personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Each connection is limited to one verified winery, with billing and usage per winery. Enter its Winery ID, or leave it blank only if the token accesses exactly one winery. In InnoVint open **Developer → Personal Access Tokens** and create a token. It acts as your InnoVint user, so it sees the wineries that user has access to, and can record analyses and add vendors as that user. Your token is used only to call the InnoVint API on your behalf; it is never shown to anyone.

## Example requests

- Which of my lots are currently in the aging stage?
- Show the last five pH and free SO2 results for lot 24CAB01.
- What additions and racking did we do on the 2026 Pinot lots this week?
- Record free SO2 of 28 mg/L on lot 24CAB01 as of this morning.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected winery, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected winery, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected winery, 1,000,000 tool calls / month

Each paid plan covers this InnoVint server only.

## Tools (31)

### Read only (25)

- `innovint_list_wineries`: List wineries. List the connected winery with id, name and the user's permissions. Hosted connections and scoped stdio return only the selected winery; unscoped stdio lists all accessible wineries.
- `innovint_get_winery`: Get winery. One winery by id: name, internal id and the token user's permissions there.
- `innovint_list_lots`: List lots. List the winery's lots (wine, juice, fruit or case-goods batches) with code, name, stage, color, type, tax class, volume, weight, bottles on hand and tags. Filter by search term, code, id, bond, archived state or last update.
- `innovint_get_lot`: Get lot. One lot by id with its stage, volume, weight, bottles on hand, tags and links to related data.
- `innovint_get_lot_composition`: Get lot composition. The lot's makeup composition (what it is made of), now or right after a given action.
- `innovint_get_lot_components_summary`: Get lot components summary. A summary of the lot's components.
- `innovint_list_lot_analyses`: List lot analyses. Lab and in-house analysis results recorded on a lot (pH, TA, free SO2, Brix, VA, ...). Filter by analysis type slug, vessel or date range.
- `innovint_list_lot_additives`: List lot additives. Additives that have been added to a lot.
- `innovint_list_lot_costs`: List lot costs. Cost data per lot as of a date. Filter by lot code or id.
- `innovint_list_vessels`: List vessels. List tanks, barrels and other vessels with their codes and current contents. Filter by search term, code, id, lot or archived state.
- `innovint_list_vessels_at_point_in_time`: List vessels at a point in time. Preview (vendor contract may change): What every vessel held at a past date-time (history of cellar contents).
- `innovint_list_actions`: List actions (work history). The winery's work history across all action types (additions, analyses, transfers, racking, blending, bottling, fruit receiving, ...), filterable by type, state, reference number and dates. Each record has the action type, effective date and the lots and vessels involved; use the typed list tools for full detail of one kind.
- `innovint_list_analysis_actions`: List analysis actions. Analysis actions: the lab and in-house results entered in the winery, with the analyses (type, value, unit) and the lots and vessels they were taken on.
- `innovint_list_addition_actions`: List addition actions. Addition actions: what additives were added to which lots and vessels, and when.
- `innovint_list_transfer_actions`: List transfer actions. Transfer actions: racking, filtering, topping off, barrel-down and other transfers between vessels.
- `innovint_list_adjustment_actions`: List adjustment actions. Adjustment actions: volume or weight changes, water adds and makeup changes.
- `innovint_list_receive_fruit_actions`: List fruit receiving actions. Fruit receiving actions (harvest intake) with the fruit received and the lots created.
- `innovint_list_analysis_types`: List analysis types. The analysis types InnoVint knows (pH, TA, free SO2, Brix, ...), with the slug that innovint\_create\_analysis\_action and the analysis filters need.
- `innovint_list_additives`: List additives. The winery's additive products and their batches.
- `innovint_list_vineyards`: List vineyards. The winery's vineyards (grower sources).
- `innovint_list_blocks`: List vineyard blocks. Vineyard blocks of the winery's vineyards. Filter by vineyard.
- `innovint_list_growers`: List growers. The growers the winery buys fruit from.
- `innovint_list_grower_receipts`: List grower receipts for a vintage. Fruit receipts from growers for one vintage (year).
- `innovint_list_vendors`: List vendors. The winery's vendors (suppliers of additives, dry goods, services).
- `innovint_list_bonds`: List bonds. The winery's bonded premises (TTB bonds), whose ids lots belong to.

### Changes data (2)

- `innovint_create_analysis_action`: Record analysis results. WRITE: records analysis results (e.g. pH 3.45, free SO2 28 mg/L) as a new analysis action in the winery's InnoVint records, effective at the given time. Each result needs an analysis type slug (innovint\_list\_analysis\_types), a value and a unit, and a lot (add a vessel for a vessel-level result; without a vessel it is a lot composite result). The new action shows up in the cellar history and feeds lot data and reports; InnoVint's API has no delete here, so only call this when the numbers are confirmed.
- `innovint_create_vendor`: Create vendor. WRITE: adds a new vendor (supplier) by name to the winery's InnoVint records. Check innovint\_list\_vendors first to avoid a duplicate.

### Your UsefulAPI plan (4)

- `innovint_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `innovint_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the InnoVint tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `innovint_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for InnoVint (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `innovint_cancel_subscription`: Cancel the paid plan. Cancel every paid InnoVint subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run innovint\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with InnoVint in Claude or ChatGPT?

Review a lot’s cellar history. Compare recent lab results. Review fruit intake for a vintage. Record confirmed analysis results. Add a winery supplier. See [what you can do](https://usefulapi.io/innovint/#uses) for the details.

### Is this an official InnoVint product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by InnoVint. The server calls the InnoVint API with your own InnoVint access, so it sees only the data that your account can see.

### How do I connect InnoVint to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **InnoVint by UsefulAPI** and the URL `https://innovint.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **InnoVint personal access token**. Then turn on **InnoVint by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http innovint https://innovint.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/innovint/#connect).

### How do I connect InnoVint to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **InnoVint by UsefulAPI** and the URL `https://innovint.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **InnoVint personal access token**. Then install **InnoVint by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted InnoVint MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **InnoVint personal access token**. See [Before you connect](https://usefulapi.io/innovint/#setup) for where to find it.

### Do I put my InnoVint key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **InnoVint personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my InnoVint credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the InnoVint API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in InnoVint.

### Can the AI change my InnoVint data?

Yes, if you approve it. 2 of the 27 InnoVint tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`innovint_usage_status` is free). They do not change the limits of the InnoVint API, which still apply. Each subscription covers this InnoVint server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `innovint_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `innovint_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `innovint_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a InnoVint tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `innovint_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [InnoVint MCP server page](https://usefulapi.io/innovint/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
