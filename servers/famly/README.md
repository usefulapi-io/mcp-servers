# Famly MCP server

> Review Famly sites, staff, invoices and payments through its public API. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Famly).

- Server URL: https://famly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/famly/

## Connect Famly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Famly by UsefulAPI, URL https://famly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Famly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffamly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http famly https://famly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install famly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Famly by UsefulAPI' https://famly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add famly --url https://famly.usefulapi.io/mcp`, then `codex mcp login famly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Famly by UsefulAPI, URL https://famly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Famly by UsefulAPI, URL https://famly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://famly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Famly region** and **Famly API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a site or organisation token in Famly **Settings → Manage API tokens** (site tokens are under Integrations). Grant only the read permissions you need, including access to sites. Choose General (CO) or DACH (DE), matching your Famly account. API access depends on your package. Billing and usage are per region and API token; replacing a token creates a separate connection identity.

## Example requests

- List the sites available to my Famly API token.
- Show invoice totals and due dates for this site this month.
- Compare staff contracted, attended and scheduled minutes last week.
- List account codes and work tags for my site.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per region and API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per region and API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per region and API token, 1,000,000 tool calls / month

Each paid plan covers this Famly server only.

## Tools (16)

### Read only (12)

- `famly_list_sites`: List sites. Site IDs and titles accessible to this API token. Sites are currently not paginated by Famly. Uses the Famly Public API; results depend on token permissions.
- `famly_list_groups`: List groups. Room/group IDs, titles, institution IDs and staffing ratios for the requested site sets. Uses the Famly Public API; results depend on token permissions.
- `famly_list_employees`: List employees. Staff directory and employment dates. No home address, birth date, gender, telephone or photographs. Continue using next, including after an empty page. Uses the Famly Public API; results depend on token permissions.
- `famly_list_invoices`: List invoices. Invoice IDs, numbers, totals and dates, excluding line descriptions, child records and PDF links. One page per call. Uses the Famly Public API; results depend on token permissions.
- `famly_get_invoices`: Get invoices by ID. Invoice summaries for known invoice IDs: numbers, totals, dates and bill payer IDs. Uses the Famly Public API; results depend on token permissions.
- `famly_list_payments`: List payments. Payment amounts, dates, method, currency and transaction status. Excludes notes, bank details, child records and payment metadata. One page per call. Uses the Famly Public API; results depend on token permissions.
- `famly_list_purchases`: List purchases. Ad-hoc purchase IDs, status, totals and invoice IDs, excluding child records and booking details. With a date range request one site at a time. One page per call. Uses the Famly Public API; results depend on token permissions.
- `famly_list_account_codes`: List account codes. Accounting code IDs, titles and references for the requested sites. Uses the Famly Public API; results depend on token permissions.
- `famly_list_bill_payers`: List bill payers. Billing identities, names, balances and billing references. Excludes bank accounts, social security numbers, contact details, notes and child records. One page per call. Uses the Famly Public API; results depend on token permissions.
- `famly_list_work_tags`: List work tags. Staff work-tag IDs, names, colour and payroll codes for a site set. Uses the Famly Public API; results depend on token permissions.
- `famly_get_staff_hours_totals`: Get staff hours totals. Staff contracted, attended, scheduled and break minutes plus differences. Excludes leave categories, health information and notes. Date range maximum 365 days; one page per call. Uses the Famly Public API; results depend on token permissions.
- `famly_list_employee_checkins`: List employee check-ins. Staff check-in/out timestamps and work-tag IDs. Excludes manager notes and all child check-ins. Famly may return the full date range when nextToken is omitted: narrow the range. If next is returned, pass it as nextToken. Uses the Famly Public API; results depend on token permissions.

### Your UsefulAPI plan (4)

- `famly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `famly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Famly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `famly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Famly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `famly_cancel_subscription`: Cancel the paid plan. Cancel every paid Famly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run famly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Famly in Claude or ChatGPT?

Review invoice totals and due dates. Compare staff hours. Inspect staff check-in records. Review payment activity. Review room staffing ratios. See [what you can do](https://usefulapi.io/famly/#uses) for the details.

### Is this an official Famly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Famly. The server calls the Famly API with your own Famly access, so it sees only the data that your account can see.

### How do I connect Famly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Famly by UsefulAPI** and the URL `https://famly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Famly region** and **Famly API token**. Then turn on **Famly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http famly https://famly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/famly/#connect).

### How do I connect Famly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Famly by UsefulAPI** and the URL `https://famly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Famly region** and **Famly API token**. Then install **Famly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Famly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Famly region** and **Famly API token**. See [Before you connect](https://usefulapi.io/famly/#setup) for where to find them.

### Do I put my Famly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Famly region** and **Famly API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Famly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Famly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Famly.

### Can the AI change my Famly data?

All 12 Famly tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`famly_usage_status` is free). They do not change the limits of the Famly API, which still apply. Each subscription covers this Famly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `famly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `famly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `famly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Famly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `famly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Famly MCP server page](https://usefulapi.io/famly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
