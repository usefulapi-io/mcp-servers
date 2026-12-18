# People Data Labs MCP server

> Enrich and search people and companies, resolve identities, and enrich IP addresses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by People Data Labs).

- Server URL: https://peopledatalabs.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/peopledatalabs/

## Connect People Data Labs to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name People Data Labs by UsefulAPI, URL https://peopledatalabs.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=People%20Data%20Labs%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpeopledatalabs.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http peopledatalabs https://peopledatalabs.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install peopledatalabs@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'People Data Labs by UsefulAPI' https://peopledatalabs.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add peopledatalabs --url https://peopledatalabs.usefulapi.io/mcp`, then `codex mcp login peopledatalabs`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name People Data Labs by UsefulAPI, URL https://peopledatalabs.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name People Data Labs by UsefulAPI, URL https://peopledatalabs.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://peopledatalabs.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **People Data Labs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it at **dashboard.peopledatalabs.com → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the job title and company for the person with the email jane.smith@example.com.
- Give me an overview of Acme Ltd: size, industry and location.
- Find marketing managers at software companies in Austin, Texas.
- Which company is behind this IP address, 203.0.113.42?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this People Data Labs server only.

## Tools (13)

### Read only (9)

- `pdl_person_enrich`: Enrich a person. Find the single best-matching person profile for a set of identifying attributes (name, email, phone, profile URL, company, etc.). Returns one record plus a likelihood score (1-10), or a 404 'no match' body. Use uniquely-identifying inputs for best results.
- `pdl_person_identify`: Identify a person. Given broad, possibly-ambiguous attributes about a person, return up to 20 strongly-related profiles ranked by match score. Sits between enrich (1:1) and search (open-ended) — ideal when you can't uniquely resolve someone.
- `pdl_person_bulk_enrich`: Enrich many people. Enrich up to 100 known people in one call. Each item in `requests` takes the same identifiers as pdl\_person\_enrich (e.g. email, or name + company), plus optional `metadata` echoed back. Returns one result per item, in input order, each with its own status (200 = match, 404 = no match). Each 200 costs 1 credit.
- `pdl_person_search`: Search people. Search the full PDL Person Dataset with an Elasticsearch query object OR a SQL string over the Person Schema (e.g. everyone with job\_title\_role='engineering' at a company). Returns matching profiles sorted by completeness; paginate with scroll\_token. Each returned record costs 1 credit.
- `pdl_company_enrich`: Enrich a company. Find the single best-matching company record. Requires a non-ambiguous input — name OR website OR ticker OR profile (website/ticker/profile resolve more reliably than name). Returns firmographics (industry, size, location, etc.) or a 404 'no match' body.
- `pdl_company_search`: Search companies. Search the full PDL Company Dataset with an Elasticsearch query object OR a SQL string over the Company Schema (e.g. all SaaS companies with 50-200 employees in the US). Paginate with scroll\_token. Each returned record costs 1 credit.
- `pdl_ip_enrich`: Enrich an IP address. Enrich an IP address with its location, company, and (optionally) associated person data via a 1:1 match against PDL's IP dataset.
- `pdl_autocomplete`: Autocomplete search values. Get suggested values for a search field along with the number of available records for each — useful for building valid Person/Company Search queries. Free on all plans.
- `pdl_job_posting_search`: Search job postings. Search PDL's Job Posting Dataset (millions of active & historical postings sourced from company career pages) with an Elasticsearch query object OR a SQL string. Beta — may require plan access (HTTP 403 if not enabled). Each returned posting costs 1 credit.

### Your UsefulAPI plan (4)

- `peopledatalabs_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `peopledatalabs_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the People Data Labs tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `peopledatalabs_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for People Data Labs (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `peopledatalabs_cancel_subscription`: Cancel the paid plan. Cancel every paid People Data Labs subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run peopledatalabs\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with People Data Labs in Claude or ChatGPT?

Enrich a person from an email or name. Find possible matches from unclear person details. Search people by job role, company or place. Look up a company's size, industry and location. Find companies by size, industry and country. Find which company is behind an IP address. See [what you can do](https://usefulapi.io/peopledatalabs/#uses) for the details.

### Is this an official People Data Labs product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by People Data Labs. The server calls the People Data Labs API with your own People Data Labs access, so it sees only the data that your account can see.

### How do I connect People Data Labs to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **People Data Labs by UsefulAPI** and the URL `https://peopledatalabs.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **People Data Labs API key**. Then turn on **People Data Labs by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http peopledatalabs https://peopledatalabs.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/peopledatalabs/#connect).

### How do I connect People Data Labs to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **People Data Labs by UsefulAPI** and the URL `https://peopledatalabs.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **People Data Labs API key**. Then install **People Data Labs by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted People Data Labs MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **People Data Labs API key**. See [Before you connect](https://usefulapi.io/peopledatalabs/#setup) for where to find it.

### Do I put my People Data Labs key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **People Data Labs API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my People Data Labs credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the People Data Labs API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in People Data Labs.

### Can the AI change my People Data Labs data?

All 9 People Data Labs tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`peopledatalabs_usage_status` is free). They do not change the limits of the People Data Labs API, which still apply. Each subscription covers this People Data Labs server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `peopledatalabs_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `peopledatalabs_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `peopledatalabs_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a People Data Labs tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `peopledatalabs_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [People Data Labs MCP server page](https://usefulapi.io/peopledatalabs/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
