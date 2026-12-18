# Hypertune MCP server

> Evaluate and inspect your Hypertune feature flags from your AI assistant. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hypertune).

- Server URL: https://hypertune.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hypertune/

## Connect Hypertune to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hypertune by UsefulAPI, URL https://hypertune.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hypertune%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhypertune.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hypertune https://hypertune.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hypertune@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hypertune by UsefulAPI' https://hypertune.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hypertune --url https://hypertune.usefulapi.io/mcp`, then `codex mcp login hypertune`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hypertune by UsefulAPI, URL https://hypertune.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hypertune by UsefulAPI, URL https://hypertune.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hypertune.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hypertune API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Hypertune → your **project → Settings** (the "main token"; it's also the token embedded by the SDK setup wizard). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which feature flags exist in my project?
- Is the new checkout flag on for a user in the UK?
- What would the pricing flag return for a user on the pro plan?
- Show me the underlying rules behind my beta access flag.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Hypertune server only.

## Tools (9)

### Read only (5)

- `hypertune_evaluate`: Evaluate feature flags. Evaluate one or more feature flags for a given context and get their resolved values. Builds `query { root(context: <context>) { <selection> } }`. Provide `selection` = the flag fields to read (e.g. `exampleFlag anotherFlag { nestedField }`) and `context` = the evaluation context (environment + user/attributes). Every field must supply all of its arguments (Hypertune reduces the flag logic to a JSON result). Use hypertune\_list\_flags / hypertune\_introspect first if you don't know the flag names.
- `hypertune_get_logic`: Get flag logic (unreduced). Fetch the underlying LOGIC of flags without reducing them — i.e. `query { root { <selection> } }` with no context. Returns the flag's conditional expression / rules rather than a single resolved value, useful for inspecting how a flag is configured. If the schema requires a context arg you can still pass a partial one via `context`.
- `hypertune_query`: Run a raw GraphQL query. Run an arbitrary GraphQL query (and optional variables) against the Hypertune edge endpoint. Power-user escape hatch for full control — each Hypertune project has its own generated schema, so this handles any flag shape, nested selections, inline enum literals, or variables the convenience tools can't express. The query root field is `root(context: ...)`.
- `hypertune_introspect`: Introspect the GraphQL schema. Run a GraphQL introspection query to discover the project's schema — all types and fields, including the available flags and the shape of the evaluation context. Best-effort: some edge deployments disable introspection, in which case this returns a clear error (use hypertune\_query with a known flag name instead).
- `hypertune_list_flags`: List feature flags. List the project's top-level feature flags (the fields of the query root type) with their return types and descriptions, derived from GraphQL introspection. A convenient first call to see what flags exist before evaluating. Requires introspection to be enabled on the edge endpoint.

### Your UsefulAPI plan (4)

- `hypertune_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hypertune_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hypertune tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hypertune_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hypertune (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hypertune_cancel_subscription`: Cancel the paid plan. Cancel every paid Hypertune subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hypertune\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hypertune in Claude or ChatGPT?

List the feature flags of a project. Check what a flag returns for a given user. Inspect the rules behind a flag. Compare a flag for a UK and a US user. Run a custom query for a special flag shape. See [what you can do](https://usefulapi.io/hypertune/#uses) for the details.

### Is this an official Hypertune product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hypertune. The server calls the Hypertune API with your own Hypertune access, so it sees only the data that your account can see.

### How do I connect Hypertune to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hypertune by UsefulAPI** and the URL `https://hypertune.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hypertune API token**. Then turn on **Hypertune by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hypertune https://hypertune.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hypertune/#connect).

### How do I connect Hypertune to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hypertune by UsefulAPI** and the URL `https://hypertune.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hypertune API token**. Then install **Hypertune by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hypertune MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hypertune API token**. See [Before you connect](https://usefulapi.io/hypertune/#setup) for where to find it.

### Do I put my Hypertune key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hypertune API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hypertune credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hypertune API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hypertune.

### Can the AI change my Hypertune data?

All 5 Hypertune tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hypertune_usage_status` is free). They do not change the limits of the Hypertune API, which still apply. Each subscription covers this Hypertune server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hypertune_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hypertune_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hypertune_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hypertune tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hypertune_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hypertune MCP server page](https://usefulapi.io/hypertune/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
