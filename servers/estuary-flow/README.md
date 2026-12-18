# Estuary Flow MCP server

> Inspect Estuary Flow captures, materializations, collections and stats. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Estuary Flow).

- Server URL: https://estuary-flow.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/estuary-flow/

## Connect Estuary Flow to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Estuary Flow by UsefulAPI, URL https://estuary-flow.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Estuary%20Flow%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Festuary-flow.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http estuary-flow https://estuary-flow.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install estuary-flow@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Estuary Flow by UsefulAPI' https://estuary-flow.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add estuary-flow --url https://estuary-flow.usefulapi.io/mcp`, then `codex mcp login estuary-flow`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Estuary Flow by UsefulAPI, URL https://estuary-flow.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Estuary Flow by UsefulAPI, URL https://estuary-flow.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://estuary-flow.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Estuary Flow refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Estuary Flow → **Admin → CLI-API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my data pipelines are currently set up?
- How much data did my main pipeline move this week?
- Show the recent publication history of my catalog.
- Which connectors are available for databases?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Estuary Flow server only.

## Tools (19)

### Read only (12)

- `estuary_list_catalog`: List catalog entities. List live catalog entities (captures, collections, materializations, tests) the user can read, with connector + last-publication metadata. Optionally filter by a catalog-name prefix and spec\_type. Estuary control-plane view live\_specs\_ext.
- `estuary_get_catalog_spec`: Get catalog spec. Get one live catalog entity by its exact catalog\_name, including the full serialized `spec` and compiled `built_spec`. Estuary control-plane view live\_specs\_ext.
- `estuary_get_catalog_stats`: Get catalog stats. Get usage/throughput stats for one catalog entity — bytes & docs read/written (both directions), usage\_seconds, warnings/errors/failures, and txn\_count — per time grain. Optionally bound by a timestamp range. Estuary control-plane view catalog\_stats.
- `estuary_list_connectors`: List connectors. List the connector catalog — available capture/materialization Docker connectors, with titles, descriptions, and logos. Optionally filter to recommended connectors. Estuary control-plane table connectors.
- `estuary_list_connector_versions`: List connector versions. List available versions (image tags) of connectors, with protocol and documentation URL. Optionally filter by connector\_id. Estuary control-plane table connector\_tags.
- `estuary_list_drafts`: List drafts. List the user's draft workspaces (staging areas for catalog edits before publishing). Estuary control-plane table drafts.
- `estuary_list_draft_specs`: List draft specs. List the staged spec entries within a draft (each an insert/replace of a catalog entity pending publication). Estuary control-plane table draft\_specs.
- `estuary_list_publications`: List publications. List publication history/status — each publish attempt of a draft; job\_status carries the queued/success/failed outcome. Estuary control-plane table publications.
- `estuary_list_discovers`: List discovers. List connector discovery jobs (auto-detecting bindings/resources for a capture). Estuary control-plane table discovers.
- `estuary_list_roles`: List roles. List the roles/capabilities the current credential is granted — which catalog prefixes it can read/write/admin. Read-only RPC.
- `estuary_get_tenant`: Get tenant. Get the user's tenant(s) — quotas (tasks/collections), billing tiers, recurring charge, trial start, and payment provider. Estuary control-plane table tenants.
- `estuary_view_task_logs`: View task logs. Fetch the log lines for a job by its logs\_token (a UUID found on a publication, discover, or connector-tag record). Optionally page from a last-seen timestamp. Read-only RPC.

### Changes data (3)

- `estuary_create_draft`: Create draft. WRITE: create a new empty draft workspace (a staging area for catalog changes; does not affect live pipelines). Estuary control-plane: POST /drafts. Returns the created row.
- `estuary_upsert_draft_spec`: Upsert draft spec. WRITE: stage (insert or replace) a catalog spec inside a draft. Edits only the draft — live pipelines are unaffected until the draft is published. Estuary control-plane: POST /draft\_specs (upsert on draft\_id,catalog\_name). Returns the staged row.
- `estuary_publish_draft`: Publish draft. WRITE (DESTRUCTIVE when dry\_run=false): publish a draft. dry\_run=true (default) only VALIDATES the draft without changing anything. dry\_run=false APPLIES the draft to the LIVE catalog — this can create, modify, or DELETE running data pipelines and their data. Set dry\_run=false only when you intend to change live infrastructure. Estuary control-plane: POST /publications. Returns the publication row.

### Your UsefulAPI plan (4)

- `estuary_flow_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `estuary_flow_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Estuary Flow tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `estuary_flow_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Estuary Flow (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `estuary_flow_cancel_subscription`: Cancel the paid plan. Cancel every paid Estuary Flow subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run estuary\_flow\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Estuary Flow in Claude or ChatGPT?

List captures, collections and materializations. See how much data a pipeline moved. Find out why a publication failed. Browse connectors and their versions. Stage a catalog change and validate it. See [what you can do](https://usefulapi.io/estuary-flow/#uses) for the details.

### Is this an official Estuary Flow product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Estuary Flow. The server calls the Estuary Flow API with your own Estuary Flow access, so it sees only the data that your account can see.

### How do I connect Estuary Flow to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Estuary Flow by UsefulAPI** and the URL `https://estuary-flow.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Estuary Flow refresh token**. Then turn on **Estuary Flow by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http estuary-flow https://estuary-flow.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/estuary-flow/#connect).

### How do I connect Estuary Flow to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Estuary Flow by UsefulAPI** and the URL `https://estuary-flow.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Estuary Flow refresh token**. Then install **Estuary Flow by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Estuary Flow MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Estuary Flow refresh token**. See [Before you connect](https://usefulapi.io/estuary-flow/#setup) for where to find it.

### Do I put my Estuary Flow key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Estuary Flow refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Estuary Flow credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Estuary Flow API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Estuary Flow.

### Can the AI change my Estuary Flow data?

Yes, if you approve it. 3 of the 15 Estuary Flow tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`estuary_flow_usage_status` is free). They do not change the limits of the Estuary Flow API, which still apply. Each subscription covers this Estuary Flow server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `estuary_flow_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `estuary_flow_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `estuary_flow_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Estuary Flow tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `estuary_flow_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Estuary Flow MCP server page](https://usefulapi.io/estuary-flow/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
