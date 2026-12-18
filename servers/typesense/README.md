# Typesense MCP server

> Search collections, read and write documents, and inspect synonyms and aliases in Typesense. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Typesense).

- Server URL: https://typesense.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/typesense/

## Connect Typesense to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Typesense by UsefulAPI, URL https://typesense.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Typesense%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftypesense.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http typesense https://typesense.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install typesense@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Typesense by UsefulAPI' https://typesense.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add typesense --url https://typesense.usefulapi.io/mcp`, then `codex mcp login typesense`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Typesense by UsefulAPI, URL https://typesense.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Typesense by UsefulAPI, URL https://typesense.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://typesense.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typesense host name** and **Typesense API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The host is the public name of your server, for example **xyz-1.a1.typesense.net** for Typesense Cloud. Use https on port 443 only. The key must be allowed to list collections (an admin key, or a key with collections list rights). A search-only key is not enough to connect.

## Example requests

- Which collections do we have, and how many documents are in each?
- Search our products for 'waterproof jacket' under 150 and show the brands.
- Show the synonym sets that map words to each other for our help-center search.
- Update the price of product 4821 to 89.90 without changing its other fields.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Typesense server only.

## Tools (20)

### Read only (12)

- `typesense_get_health`: Check server health. Check whether the Typesense server is ready to accept requests.
- `typesense_list_collections`: List collections. List all collections with their names, field schemas, document counts and default sorting field. Good first call to see what is searchable.
- `typesense_get_collection`: Get a collection. Get one collection: its field schema, document count and settings.
- `typesense_search`: Search documents. Search one collection with typo-tolerant full-text search, filters, sorting, facets and pagination. Returns hits, found count and facet counts.
- `typesense_multi_search`: Search several collections. Run up to 10 searches in one request, each on its own collection, and return one result per search.
- `typesense_get_document`: Get a document. Get one document from a collection by its id.
- `typesense_list_synonym_sets`: List synonym sets. List all synonym sets (words treated as equal in search).
- `typesense_get_synonym_set`: Get a synonym set. Get one synonym set and its items.
- `typesense_list_curation_sets`: List curation sets. List all curation sets (pinned and hidden results rules).
- `typesense_list_aliases`: List aliases. List all collection aliases. An alias points to a collection, so an app can switch collections without a code change.
- `typesense_get_alias`: Get an alias. Get one alias and the collection it points to.
- `typesense_list_analytics_rules`: List analytics rules. List analytics rules that count searches or clicks into popular-query collections. Optionally filter by rule\_tag.

### Changes data (4)

- `typesense_create_collection`: Create a collection. Create a new collection with a field schema. Fails with HTTP 409 if the name already exists. Writes data structure only: it stores no documents.
- `typesense_upsert_document`: Create or replace a document. Create a document, or replace it when a document with the same id exists. The document must include its id, so a retry replaces the same document.
- `typesense_update_document`: Update fields of a document. Change some fields of an existing document and keep the rest. Only the given fields change. Calling it twice with the same data gives the same result.
- `typesense_delete_document`: Delete a document. Delete one document by id. This tool cannot restore a deleted document.

### Your UsefulAPI plan (4)

- `typesense_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `typesense_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Typesense tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `typesense_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Typesense (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `typesense_cancel_subscription`: Cancel the paid plan. Cancel every paid Typesense subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run typesense\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Typesense in Claude or ChatGPT?

Search a collection with filters. Explore a collection schema. Review synonyms, curations and aliases. Correct the fields of one document. Load documents into a new collection. See [what you can do](https://usefulapi.io/typesense/#uses) for the details.

### Is this an official Typesense product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Typesense. The server calls the Typesense API with your own Typesense access, so it sees only the data that your account can see.

### How do I connect Typesense to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Typesense by UsefulAPI** and the URL `https://typesense.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Typesense host name** and **Typesense API key**. Then turn on **Typesense by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http typesense https://typesense.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/typesense/#connect).

### How do I connect Typesense to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Typesense by UsefulAPI** and the URL `https://typesense.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Typesense host name** and **Typesense API key**. Then install **Typesense by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Typesense MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Typesense host name** and **Typesense API key**. See [Before you connect](https://usefulapi.io/typesense/#setup) for where to find them.

### Do I put my Typesense key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Typesense host name** and **Typesense API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Typesense credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Typesense API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Typesense.

### Can the AI change my Typesense data?

Yes, if you approve it. 4 of the 16 Typesense tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`typesense_usage_status` is free). They do not change the limits of the Typesense API, which still apply. Each subscription covers this Typesense server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `typesense_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `typesense_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `typesense_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Typesense tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `typesense_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Typesense MCP server page](https://usefulapi.io/typesense/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
