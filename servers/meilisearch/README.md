# Meilisearch MCP server

> Search indexes, read documents and tasks, and add or delete documents in Meilisearch. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Meilisearch).

- Server URL: https://meilisearch.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/meilisearch/

## Connect Meilisearch to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Meilisearch by UsefulAPI, URL https://meilisearch.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Meilisearch%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmeilisearch.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http meilisearch https://meilisearch.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install meilisearch@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Meilisearch by UsefulAPI' https://meilisearch.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add meilisearch --url https://meilisearch.usefulapi.io/mcp`, then `codex mcp login meilisearch`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Meilisearch by UsefulAPI, URL https://meilisearch.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Meilisearch by UsefulAPI, URL https://meilisearch.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://meilisearch.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Meilisearch host name** and **Meilisearch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The host is the public name of your server, for example **ms-xxxx.region.meilisearch.io** for Meilisearch Cloud. Use https on port 443 only. The key must be allowed to list indexes (the master key, or a key with indexes.get rights). A search-only key is not enough to connect.

## Example requests

- Which indexes do we have, and how many documents are in each?
- Search our products for 'waterproof jacket' under 150 and show the brands as facets.
- Show the failed indexing tasks from the last day and their error messages.
- Update the price of product 4821 to 89.90 without changing its other fields.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Meilisearch server only.

## Tools (19)

### Read only (12)

- `meilisearch_get_version`: Get server version. Get the Meilisearch version, build commit and build date of the server. Good first call to check the connection.
- `meilisearch_list_indexes`: List indexes. List the indexes (uid, primary key, created and updated times) with paging.
- `meilisearch_get_index`: Get an index. Get one index by uid: its primary key and its created and updated times.
- `meilisearch_get_index_stats`: Get index stats. Get the document count, storage size, indexing state and the count of documents per field of one index.
- `meilisearch_get_stats`: Get server stats. Get the database size, the last update time and the document count and indexing state of every index.
- `meilisearch_get_settings`: Get index settings. Get all settings of one index: searchable, displayed, filterable and sortable attributes, ranking rules, synonyms, stop words and typo tolerance.
- `meilisearch_list_tasks`: List tasks. List asynchronous tasks (document additions, index changes, settings updates) with their status. Newest tasks come first by default; set reverse to true for oldest first. Use it to see what is still processing or failed.
- `meilisearch_get_task`: Get a task. Get one task by uid: its status, its type, the error if it failed, and its timings.
- `meilisearch_get_documents`: List documents. List documents of one index with paging. Pick fields to return and a filter (filterable attributes only).
- `meilisearch_get_document`: Get a document. Get one document by its id, optionally with only some fields.
- `meilisearch_search`: Search an index. Run a typo-tolerant search in one index, with filters, sorting, facet counts and highlighting.
- `meilisearch_multi_search`: Run several searches. Run up to 20 searches over one or more indexes in one request. Each query names its index.

### Changes data (3)

- `meilisearch_create_index`: Create an index. Create an empty index with a uid and an optional primary key. Returns a task: check it with meilisearch\_get\_task.
- `meilisearch_upsert_documents`: Add or update documents. Add documents to an index, or update them when their id exists (fields not sent are kept). Asynchronous: returns a task.
- `meilisearch_delete_document`: Delete a document. Delete one document by its id. Asynchronous: returns a task. Other documents are not touched.

### Your UsefulAPI plan (4)

- `meilisearch_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `meilisearch_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Meilisearch tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `meilisearch_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Meilisearch (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `meilisearch_cancel_subscription`: Cancel the paid plan. Cancel every paid Meilisearch subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run meilisearch\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Meilisearch in Claude or ChatGPT?

Check the health of each index. Find failed indexing tasks. Test search results. Update product records. Read the search settings of an index. See [what you can do](https://usefulapi.io/meilisearch/#uses) for the details.

### Is this an official Meilisearch product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Meilisearch. The server calls the Meilisearch API with your own Meilisearch access, so it sees only the data that your account can see.

### How do I connect Meilisearch to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Meilisearch by UsefulAPI** and the URL `https://meilisearch.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Meilisearch host name** and **Meilisearch API key**. Then turn on **Meilisearch by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http meilisearch https://meilisearch.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/meilisearch/#connect).

### How do I connect Meilisearch to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Meilisearch by UsefulAPI** and the URL `https://meilisearch.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Meilisearch host name** and **Meilisearch API key**. Then install **Meilisearch by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Meilisearch MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Meilisearch host name** and **Meilisearch API key**. See [Before you connect](https://usefulapi.io/meilisearch/#setup) for where to find them.

### Do I put my Meilisearch key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Meilisearch host name** and **Meilisearch API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Meilisearch credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Meilisearch API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Meilisearch.

### Can the AI change my Meilisearch data?

Yes, if you approve it. 3 of the 15 Meilisearch tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`meilisearch_usage_status` is free). They do not change the limits of the Meilisearch API, which still apply. Each subscription covers this Meilisearch server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `meilisearch_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `meilisearch_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `meilisearch_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Meilisearch tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `meilisearch_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Meilisearch MCP server page](https://usefulapi.io/meilisearch/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
