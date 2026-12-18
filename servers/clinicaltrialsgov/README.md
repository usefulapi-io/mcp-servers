# ClinicalTrials.gov MCP server

> Search and read ClinicalTrials.gov studies, sites and outcomes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ClinicalTrials.gov).

- Server URL: https://clinicaltrialsgov.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clinicaltrialsgov/

## Connect ClinicalTrials.gov to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ClinicalTrials.gov by UsefulAPI, URL https://clinicaltrialsgov.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ClinicalTrials.gov%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclinicaltrialsgov.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clinicaltrialsgov https://clinicaltrialsgov.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clinicaltrialsgov@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ClinicalTrials.gov by UsefulAPI' https://clinicaltrialsgov.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clinicaltrialsgov --url https://clinicaltrialsgov.usefulapi.io/mcp`, then `codex mcp login clinicaltrialsgov`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ClinicalTrials.gov by UsefulAPI, URL https://clinicaltrialsgov.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ClinicalTrials.gov by UsefulAPI, URL https://clinicaltrialsgov.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clinicaltrialsgov.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

ClinicalTrials.gov needs no credential.

## Example requests

- Find recruiting trials for type 2 diabetes in Ohio.
- How many trials are registered for migraine treatment?
- Show me the full details and eligibility rules for trial NCT04280705.
- What phase 3 trials for asthma are currently recruiting?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this ClinicalTrials.gov server only.

## Tools (11)

### Read only (7)

- `clinicaltrialsgov_search_studies`: Search clinical trials (ClinicalTrials.gov). Search the ClinicalTrials.gov v2 study registry. Provide any combination of query terms (condition, intervention, title, location, sponsor, general term) — multiple query.\* terms are ANDed together — plus optional filters (status, geo, advanced Essie expression, explicit NCT ids). Returns { totalCount?, studies: \[...\], nextPageToken? }. Use `fields` to trim the response to specific fields/modules, `sort` to order (e.g. '@relevance', 'LastUpdatePostDate:desc', 'EnrollmentCount:desc'), and pageSize/pageToken to page.
- `clinicaltrialsgov_get_study`: Get a clinical trial by NCT ID. Fetch a single ClinicalTrials.gov study by its NCT id (format NCT######## — the letters 'NCT' followed by digits, e.g. NCT00841061). Returns the full study object { protocolSection, derivedSection?, hasResults? }. Use `fields` to return only specific fields/modules.
- `clinicaltrialsgov_count_studies`: Count matching clinical trials. Return only the total NUMBER of studies matching a query, without fetching any records. Accepts the same query terms and filters as clinicaltrialsgov\_search\_studies (term, condition, intervention, title, location, sponsor, status, geoFilter, advanced). Returns { totalCount }. GET /studies with countTotal=true and pageSize=1.
- `clinicaltrialsgov_list_field_values`: List value statistics for study fields. Discover valid values / enums for one or more study fields. Returns per-field value statistics — for each field: its type, unique-value count and topValues \[{value, studiesCount}\]. Great for finding valid enum values (e.g. OverallStatus, Phase) before building a filter.
- `clinicaltrialsgov_get_study_metadata`: Get the study data-model (field tree). Return the ClinicalTrials.gov study data model as a tree of module nodes (each with name/title/type/children). Use this to explore what fields/modules exist and their nesting, to build `fields` selections or `sort`/filter expressions.
- `clinicaltrialsgov_get_studies_stats`: Get study size statistics. Return overall study-size statistics across the registry: { totalStudies, averageSizeBytes, percentiles, ranges, largestStudies }. Useful for understanding data volume.
- `clinicaltrialsgov_get_api_version`: Get the ClinicalTrials.gov API version. Return the ClinicalTrials.gov API version and the timestamp of the underlying data snapshot: { apiVersion, dataTimestamp }.

### Your UsefulAPI plan (4)

- `clinicaltrialsgov_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clinicaltrialsgov_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ClinicalTrials.gov tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clinicaltrialsgov_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ClinicalTrials.gov (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clinicaltrialsgov_cancel_subscription`: Cancel the paid plan. Cancel every paid ClinicalTrials.gov subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clinicaltrialsgov\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ClinicalTrials.gov in Claude or ChatGPT?

Find trials for a condition, place and status. Read the full record of one trial by NCT ID. Count the trials that match a topic. Sort trials by enrollment or latest update. Look up valid status and phase values for a search. See [what you can do](https://usefulapi.io/clinicaltrialsgov/#uses) for the details.

### Is this an official ClinicalTrials.gov product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ClinicalTrials.gov. The server calls the public ClinicalTrials.gov API for you.

### How do I connect ClinicalTrials.gov to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ClinicalTrials.gov by UsefulAPI** and the URL `https://clinicaltrialsgov.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no ClinicalTrials.gov key needed). Then turn on **ClinicalTrials.gov by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clinicaltrialsgov https://clinicaltrialsgov.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clinicaltrialsgov/#connect).

### How do I connect ClinicalTrials.gov to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ClinicalTrials.gov by UsefulAPI** and the URL `https://clinicaltrialsgov.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your email and the 6-digit code from **login@usefulapi.io** (no ClinicalTrials.gov key needed). Then install **ClinicalTrials.gov by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ClinicalTrials.gov MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where it runs. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

Only an email address. You do not need a key for ClinicalTrials.gov.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your email address and a 6-digit code. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### Can the AI change my ClinicalTrials.gov data?

All 7 ClinicalTrials.gov tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clinicaltrialsgov_usage_status` is free). They do not change the limits of the ClinicalTrials.gov API, which still apply. Each subscription covers this ClinicalTrials.gov server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clinicaltrialsgov_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clinicaltrialsgov_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clinicaltrialsgov_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ClinicalTrials.gov tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clinicaltrialsgov_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ClinicalTrials.gov MCP server page](https://usefulapi.io/clinicaltrialsgov/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
