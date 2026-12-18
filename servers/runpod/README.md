# Runpod MCP server

> Read Pods, endpoints, billing and GPU stock; start, stop or terminate Pods in Runpod. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Runpod).

- Server URL: https://runpod.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/runpod/

## Connect Runpod to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Runpod by UsefulAPI, URL https://runpod.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Runpod%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frunpod.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http runpod https://runpod.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install runpod@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Runpod by UsefulAPI' https://runpod.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add runpod --url https://runpod.usefulapi.io/mcp`, then `codex mcp login runpod`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Runpod by UsefulAPI, URL https://runpod.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Runpod by UsefulAPI, URL https://runpod.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://runpod.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Runpod API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a key in Runpod → **Settings → API Keys**. Pod start, stop and termination need a key with write access to Pods. Your key is used only to call the Runpod API on your behalf; it is never shown to anyone.

## Example requests

- Which of my Pods are running right now, and what GPU does each one use?
- Stop the Pod I left running overnight.
- How much did I spend on Pods this week, by day?
- Which GPU types are available in Europe with a secure cloud right now?
- Show me the requests and queue delay of my Serverless endpoint for the last 24 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Runpod server only.

## Tools (23)

### Read only (17)

- `runpod_get_account`: Get account. Get the Runpod account that owns the API key: its id and email. Good first call to confirm which account is connected.
- `runpod_get_account_limits`: Get account limits. Read the spend rate limit, current spend rate and resource limits of the account before deploying.
- `runpod_get_balance`: Get balance. Read the account balance and billing mode (how much credit is left).
- `runpod_get_billing_history`: Get billing history. Get total spend over time across Pods, Serverless, storage and clusters, in time buckets. Use last\_n for the most recent buckets.
- `runpod_get_pod_billing`: Get Pod billing. Get time-bucketed billing for one Pod or for all Pods: GPU, CPU, disk and total.
- `runpod_list_pods`: List Pods. List Pods owned by the account, with status, GPU, image and cost fields. Use cursor to get more pages.
- `runpod_get_pod`: Get a Pod. Get one Pod by id: compute, container, storage, networking, lifecycle status and connection details.
- `runpod_list_serverless_endpoints`: List Serverless endpoints. List Serverless endpoints owned by the account, with compute, worker limits, scaling and deployment settings.
- `runpod_get_serverless_endpoint`: Get a Serverless endpoint. Get one Serverless endpoint by id: compute, workers, scaling, container and current status.
- `runpod_list_endpoint_workers`: List endpoint workers. List the active workers of one Serverless endpoint, with status, runtime and counts by status.
- `runpod_get_endpoint_request_metrics`: Get endpoint request metrics. Get request counts, execution time and queue delay of one Serverless endpoint as a time series.
- `runpod_list_templates`: List templates. List the reusable Pod and Serverless templates owned by the account, with container, storage, port and environment settings.
- `runpod_get_template`: Get a template. Get one template by id (owned or public): its container and deploy settings.
- `runpod_list_network_volumes`: List network volumes. List the persistent network volumes owned by the account, with size, data center and storage tier.
- `runpod_list_gpu_types`: List GPU types. List GPU types with pricing. Set include\_availability to see stock for a product, GPU count and cloud type.
- `runpod_list_data_centers`: List data centers. List Runpod data centers with region, compliance and storage details. Filter by region or compliance.
- `runpod_list_audit_logs`: List audit logs. List the audit trail: who did what to which resource and when. Filter by action, actor, time range or search text.

### Changes data (2)

- `runpod_set_pod_state`: Start or stop a Pod. Start or stop one Pod. A stopped Pod is not billed for compute, but its volume disk still bills. Starting a running Pod or stopping a stopped Pod changes nothing.
- `runpod_terminate_pod`: Terminate a Pod. PERMANENTLY terminate one Pod: compute is released and its host-local persistent storage is destroyed. A network volume is only detached, not deleted. Cannot be undone. Cluster Pods cannot be terminated here.

### Your UsefulAPI plan (4)

- `runpod_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `runpod_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Runpod tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `runpod_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Runpod (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `runpod_cancel_subscription`: Cancel the paid plan. Cancel every paid Runpod subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run runpod\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Runpod in Claude or ChatGPT?

Check which Pods run and what they cost. Review spend and balance. Check GPU stock before a deploy. Check a Serverless endpoint under load. Start or stop a Pod. Terminate a Pod permanently. See [what you can do](https://usefulapi.io/runpod/#uses) for the details.

### Is this an official Runpod product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Runpod. The server calls the Runpod API with your own Runpod access, so it sees only the data that your account can see.

### How do I connect Runpod to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Runpod by UsefulAPI** and the URL `https://runpod.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Runpod API key**. Then turn on **Runpod by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http runpod https://runpod.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/runpod/#connect).

### How do I connect Runpod to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Runpod by UsefulAPI** and the URL `https://runpod.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Runpod API key**. Then install **Runpod by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Runpod MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Runpod API key**. See [Before you connect](https://usefulapi.io/runpod/#setup) for where to find it.

### Do I put my Runpod key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Runpod API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Runpod credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Runpod API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Runpod.

### Can the AI change my Runpod data?

Yes, if you approve it. 2 of the 19 Runpod tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`runpod_usage_status` is free). They do not change the limits of the Runpod API, which still apply. Each subscription covers this Runpod server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `runpod_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `runpod_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `runpod_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Runpod tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `runpod_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Runpod MCP server page](https://usefulapi.io/runpod/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
