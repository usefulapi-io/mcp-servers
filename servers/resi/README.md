# Resi MCP server

> Read properties, units, leads and sync logs; update unit rent and availability in Resi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Resi).

- Server URL: https://resi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/resi/

## Connect Resi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Resi by UsefulAPI, URL https://resi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Resi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fresi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http resi https://resi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install resi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Resi by UsefulAPI' https://resi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add resi --url https://resi.usefulapi.io/mcp`, then `codex mcp login resi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Resi by UsefulAPI, URL https://resi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Resi by UsefulAPI, URL https://resi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://resi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resi API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Resi → **Account Settings → API Tokens**. Choose **Full access** to allow unit updates, or **Read only** for reporting. The token is pinned to one Resi account. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which units at our Riverside property are available under $2,500 from December 1?
- Show me the leads from the website form in the last 7 days and their lead sources.
- Which PMS sync failed for our portfolio this week, and why?
- Raise the minimum rent on unit 149-304 to $1,650 and mark it available from 2026-12-15.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Resi server only.

## Tools (23)

### Read only (18)

- `resi_get_current_user`: Get current user and accounts. Return the Resi user who owns this token and every account that user belongs to. The token itself is pinned to one account: use resi\_get\_token\_account to see which one.
- `resi_get_token_account`: Get the account this token is pinned to. Return the id of the Resi account this token runs against (the X-Resi-Account-Id response header) and the property count there. Use it to confirm which client a token serves.
- `resi_list_properties`: List properties. List the properties (communities) in the token's account, with address, contact details and status. Start here to find a property id. Resi API: GET /api/v2/properties. Properties cannot be sorted.
- `resi_get_property`: Get property. Return one property with its address, settings and contact details.
- `resi_list_buildings`: List buildings. List the buildings of a property (filter by property\_id).
- `resi_list_floor_plans`: List floor plans. List floor plans with bedroom range, size and rent range. Filter by property\_id, name or bedroom count.
- `resi_list_units`: List units. List apartment units with rent, availability and bedrooms. Use is\_available=true and a rent range to answer 'what can I rent'. Filters run on Resi, which saves quota.
- `resi_get_unit`: Get unit. Return one unit with its property, building, floor plan, amenities, fee breakdown and synced\_fields (fields a PMS connection overwrites).
- `resi_list_amenities`: List amenities. List amenities (pool, gym, pet policy items and so on) with their codes and marketing flags.
- `resi_list_fees`: List fees. List fees (application, admin, pet, utility and so on) with their class, currency and status.
- `resi_list_reviews`: List reviews. List resident and public reviews of a property, with rating, source and publish state.
- `resi_list_leads`: List leads. List leads (prospect contact forms and tour bookings), newest first. Poll for new leads with created\_after set to the newest created\_at you hold. Contains personal data: use only for the client's own leasing work.
- `resi_get_lead`: Get lead. Return one lead with its contact fields, tour booking, lead source and full submission.
- `resi_list_lead_sources`: List lead sources. List lead sources (where a lead came from, e.g. Zillow or the website) for attribution.
- `resi_list_media`: List media. List photos, floor plans, PDFs (kind=file) or videos and virtual tours (kind=embed). One kind per call. Filter by the parent record.
- `resi_list_connections`: List connections. List PMS and CRM connections (the syncs that feed inventory and leads), with type, category and enabled state.
- `resi_list_connection_logs`: List connection logs. List the sync and import runs of one connection, newest first, with status and error message. Use it to find why a sync failed. Logs are kept 14 days.
- `resi_list_users`: List users. List the users of the account (staff and service users) with their role.

### Changes data (1)

- `resi_update_unit`: Update unit availability or price. WRITE: change one unit's availability, availability date, rent, deposit, specials or description. Changes go live on the client's Resi sites. A field listed in the unit's synced\_fields is overwritten by the next PMS sync. Pass only the fields to change. min\_rent and max\_rent are total monthly leasing prices (base rent plus mandatory fees). Resi API: PATCH /api/v2/units/{unit}. Needs a full-access token.

### Your UsefulAPI plan (4)

- `resi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `resi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Resi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `resi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Resi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `resi_cancel_subscription`: Cancel the paid plan. Cancel every paid Resi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run resi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Resi in Claude or ChatGPT?

Find units available for rent. Review new leads and their sources. Find out why a PMS sync failed. Read reviews of a property. Update a unit's rent or availability. See [what you can do](https://usefulapi.io/resi/#uses) for the details.

### Is this an official Resi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Resi. The server calls the Resi API with your own Resi access, so it sees only the data that your account can see.

### How do I connect Resi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Resi by UsefulAPI** and the URL `https://resi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Resi API token**. Then turn on **Resi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http resi https://resi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/resi/#connect).

### How do I connect Resi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Resi by UsefulAPI** and the URL `https://resi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Resi API token**. Then install **Resi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Resi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Resi API token**. See [Before you connect](https://usefulapi.io/resi/#setup) for where to find it.

### Do I put my Resi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Resi API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Resi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Resi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Resi.

### Can the AI change my Resi data?

Yes, if you approve it. 1 of the 19 Resi tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`resi_usage_status` is free). They do not change the limits of the Resi API, which still apply. Each subscription covers this Resi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `resi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `resi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `resi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Resi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `resi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Resi MCP server page](https://usefulapi.io/resi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
