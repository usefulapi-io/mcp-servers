# fal.ai MCP server

> Run fal.ai models, poll the inference queue and read model schemas. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by fal.ai).

- Server URL: https://falai.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/falai/

## Connect fal.ai to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name fal.ai by UsefulAPI, URL https://falai.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=fal.ai%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffalai.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http falai https://falai.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install falai@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'fal.ai by UsefulAPI' https://falai.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add falai --url https://falai.usefulapi.io/mcp`, then `codex mcp login falai`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name fal.ai by UsefulAPI, URL https://falai.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name fal.ai by UsefulAPI, URL https://falai.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://falai.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **fal.ai API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one at **fal.ai/dashboard/keys**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which image generation models are available?
- What inputs does a given model need to make an image?
- Which models can turn a text description into a short video?
- Show the available image models and the details listed for each one.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this fal.ai server only.

## Tools (11)

### Read only (4)

- `falai_list_models`: List models. List or search fal.ai models in the registry (paginated). fal.ai API: GET /models (query: keywords, page, total).
- `falai_get_model_schema`: Get model schema. Get the OpenAPI 3 schema for a model — its input/output fields (components.schemas). Use this to learn what inputs a model accepts before submitting.
- `falai_get_request_status`: Get request status. Get the status of a queued request (IN\_QUEUE | IN\_PROGRESS | COMPLETED). fal.ai queue: GET {queue}/{owner}/{app}/requests/{request\_id}/status (optional logs=1); pass the full model\_id, the tool builds the owner/app URL.
- `falai_get_request_result`: Get request result. Get the final output of a COMPLETED queued request. fal.ai queue: GET {queue}/{owner}/{app}/requests/{request\_id}; pass the full model\_id, the tool builds the owner/app URL.

### Changes data (3)

- `falai_submit_request`: Submit request. Submit an inference request to the queue and return immediately (async — does NOT wait for completion). Returns { request\_id, response\_url, status\_url, cancel\_url, queue\_position }. Consumes fal credits when the model runs. fal.ai queue: POST {queue}/{model\_id} with body = the model input.
- `falai_run_model`: Run model (subscribe). Convenience 'subscribe': submit a request, poll its status until COMPLETED, then return the result. Consumes fal credits. If it does not complete within the wait budget, returns a { status, request\_id, status\_url, note } object (NOT an error) so you can keep polling with falai\_get\_request\_status / falai\_get\_request\_result.
- `falai_cancel_request`: Cancel request. Cancel a request. A request still in the queue is removed and does not run (200 { status: 'OK' }); a request already running gets 202 { status: 'CANCELLATION\_REQUESTED' }. fal.ai queue: PUT {queue}/{owner}/{app}/requests/{request\_id}/cancel; pass the full model\_id.

### Your UsefulAPI plan (4)

- `falai_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `falai_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the fal.ai tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `falai_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for fal.ai (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `falai_cancel_subscription`: Cancel the paid plan. Cancel every paid fal.ai subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run falai\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with fal.ai in Claude or ChatGPT?

Find a model by keyword. Check which inputs a model needs. Run a model and get the result. Queue a request and follow its progress. Cancel a queued request that has not started. See [what you can do](https://usefulapi.io/falai/#uses) for the details.

### Is this an official fal.ai product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by fal.ai. The server calls the fal.ai API with your own fal.ai access, so it sees only the data that your account can see.

### How do I connect fal.ai to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **fal.ai by UsefulAPI** and the URL `https://falai.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **fal.ai API key**. Then turn on **fal.ai by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http falai https://falai.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/falai/#connect).

### How do I connect fal.ai to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **fal.ai by UsefulAPI** and the URL `https://falai.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **fal.ai API key**. Then install **fal.ai by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted fal.ai MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **fal.ai API key**. See [Before you connect](https://usefulapi.io/falai/#setup) for where to find it.

### Do I put my fal.ai key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **fal.ai API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my fal.ai credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the fal.ai API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in fal.ai.

### Can the AI change my fal.ai data?

Yes, if you approve it. 3 of the 7 fal.ai tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`falai_usage_status` is free). They do not change the limits of the fal.ai API, which still apply. Each subscription covers this fal.ai server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `falai_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `falai_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `falai_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a fal.ai tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `falai_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [fal.ai MCP server page](https://usefulapi.io/falai/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
