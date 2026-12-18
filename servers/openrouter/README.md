# OpenRouter MCP server

> Read account credits, keys, guardrails and usage, and browse the model catalog in OpenRouter. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by OpenRouter).

- Server URL: https://openrouter.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/openrouter/

## Connect OpenRouter to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name OpenRouter by UsefulAPI, URL https://openrouter.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=OpenRouter%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fopenrouter.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http openrouter https://openrouter.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install openrouter@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'OpenRouter by UsefulAPI' https://openrouter.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add openrouter --url https://openrouter.usefulapi.io/mcp`, then `codex mcp login openrouter`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name OpenRouter by UsefulAPI, URL https://openrouter.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name OpenRouter by UsefulAPI, URL https://openrouter.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://openrouter.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OpenRouter API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy a key in OpenRouter → **Settings → Keys**. Your key is used only to call the OpenRouter API on your behalf and to derive a private account id; it is never shown to anyone. Credit, key and guardrail tools need a management key.

## Example requests

- How much credit have I used this month, and how much is left?
- Which models support tool calling and cost less than $1 per million output tokens?
- Which keys on my account are close to their spend limit?
- Show me the endpoints and uptime of the cheapest provider for gpt-4o.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this OpenRouter server only.

## Tools (20)

### Read only (16)

- `openrouter_get_current_key`: Get the current API key. Get the API key this connection uses: its label, spend and remaining limit, budgets, expiry, free-tier status and data regions. A good first call to check the connection.
- `openrouter_get_credits`: Get credit balance. Get the account's total credits purchased and used. Needs a MANAGEMENT key (a normal API key gets HTTP 401 or 403).
- `openrouter_get_activity`: Get activity by endpoint. Get account activity grouped by endpoint for the last 30 completed UTC days: requests, tokens and spend. May need a MANAGEMENT key (HTTP 401 or 403 otherwise).
- `openrouter_list_keys`: List API keys. List the API keys on the account, with usage and limits. Needs a MANAGEMENT key (a normal API key gets HTTP 401 or 403).
- `openrouter_get_key`: Get an API key. Get one API key by its hash (from openrouter\_list\_keys): usage, limit, expiry and budgets. Needs a MANAGEMENT key.
- `openrouter_list_guardrails`: List guardrails. List the guardrails (spend and provider rules for keys and members). Needs a MANAGEMENT key.
- `openrouter_get_guardrail`: Get a guardrail. Get one guardrail by id (from openrouter\_list\_guardrails). Needs a MANAGEMENT key.
- `openrouter_get_generation`: Get generation metadata. Get the request and usage metadata of one past generation: model, provider, tokens, cost and latency. The id comes from the response of an earlier call (x-generation-id).
- `openrouter_get_generation_content`: Get stored generation content. Get the stored prompt, completion and error text of one past generation. Only works when the account stored that content (logging on).
- `openrouter_list_models`: List models. List the models OpenRouter offers: context length, prices per token, supported parameters and modalities. Filter with q, modalities or supported parameters.
- `openrouter_list_models_for_account`: List models for this account. List the models this API key may use, after the account's provider and privacy settings and guardrails. Text output models by default.
- `openrouter_count_models`: Count models. Get the total number of models OpenRouter offers, optionally by output modality.
- `openrouter_get_model`: Get a model. Get the full details of one model by its author and slug, for example openai and gpt-4o. Variant suffixes such as :free work.
- `openrouter_list_model_endpoints`: List endpoints of a model. List the provider endpoints that serve one model, with each provider's price, context length, uptime and latency.
- `openrouter_list_providers`: List providers. List the upstream model providers OpenRouter routes to (name, slug, data policy links).
- `openrouter_list_embedding_models`: List embedding models. List the embedding models OpenRouter offers with their properties.

### Your UsefulAPI plan (4)

- `openrouter_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `openrouter_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the OpenRouter tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `openrouter_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for OpenRouter (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `openrouter_cancel_subscription`: Cancel the paid plan. Cancel every paid OpenRouter subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run openrouter\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with OpenRouter in Claude or ChatGPT?

Check the connected key and its recent spend. Review credits and API keys. Compare the providers of one model. Find models that fit a filter. Look up one past generation. See [what you can do](https://usefulapi.io/openrouter/#uses) for the details.

### Is this an official OpenRouter product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by OpenRouter. The server calls the OpenRouter API with your own OpenRouter access, so it sees only the data that your account can see.

### How do I connect OpenRouter to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **OpenRouter by UsefulAPI** and the URL `https://openrouter.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OpenRouter API key**. Then turn on **OpenRouter by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http openrouter https://openrouter.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/openrouter/#connect).

### How do I connect OpenRouter to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **OpenRouter by UsefulAPI** and the URL `https://openrouter.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OpenRouter API key**. Then install **OpenRouter by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted OpenRouter MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OpenRouter API key**. See [Before you connect](https://usefulapi.io/openrouter/#setup) for where to find it.

### Do I put my OpenRouter key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OpenRouter API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my OpenRouter credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the OpenRouter API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in OpenRouter.

### Can the AI change my OpenRouter data?

All 16 OpenRouter tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`openrouter_usage_status` is free). They do not change the limits of the OpenRouter API, which still apply. Each subscription covers this OpenRouter server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `openrouter_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `openrouter_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `openrouter_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a OpenRouter tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `openrouter_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [OpenRouter MCP server page](https://usefulapi.io/openrouter/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
