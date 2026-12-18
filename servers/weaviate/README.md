# Weaviate MCP server

> Search collections, read and count objects, and create, update or delete objects in Weaviate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Weaviate).

- Server URL: https://weaviate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/weaviate/

## Connect Weaviate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Weaviate by UsefulAPI, URL https://weaviate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Weaviate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fweaviate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http weaviate https://weaviate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install weaviate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Weaviate by UsefulAPI' https://weaviate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add weaviate --url https://weaviate.usefulapi.io/mcp`, then `codex mcp login weaviate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Weaviate by UsefulAPI, URL https://weaviate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Weaviate by UsefulAPI, URL https://weaviate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://weaviate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weaviate host name** and **Weaviate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The host is the public name of your cluster, for example **my-cluster.weaviate.cloud** for Weaviate Cloud. Use https on port 443 only. The key must be allowed to read the schema. A key that only allows objects in one collection is not enough to connect.

## Example requests

- Which collections do we have, and what properties does each one have?
- Find the five articles most related to 'refund policy' and show their titles.
- How many objects are in each collection, and which tenants are inactive?
- Update the status property of article 3f2a… to published and keep its other fields.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Weaviate server only.

## Tools (17)

### Read only (10)

- `weaviate_get_meta`: Get server metadata. Get the Weaviate version, hostname and enabled modules.
- `weaviate_list_collections`: List collections. List all collections (classes) with their properties, vectorizer and sharding settings. Good first call to see what can be queried.
- `weaviate_get_collection`: Get a collection. Get one collection's schema: properties, vectorizer and index settings.
- `weaviate_list_tenants`: List tenants. List the tenants of a multi-tenant collection with their activity status.
- `weaviate_get_nodes`: Get cluster nodes. Get the status of each cluster node (health, shard counts, version). Use output 'verbose' for shard and object counts per collection. Weaviate Cloud keys, even admin keys, usually get HTTP 403 here; use weaviate\_aggregate for counts.
- `weaviate_list_objects`: List objects. List objects of one collection, one page at a time. Pass the id of the last object as 'after' to get the next page.
- `weaviate_get_object`: Get an object. Get one object by collection and id, with its properties and vector.
- `weaviate_graphql_query`: Run a GraphQL query (deprecated). Run one read-only GraphQL query (Get or Aggregate). Deprecated by Weaviate: new Weaviate Cloud clusters have GraphQL turned off, and Weaviate Cloud turns it off everywhere on 2027-05-01. Prefer weaviate\_search and weaviate\_aggregate; use this only for older or self-hosted servers or for features they lack.
- `weaviate_search`: Search a collection. Search one collection. Modes: bm25 (keyword), hybrid (keyword + vector), near\_text (meaning; needs a vectorizer on the collection), near\_vector (your vector), near\_object (objects similar to one object). Returns results with id, properties and metadata (score or distance). Add a where filter to narrow results. Weaviate API: POST /v1/search/{collection}/{mode} (REST Search API, Preview).
- `weaviate_aggregate`: Count objects. Count the objects of a collection, optionally per value of one property (group\_by; the largest 100 groups unless group\_limit is set) and only those matching a where filter. Weaviate API: POST /v1/aggregate/{collection} (REST Search API, Preview; counts only).

### Changes data (3)

- `weaviate_create_object`: Create an object. Create one object in a collection. Give properties; the server vectorizes it unless you pass a vector.
- `weaviate_update_object`: Update an object. Update an existing object: each property you pass replaces its old value; properties you leave out keep their values.
- `weaviate_delete_object`: Delete an object. Delete one object by collection and id. This cannot be undone.

### Your UsefulAPI plan (4)

- `weaviate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `weaviate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Weaviate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `weaviate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Weaviate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `weaviate_cancel_subscription`: Cancel the paid plan. Cancel every paid Weaviate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run weaviate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Weaviate in Claude or ChatGPT?

Check the schema and size of a cluster. Find related items by keyword or meaning. Review the objects of a collection page by page. Correct one property of an object. Add a new object to a collection. See [what you can do](https://usefulapi.io/weaviate/#uses) for the details.

### Is this an official Weaviate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Weaviate. The server calls the Weaviate API with your own Weaviate access, so it sees only the data that your account can see.

### How do I connect Weaviate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Weaviate by UsefulAPI** and the URL `https://weaviate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Weaviate host name** and **Weaviate API key**. Then turn on **Weaviate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http weaviate https://weaviate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/weaviate/#connect).

### How do I connect Weaviate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Weaviate by UsefulAPI** and the URL `https://weaviate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Weaviate host name** and **Weaviate API key**. Then install **Weaviate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Weaviate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Weaviate host name** and **Weaviate API key**. See [Before you connect](https://usefulapi.io/weaviate/#setup) for where to find them.

### Do I put my Weaviate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Weaviate host name** and **Weaviate API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Weaviate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Weaviate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Weaviate.

### Can the AI change my Weaviate data?

Yes, if you approve it. 3 of the 13 Weaviate tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`weaviate_usage_status` is free). They do not change the limits of the Weaviate API, which still apply. Each subscription covers this Weaviate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `weaviate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `weaviate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `weaviate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Weaviate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `weaviate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Weaviate MCP server page](https://usefulapi.io/weaviate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
