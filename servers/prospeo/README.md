# Prospeo MCP server

> Search people and companies, enrich contacts and check credits in Prospeo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Prospeo).

- Server URL: https://prospeo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/prospeo/

## Connect Prospeo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Prospeo by UsefulAPI, URL https://prospeo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Prospeo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fprospeo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http prospeo https://prospeo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install prospeo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Prospeo by UsefulAPI' https://prospeo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add prospeo --url https://prospeo.usefulapi.io/mcp`, then `codex mcp login prospeo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Prospeo by UsefulAPI, URL https://prospeo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Prospeo by UsefulAPI, URL https://prospeo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://prospeo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Prospeo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Prospeo dashboard under **API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many Prospeo credits do we have left this month?
- Find founders of software companies in Germany and list their titles.
- Find the verified work email of Jane Doe at acme.com.
- Enrich these 20 companies in one bulk call and show which ones matched.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Prospeo server only.

## Tools (12)

### Read only (2)

- `prospeo_account_information`: Show account and credits. Show the Prospeo plan, remaining and used credits, team size and the next quota renewal date. Free: spends no credits. Use it first to check the credit balance.
- `prospeo_search_suggestions`: Look up valid search values. Return the canonical values for one search filter, such as a location, job title, technology, industry, NAICS or SIC code, or a company filter field (for example company\_integrations\_search). Use the results as exact filter values for the search tools. Free: spends no credits.

### Changes data (6)

- `prospeo_search_person`: Search people. Find people who match a filter set (job title, seniority, company, location and more). Returns up to 25 people per page with their current job, and person\_id values to pass to prospeo\_enrich\_person. Contact fields in the results are masked: reveal them with the enrich tools. The plan limits which filters you can use (PLAN\_REQUIRED). Spends 1 credit per page that returns at least one result. A page your team already paid for within 30 days is free.
- `prospeo_search_company`: Search companies. Find companies that match a filter set (industry, headcount, funding, technology, location and more). Returns up to 25 companies per page, with company\_id values for the company enrich tools. The plan limits which filters you can use (PLAN\_REQUIRED). Spends 1 credit per page that returns at least one result. A page your team already paid for within 30 days is free.
- `prospeo_enrich_person`: Enrich one person. Find one person's work email (verified only when only\_verified\_email is true) and full B2B profile, and the mobile when enrich\_mobile is true. Spends credits: 1 per email found, 10 per mobile found (the mobile charge includes the email). Nothing is charged when no match is found, and a record enriched again within 90 days is not charged again.
- `prospeo_bulk_enrich_person`: Enrich up to 50 people. Enrich up to 50 people in one call. Each record needs a unique identifier you choose; the response uses it to match results to input. Spends credits: 1 per email found, 10 per mobile found (the mobile charge includes the email). Nothing is charged when no match is found, and a record enriched again within 90 days is not charged again.
- `prospeo_enrich_company`: Enrich one company. Return one company's full B2B profile (industry, headcount, funding, technology and more). Give a website or LinkedIn URL where you can. Spends 1 credit per matched company. Nothing is charged when no match is found, and a company enriched again within 90 days is not charged again.
- `prospeo_bulk_enrich_company`: Enrich up to 50 companies. Enrich up to 50 companies in one call. Each record needs a unique identifier you choose. Spends 1 credit per matched company. Nothing is charged when no match is found, and a company enriched again within 90 days is not charged again.

### Your UsefulAPI plan (4)

- `prospeo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `prospeo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Prospeo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `prospeo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Prospeo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `prospeo_cancel_subscription`: Cancel the paid plan. Cancel every paid Prospeo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run prospeo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Prospeo in Claude or ChatGPT?

Check the credit balance before a lead run. Look up exact values for a search. Find people or companies that match a filter set. Enrich one person's work email and profile. Enrich a list of companies in one call. See [what you can do](https://usefulapi.io/prospeo/#uses) for the details.

### Is this an official Prospeo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Prospeo. The server calls the Prospeo API with your own Prospeo access, so it sees only the data that your account can see.

### How do I connect Prospeo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Prospeo by UsefulAPI** and the URL `https://prospeo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Prospeo API key**. Then turn on **Prospeo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http prospeo https://prospeo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/prospeo/#connect).

### How do I connect Prospeo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Prospeo by UsefulAPI** and the URL `https://prospeo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Prospeo API key**. Then install **Prospeo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Prospeo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Prospeo API key**. See [Before you connect](https://usefulapi.io/prospeo/#setup) for where to find it.

### Do I put my Prospeo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Prospeo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Prospeo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Prospeo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Prospeo.

### Can the AI change my Prospeo data?

Yes, if you approve it. 6 of the 8 Prospeo tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`prospeo_usage_status` is free). They do not change the limits of the Prospeo API, which still apply. Each subscription covers this Prospeo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `prospeo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `prospeo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `prospeo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Prospeo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `prospeo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Prospeo MCP server page](https://usefulapi.io/prospeo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
