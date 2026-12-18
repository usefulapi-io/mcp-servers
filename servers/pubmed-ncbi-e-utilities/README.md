# NCBI PubMed MCP server

> Search PubMed, read abstracts and summaries, and find similar articles in NCBI PubMed. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NCBI PubMed).

- Server URL: https://pubmed-ncbi-e-utilities.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pubmed-ncbi-e-utilities/

## Connect NCBI PubMed to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NCBI PubMed by UsefulAPI, URL https://pubmed-ncbi-e-utilities.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NCBI%20PubMed%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpubmed-ncbi-e-utilities.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pubmed-ncbi-e-utilities https://pubmed-ncbi-e-utilities.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pubmed-ncbi-e-utilities@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NCBI PubMed by UsefulAPI' https://pubmed-ncbi-e-utilities.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pubmed-ncbi-e-utilities --url https://pubmed-ncbi-e-utilities.usefulapi.io/mcp`, then `codex mcp login pubmed-ncbi-e-utilities`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NCBI PubMed by UsefulAPI, URL https://pubmed-ncbi-e-utilities.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NCBI PubMed by UsefulAPI, URL https://pubmed-ncbi-e-utilities.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pubmed-ncbi-e-utilities.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NCBI API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your NCBI account: **Settings → API Key Management**. It is used only to call NCBI on your behalf; it is never shown to anyone, and it sets your own request limit (10 requests per second).

## Example requests

- Find the 10 most recent PubMed articles on GLP-1 agonists and kidney outcomes.
- Give me the abstracts for PMIDs 31978945 and 32015507 with journal and year.
- What articles are similar to PMID 31978945?
- How many PubMed records were published about semaglutide in 2025?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NCBI PubMed server only.

## Tools (10)

### Read only (6)

- `pubmed_search`: Search PubMed. Search PubMed with the same query syntax as the PubMed search box (fields, MeSH terms, boolean operators). Returns the total hit count and a list of PMIDs; use pubmed\_summary or pubmed\_fetch\_abstracts on the PMIDs. E-utilities: esearch.fcgi?db=pubmed.
- `pubmed_summary`: Get article summaries. Get short metadata for PubMed articles by PMID: title, authors, journal, publication date, DOI and PubMed Central ID. Does not return abstracts (use pubmed\_fetch\_abstracts). Up to 100 PMIDs are accepted, but each call summarises one page of limit PMIDs (default 25) starting at offset; when next\_offset is not null, call again with offset set to next\_offset. E-utilities: esummary.fcgi?db=pubmed.
- `pubmed_fetch_abstracts`: Get abstracts. Get the citation and abstract text for up to 20 PubMed articles by PMID, as plain text. Keep the PMID and journal when you cite an article. E-utilities: efetch.fcgi?db=pubmed&rettype=abstract.
- `pubmed_fetch_fulltext`: Get full text. Get the full text of one PubMed Central article as NCBI XML (JATS), by PMC ID with or without the PMC prefix. Only articles that PMC holds in full text return a body (mostly open-access ones); others return an error. Output is cut to 60,000 characters plus a short note when it is cut. E-utilities: efetch.fcgi?db=pmc.
- `pubmed_related`: Find related articles. List PubMed articles that are similar to one article (PubMed's 'similar articles' links), by PMID. Returns the linked PMIDs; use pubmed\_summary for their details. E-utilities: elink.fcgi?dbfrom=pubmed&cmd=neighbor.
- `pubmed_database_info`: PubMed database info. Show PubMed's current record count, last update time and the search field codes (for example TIAB or AU) that pubmed\_search accepts. E-utilities: einfo.fcgi?db=pubmed.

### Your UsefulAPI plan (4)

- `pubmed_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pubmed_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NCBI PubMed tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pubmed_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NCBI PubMed (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pubmed_cancel_subscription`: Cancel the paid plan. Cancel every paid NCBI PubMed subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pubmed\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NCBI PubMed in Claude or ChatGPT?

Search recent articles on a topic. Build a reference list with abstracts. Find articles similar to a paper. Count publications on a topic. Find the right search field codes. See [what you can do](https://usefulapi.io/pubmed-ncbi-e-utilities/#uses) for the details.

### Is this an official NCBI PubMed product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NCBI PubMed. The server calls the NCBI PubMed API with your own NCBI PubMed access, so it sees only the data that your account can see.

### How do I connect NCBI PubMed to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NCBI PubMed by UsefulAPI** and the URL `https://pubmed-ncbi-e-utilities.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NCBI API key**. Then turn on **NCBI PubMed by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pubmed-ncbi-e-utilities https://pubmed-ncbi-e-utilities.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pubmed-ncbi-e-utilities/#connect).

### How do I connect NCBI PubMed to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NCBI PubMed by UsefulAPI** and the URL `https://pubmed-ncbi-e-utilities.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NCBI API key**. Then install **NCBI PubMed by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NCBI PubMed MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NCBI API key**. See [Before you connect](https://usefulapi.io/pubmed-ncbi-e-utilities/#setup) for where to find it.

### Do I put my NCBI PubMed key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NCBI API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NCBI PubMed credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NCBI PubMed API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NCBI PubMed.

### Can the AI change my NCBI PubMed data?

All 6 NCBI PubMed tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pubmed_usage_status` is free). They do not change the limits of the NCBI PubMed API, which still apply. Each subscription covers this NCBI PubMed server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pubmed_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pubmed_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pubmed_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NCBI PubMed tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pubmed_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NCBI PubMed MCP server page](https://usefulapi.io/pubmed-ncbi-e-utilities/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
