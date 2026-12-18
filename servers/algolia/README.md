# Algolia MCP server

> Search indices, read records and synonyms, and add, change or delete records in Algolia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Algolia).

- Server URL: https://algolia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/algolia/

## Connect Algolia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Algolia by UsefulAPI, URL https://algolia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Algolia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Falgolia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http algolia https://algolia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install algolia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Algolia by UsefulAPI' https://algolia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add algolia --url https://algolia.usefulapi.io/mcp`, then `codex mcp login algolia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Algolia by UsefulAPI, URL https://algolia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Algolia by UsefulAPI, URL https://algolia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://algolia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Algolia Application ID** and **Algolia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in the Algolia dashboard under **Settings → API Keys**. Use a key with the **search** permission. Keys with more permissions unlock the write and log tools. Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which indices do we have in Algolia, and how many records is each one holding?
- Search our products index for 'running shoes' under 100 euros, cheapest first.
- Add a synonym so that 'sneakers' also matches 'trainers' in the products index.
- Show the failed API calls from the last 24 hours and what caused them.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Algolia server only.

## Tools (21)

### Read only (13)

- `algolia_list_indices`: List indices. List the indices in the Algolia application with their entry counts, sizes and update times. Good first call.
- `algolia_search_index`: Search an index. Search one index and return the matching records (hits) with highlights and facets when requested. Up to 1,000 hits; use paging for more.
- `algolia_multi_search`: Search several indices. Run one or more search queries across one or more indices in one call and return one result per query, in order. A hit query has indexName and query. A facet query has indexName, type "facet", facet and query.
- `algolia_search_facet_values`: Search facet values. Search the values of one facet in an index, for example brand names that start with "App".
- `algolia_get_object`: Get a record. Get one record by objectID, optionally with only some attributes.
- `algolia_get_objects`: Get several records. Get up to 1,000 records by objectID across indices in one call.
- `algolia_get_settings`: Get index settings. Get an index's settings: searchable and facet attributes, ranking, typo tolerance and more.
- `algolia_search_synonyms`: Search synonyms. Search the synonyms of an index.
- `algolia_get_synonym`: Get a synonym. Get one synonym by objectID.
- `algolia_search_rules`: Search rules. Search the query rules of an index (rules that change results for matching queries or contexts).
- `algolia_get_rule`: Get a rule. Get one query rule by objectID.
- `algolia_get_task`: Check a write task. Check whether an index write (returned as taskID) is published yet.
- `algolia_get_logs`: Get API logs. Get the last seven days of API log entries (queries, indexing, errors), newest first. Needs a key with the logs permission.

### Changes data (4)

- `algolia_save_object`: Add a record. Add a new record with an auto-generated objectID. Changes the index. Returns the new objectID and a taskID.
- `algolia_add_or_replace_object`: Add or replace a record. Add a record with this objectID, or replace the whole existing record. Replacing drops attributes not sent. Changes the index.
- `algolia_partial_update_object`: Update some attributes of a record. Change only the given attributes of one record and keep the rest. Changes the index.
- `algolia_delete_object`: Delete a record. Delete one record by objectID. The record is removed from search results after the returned taskID completes.

### Your UsefulAPI plan (4)

- `algolia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `algolia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Algolia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `algolia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Algolia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `algolia_cancel_subscription`: Cancel the paid plan. Cancel every paid Algolia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run algolia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Algolia in Claude or ChatGPT?

Check indices and their sizes. Test a search before a release. Review synonyms and query rules. Update a record and confirm it. Investigate failed API calls. See [what you can do](https://usefulapi.io/algolia/#uses) for the details.

### Is this an official Algolia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Algolia. The server calls the Algolia API with your own Algolia access, so it sees only the data that your account can see.

### How do I connect Algolia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Algolia by UsefulAPI** and the URL `https://algolia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Algolia Application ID** and **Algolia API key**. Then turn on **Algolia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http algolia https://algolia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/algolia/#connect).

### How do I connect Algolia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Algolia by UsefulAPI** and the URL `https://algolia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Algolia Application ID** and **Algolia API key**. Then install **Algolia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Algolia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Algolia Application ID** and **Algolia API key**. See [Before you connect](https://usefulapi.io/algolia/#setup) for where to find them.

### Do I put my Algolia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Algolia Application ID** and **Algolia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Algolia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Algolia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Algolia.

### Can the AI change my Algolia data?

Yes, if you approve it. 4 of the 17 Algolia tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`algolia_usage_status` is free). They do not change the limits of the Algolia API, which still apply. Each subscription covers this Algolia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `algolia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `algolia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `algolia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Algolia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `algolia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Algolia MCP server page](https://usefulapi.io/algolia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
