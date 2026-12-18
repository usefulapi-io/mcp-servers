# Fathom Analytics MCP server

> Query Fathom Analytics sites, stats, current visitors and events, and manage sites and events. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fathom Analytics).

- Server URL: https://fathom-analytics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fathom-analytics/

## Connect Fathom Analytics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fathom Analytics by UsefulAPI, URL https://fathom-analytics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fathom%20Analytics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffathom-analytics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fathom-analytics https://fathom-analytics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fathom-analytics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fathom Analytics by UsefulAPI' https://fathom-analytics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fathom-analytics --url https://fathom-analytics.usefulapi.io/mcp`, then `codex mcp login fathom-analytics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fathom Analytics by UsefulAPI, URL https://fathom-analytics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fathom Analytics by UsefulAPI, URL https://fathom-analytics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fathom-analytics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fathom Analytics API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token at [app.usefathom.com/api](https://app.usefathom.com/api) → **Create new**. A **read only (all sites)** token is enough for reports; writes need Admin or site-manage access. Every API request counts towards your monthly pageviews. Your token is used only to call the Fathom API on your behalf; it is never shown to anyone.

## Example requests

- How many pageviews did my site get last week?
- How many people are on my website right now?
- How many times was the signup event triggered this month?
- Add a milestone to my site for today: launched the new pricing page.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fathom Analytics server only.

## Tools (20)

### Read only (9)

- `fathom_get_token`: Get the API token's permissions. The connected API token's name, permissions (abilities: "\*" = Admin, "all-sites-readonly", or per-site read:\<id\> / manage:\<id\>) and timestamps. The secret value is never returned. Good first call to know which tools will work.
- `fathom_get_account`: Get the account. The Fathom account that owns the API token: id, name and email. Needs an Admin token (the \* scope).
- `fathom_list_sites`: List sites. List the sites the token can read (id, name, sharing, timezone, created\_at), oldest first. The site id is what every report tool takes. Needs an Admin or all-sites read-only token; a token scoped to a single site cannot list sites, so use fathom\_get\_site with that site id instead. Paged: pass next.starting\_after.
- `fathom_get_site`: Get a site. One site: id, name, sharing (none/private/public), timezone and created\_at.
- `fathom_list_events`: List a site's events. List a site's events (conversions/goals): every event name the site has tracked plus events with a currency set, sorted by name. Identify events by name (use it as event\_name in fathom\_get\_aggregation); the id is only a paging cursor. Paged: pass next.starting\_after.
- `fathom_list_milestones`: List a site's milestones. List a site's milestones (dated annotations on reports, such as a redesign launch or a campaign start), oldest first. Paged: pass next.starting\_after.
- `fathom_get_milestone`: Get a milestone. One milestone: id, name, milestone\_date, created\_at, updated\_at.
- `fathom_get_aggregation`: Run a traffic or event report. Fathom's custom report (the dashboard's numbers): aggregate pageviews or one event over a date range, optionally grouped by date and/or fields and filtered. Pageviews: aggregates visits (unique site visits), uniques (unique page visits), pageviews, avg\_duration (seconds), bounce\_rate. Events (entity event + event\_name): conversions, unique\_conversions, value (in cents). Examples: top pages = field\_grouping \[pathname\], sort\_by pageviews:desc; traffic sources = \[referrer\_source\] or \[referrer\_hostname\]; AI referrals = \[ai\_source\]; daily trend = date\_grouping day. All numbers come back as strings. Dates are in the site's timezone; hour grouping only for ranges up to 7 days. Grouped reports return at most 500 rows unless limit is set (max 1000, no paging), so narrow with filters or dates. Data before March 2021 cannot be grouped/filtered.
- `fathom_get_current_visitors`: Get current visitors. Live visitors on a site right now: the total, and with detailed true the top 150 pages (hostname, pathname, total) and top 150 referrers.

### Changes data (7)

- `fathom_create_site`: Create a site. Create a new site in the Fathom account (returns its id, used in the tracking code). Needs an Admin token. Sharing private needs share\_password; multi\_domain true needs multi\_domain\_option.
- `fathom_update_site`: Update a site. Change a site's name, sharing, timezone or multi-domain setting (send only what changes). Changing the timezone changes how reports are bucketed. Needs a manage token for the site.
- `fathom_set_event_currency`: Set an event's currency. Set the currency of an event's value by event name (works before the event is first tracked). Needs a manage token for the site.
- `fathom_clear_event_currency`: Clear an event's currency. Remove the currency set for an event, so it uses the site's default again. The event and its completion data stay. Needs a manage token for the site.
- `fathom_create_milestone`: Create a milestone. Add a milestone (a dated annotation shown on the site's reports, e.g. a launch or campaign start). Needs a manage token for the site.
- `fathom_update_milestone`: Update a milestone. Rename or re-date a milestone (both name and milestone\_date are required). Needs a manage token for the site.
- `fathom_delete_milestone`: Delete a milestone. Permanently delete a milestone (only the annotation; traffic data is not touched). Cannot be undone. Needs a manage token for the site.

### Your UsefulAPI plan (4)

- `fathom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fathom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fathom Analytics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fathom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fathom Analytics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fathom_cancel_subscription`: Cancel the paid plan. Cancel every paid Fathom Analytics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fathom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fathom Analytics in Claude or ChatGPT?

Report pageviews for a date range. Count how often an event happened. Check live visitor counts, pages and referrers. Add, change or delete a milestone. Add a site or change its settings. Set or clear the currency of an event. See [what you can do](https://usefulapi.io/fathom-analytics/#uses) for the details.

### Is this an official Fathom Analytics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fathom Analytics. The server calls the Fathom Analytics API with your own Fathom Analytics access, so it sees only the data that your account can see.

### How do I connect Fathom Analytics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fathom Analytics by UsefulAPI** and the URL `https://fathom-analytics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Fathom Analytics API token**. Then turn on **Fathom Analytics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fathom-analytics https://fathom-analytics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fathom-analytics/#connect).

### How do I connect Fathom Analytics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fathom Analytics by UsefulAPI** and the URL `https://fathom-analytics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Fathom Analytics API token**. Then install **Fathom Analytics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fathom Analytics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Fathom Analytics API token**. See [Before you connect](https://usefulapi.io/fathom-analytics/#setup) for where to find it.

### Do I put my Fathom Analytics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Fathom Analytics API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fathom Analytics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fathom Analytics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Fathom Analytics.

### Can the AI change my Fathom Analytics data?

Yes, if you approve it. 7 of the 16 Fathom Analytics tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fathom_usage_status` is free). They do not change the limits of the Fathom Analytics API, which still apply. Each subscription covers this Fathom Analytics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fathom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fathom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fathom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fathom Analytics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fathom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fathom Analytics MCP server page](https://usefulapi.io/fathom-analytics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
