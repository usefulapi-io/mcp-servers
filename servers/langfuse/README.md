# Langfuse MCP server

> Read traces, metrics, scores, prompts and datasets; add scores to traces in Langfuse. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Langfuse).

- Server URL: https://langfuse.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/langfuse/

## Connect Langfuse to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Langfuse by UsefulAPI, URL https://langfuse.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Langfuse%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flangfuse.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http langfuse https://langfuse.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install langfuse@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Langfuse by UsefulAPI' https://langfuse.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add langfuse --url https://langfuse.usefulapi.io/mcp`, then `codex mcp login langfuse`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Langfuse by UsefulAPI, URL https://langfuse.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Langfuse by UsefulAPI, URL https://langfuse.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://langfuse.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Langfuse public key**, **Langfuse secret key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both keys in Langfuse → your project → **Settings → API keys** (create a key pair there if you have none). Choose the region the project was created in: EU, US or Japan. Your keys are used only to call the Langfuse API on your behalf; they are never shown to anyone.

## Example requests

- Which traces had an error in the last 24 hours, and what was the error?
- What did our generations cost this week, grouped by model?
- Show the scores our evaluators gave the support-bot traces from yesterday.
- Which prompt version carries the production label, and what does it say?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Langfuse server only.

## Tools (18)

### Read only (13)

- `langfuse_get_project`: Get the connected project. Get the Langfuse project this key pair belongs to (id and name). Good first call to confirm the connection.
- `langfuse_list_observations`: List observations (and traces). List observations, the spans, generations and events of your LLM traces, newest first. Set is\_root\_observation to true to list traces (one root observation per trace). Use fields to choose response groups (default core,basic; add io, usage, model, metadata when needed).
- `langfuse_get_metrics`: Run a metrics query. Run an aggregate query for counts, token usage, cost, latency or scores over observations or scores. "query" is a JSON object with view (observations, scores-numeric, scores-boolean or scores-categorical), optional dimensions, metrics (each with measure and aggregation) and filters.
- `langfuse_list_scores`: List scores. List scores (quality ratings from humans, the API or evaluators) on traces, observations or sessions. Filter by name, source, data type or the object scored.
- `langfuse_list_score_configs`: List score configs. List score configs: the named scores your project defines (data type, value range, categories).
- `langfuse_list_prompts`: List prompts. List prompt names in the project, with their labels, tags and versions. Filter by name, label or tag.
- `langfuse_get_prompt`: Get a prompt. Get one prompt version: its text or chat messages, config, labels and tags. Pick a version number or a label (default: the latest).
- `langfuse_list_datasets`: List datasets. List evaluation datasets in the project.
- `langfuse_get_dataset`: Get a dataset. Get one dataset by name: its description, metadata and item count.
- `langfuse_list_dataset_items`: List dataset items. List the items (inputs and expected outputs) of datasets, filterable by dataset name or by the trace or observation they came from.
- `langfuse_list_models`: List model definitions. List the model definitions used for cost and token tracking (name, match pattern, prices per unit).
- `langfuse_list_comments`: List comments. List comments that people left on traces, observations, sessions or prompts. Filter by object type, object id or author.
- `langfuse_list_annotation_queues`: List annotation queues. List annotation queues: review queues where people score traces or observations by hand.

### Changes data (1)

- `langfuse_create_score`: Create a score. Add one score to a trace, observation or session, for example a quality rating from your own check. The value is a number for NUMERIC and BOOLEAN (0 or 1) scores, and text for CATEGORICAL and TEXT scores. Give trace\_id, observation\_id or session\_id. This creates a new record each call.

### Your UsefulAPI plan (4)

- `langfuse_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `langfuse_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Langfuse tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `langfuse_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Langfuse (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `langfuse_cancel_subscription`: Cancel the paid plan. Cancel every paid Langfuse subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run langfuse\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Langfuse in Claude or ChatGPT?

List recent traces and their details. Measure cost and latency by model. Review evaluator and human scores. Check which prompt version is live. Review datasets, comments and annotation queues. Add a quality score to a trace. See [what you can do](https://usefulapi.io/langfuse/#uses) for the details.

### Is this an official Langfuse product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Langfuse. The server calls the Langfuse API with your own Langfuse access, so it sees only the data that your account can see.

### How do I connect Langfuse to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Langfuse by UsefulAPI** and the URL `https://langfuse.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Langfuse public key**, **Langfuse secret key** and **Region**. Then turn on **Langfuse by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http langfuse https://langfuse.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/langfuse/#connect).

### How do I connect Langfuse to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Langfuse by UsefulAPI** and the URL `https://langfuse.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Langfuse public key**, **Langfuse secret key** and **Region**. Then install **Langfuse by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Langfuse MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Langfuse public key**, **Langfuse secret key** and **Region**. See [Before you connect](https://usefulapi.io/langfuse/#setup) for where to find them.

### Do I put my Langfuse key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Langfuse public key**, **Langfuse secret key** and **Region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Langfuse credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Langfuse API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Langfuse.

### Can the AI change my Langfuse data?

Yes, if you approve it. 1 of the 14 Langfuse tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`langfuse_usage_status` is free). They do not change the limits of the Langfuse API, which still apply. Each subscription covers this Langfuse server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `langfuse_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `langfuse_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `langfuse_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Langfuse tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `langfuse_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Langfuse MCP server page](https://usefulapi.io/langfuse/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
