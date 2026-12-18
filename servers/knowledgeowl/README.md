# KnowledgeOwl MCP server

> Read and write knowledge-base articles, categories, snippets, glossary, readers, and search data. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by KnowledgeOwl).

- Server URL: https://knowledgeowl.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/knowledgeowl/

## Connect KnowledgeOwl to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name KnowledgeOwl by UsefulAPI, URL https://knowledgeowl.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=KnowledgeOwl%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fknowledgeowl.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http knowledgeowl https://knowledgeowl.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install knowledgeowl@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'KnowledgeOwl by UsefulAPI' https://knowledgeowl.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add knowledgeowl --url https://knowledgeowl.usefulapi.io/mcp`, then `codex mcp login knowledgeowl`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name KnowledgeOwl by UsefulAPI, URL https://knowledgeowl.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name KnowledgeOwl by UsefulAPI, URL https://knowledgeowl.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://knowledgeowl.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KnowledgeOwl API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in KnowledgeOwl → **Account → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the articles in the Billing category that we have not updated this year.
- Show the comments that readers left on articles this month.
- Draft a new article "How to reset your password" in the Account category.
- Show the revision history of the Getting started article.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this KnowledgeOwl server only.

## Tools (28)

### Read only (18)

- `knowledgeowl_list_articles`: List articles. List knowledge-base articles. KnowledgeOwl API: GET /article.json. Optionally filter by project\_id (the knowledge base). Returns the list envelope { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_get_article`: Get an article. Fetch a single article by id. KnowledgeOwl API: GET /article/{id}.json. Returns { valid, data:{...} }.
- `knowledgeowl_list_categories`: List categories. List categories (the article tree/table of contents). KnowledgeOwl API: GET /category.json. Optionally filter by project\_id. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_get_category`: Get a category. Fetch a single category by id.
- `knowledgeowl_list_tags`: List tags. List article tags. KnowledgeOwl API: GET /tag.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_snippets`: List snippets. List reusable content snippets. KnowledgeOwl API: GET /snippet.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_glossary_terms`: List glossary terms. List glossary terms and definitions. KnowledgeOwl API: GET /glossaryterm.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_comments`: List comments. List reader comments / feedback on articles. KnowledgeOwl API: GET /comment.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_readers`: List readers. List readers (knowledge-base end users / audience accounts). KnowledgeOwl API: GET /reader.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_get_reader`: Get a reader. Fetch a single reader by id.
- `knowledgeowl_list_files`: List files. List files in the file library (images/attachments). KnowledgeOwl API: GET /file.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_article_versions`: List article versions. List article versions. KnowledgeOwl API: GET /articleversion.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_article_revisions`: List article revisions. List article revision history (read-only audit trail). KnowledgeOwl API: GET /articlerevision.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_suggestions`: List search suggestions. List search suggestions / reader search analytics (what readers searched for). KnowledgeOwl API: GET /suggest.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_synonyms`: List synonyms. List search synonyms (terms treated as equivalent by search). KnowledgeOwl API: GET /synonym.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_webhooks`: List webhooks. List configured webhooks. KnowledgeOwl API: GET /webhook.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_list_authors`: List authors. List authors/agents (the team members who write and manage content). KnowledgeOwl API: GET /agent.json. Returns { valid, page\_stats, data:\[...\] }.
- `knowledgeowl_request`: Raw read request. Power-user escape hatch: GET any KnowledgeOwl API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Pass the FULL API path after the base, starting with a slash, INCLUDING any query string, e.g. "/article.json?\_page=2" or "/category/abc123.json". Returns the parsed JSON.

### Changes data (6)

- `knowledgeowl_create_article`: Create an article. MUTATES KnowledgeOwl data: creates a new article. KnowledgeOwl API: POST /article.json (JSON). Required by the API: project\_id, name, status, url\_hash, visibility, and current\_version (a nested object `{ <lang>: { title, body, ... } }` — pass it via the `fields` passthrough). Returns the created article.
- `knowledgeowl_update_article`: Update an article. MUTATES KnowledgeOwl data: updates an existing article. KnowledgeOwl API: PUT /article/{id}.json (JSON — only included fields change). Use the `fields` passthrough for current\_version (title/body) and any other documented field. The path id is never sent in the body.
- `knowledgeowl_create_category`: Create a category. MUTATES KnowledgeOwl data: creates a new category (a node in the article tree). KnowledgeOwl API: POST /category.json (JSON). Required by the API: type, project\_id, url\_hash, name, visibility, status. Pass extra documented fields via `fields`. Returns the created category.
- `knowledgeowl_update_category`: Update a category. MUTATES KnowledgeOwl data: updates an existing category. KnowledgeOwl API: PUT /category/{id}.json (JSON — only included fields change). Use the `fields` passthrough for any other documented field. The path id is never sent in the body.
- `knowledgeowl_create_snippet`: Create a snippet. MUTATES KnowledgeOwl data: creates a reusable content snippet. KnowledgeOwl API: POST /snippet.json (JSON). Pass the snippet body/content and any other documented field via `fields` (e.g. snippet\_text/body). Returns the created snippet.
- `knowledgeowl_create_glossary_term`: Create a glossary term. MUTATES KnowledgeOwl data: creates a glossary term and definition. KnowledgeOwl API: POST /glossaryterm.json (JSON). Pass extra documented fields via `fields`. Returns the created glossary term.

### Your UsefulAPI plan (4)

- `knowledgeowl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `knowledgeowl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the KnowledgeOwl tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `knowledgeowl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for KnowledgeOwl (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `knowledgeowl_cancel_subscription`: Cancel the paid plan. Cancel every paid KnowledgeOwl subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run knowledgeowl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with KnowledgeOwl in Claude or ChatGPT?

List articles and the category tree of a knowledge base. Read what readers say about your articles. See what readers search for. Check the version and revision history of an article. Draft a new article or update an existing one. Add a category, snippet or glossary term. See [what you can do](https://usefulapi.io/knowledgeowl/#uses) for the details.

### Is this an official KnowledgeOwl product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by KnowledgeOwl. The server calls the KnowledgeOwl API with your own KnowledgeOwl access, so it sees only the data that your account can see.

### How do I connect KnowledgeOwl to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **KnowledgeOwl by UsefulAPI** and the URL `https://knowledgeowl.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **KnowledgeOwl API key**. Then turn on **KnowledgeOwl by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http knowledgeowl https://knowledgeowl.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/knowledgeowl/#connect).

### How do I connect KnowledgeOwl to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **KnowledgeOwl by UsefulAPI** and the URL `https://knowledgeowl.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **KnowledgeOwl API key**. Then install **KnowledgeOwl by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted KnowledgeOwl MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **KnowledgeOwl API key**. See [Before you connect](https://usefulapi.io/knowledgeowl/#setup) for where to find it.

### Do I put my KnowledgeOwl key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KnowledgeOwl API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my KnowledgeOwl credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the KnowledgeOwl API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in KnowledgeOwl.

### Can the AI change my KnowledgeOwl data?

Yes, if you approve it. 6 of the 24 KnowledgeOwl tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`knowledgeowl_usage_status` is free). They do not change the limits of the KnowledgeOwl API, which still apply. Each subscription covers this KnowledgeOwl server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `knowledgeowl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `knowledgeowl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `knowledgeowl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a KnowledgeOwl tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `knowledgeowl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [KnowledgeOwl MCP server page](https://usefulapi.io/knowledgeowl/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
