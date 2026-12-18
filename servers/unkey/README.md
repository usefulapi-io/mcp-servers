# Unkey MCP server

> Manage API keys, identities, permissions, rate-limit overrides and verification analytics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Unkey).

- Server URL: https://unkey.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/unkey/

## Connect Unkey to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Unkey by UsefulAPI, URL https://unkey.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Unkey%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Funkey.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http unkey https://unkey.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install unkey@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Unkey by UsefulAPI' https://unkey.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add unkey --url https://unkey.usefulapi.io/mcp`, then `codex mcp login unkey`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Unkey by UsefulAPI, URL https://unkey.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Unkey by UsefulAPI, URL https://unkey.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://unkey.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Unkey root key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Unkey → **Settings → Root Keys**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the customer identities we have set up, with their saved details.
- How many verifications did our keys have in the last 7 days?
- Show how many key checks passed or failed in the last seven days.
- List the roles and permissions we have set up for customer access.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Unkey server only.

## Tools (23)

### Read only (12)

- `unkey_liveness`: Check API health. Check that the Unkey API is reachable and the root key works. The only GET in the v2 surface.
- `unkey_get_key`: Get one key by id. Fetch a key's metadata by its key id — name, owner, permissions, credits, rate limits and whether it is enabled. Read-only despite being a POST.
- `unkey_whoami_key`: Look up a key by its secret. Given a plaintext API key, return which key it is and its metadata — without spending credits or recording a verification. This is the safe way to identify a key a customer sent you.
- `unkey_get_api`: Get one API. Fetch an API namespace by id. Read-only despite being a POST.
- `unkey_list_api_keys`: List the keys of an API. List every key issued under one API, optionally narrowed to a single customer by externalId. Read-only despite being a POST.
- `unkey_list_identities`: List identities. List identities — the end users or organisations your keys belong to. Read-only despite being a POST.
- `unkey_get_identity`: Get one identity. Fetch a single identity with its metadata and shared rate limits. Read-only despite being a POST.
- `unkey_list_permissions`: List permissions. List the permissions defined in the workspace. Read-only despite being a POST.
- `unkey_list_roles`: List roles. List the roles defined in the workspace. Read-only despite being a POST.
- `unkey_list_ratelimit_overrides`: List rate-limit overrides. List the per-identifier overrides in one rate-limit namespace. Read-only despite being a POST.
- `unkey_get_ratelimit_override`: Get one rate-limit override. Fetch the override for one identifier in a namespace. Read-only despite being a POST.
- `unkey_query_verification_analytics`: Query key-verification analytics. Run a read-only SQL query over key-verification analytics. The query must use one of the public aliases: key\_verifications\_v1, key\_verifications\_per\_minute\_v1, key\_verifications\_per\_hour\_v1, key\_verifications\_per\_day\_v1 or key\_verifications\_per\_month\_v1. Physical default.\* table names are rejected, and results are scoped to your workspace.

### Changes data (7)

- `unkey_create_api`: Create an API. Create a new API namespace to issue keys under.
- `unkey_create_key`: Create an API key. Issue a new API key under an API. The plaintext key is returned ONCE in the response and cannot be retrieved later unless recoverable is set.
- `unkey_update_key`: Update a key. Change a key's name, owner, metadata, expiry, roles, permissions or enabled state.
- `unkey_update_key_credits`: Update a key's credits. Set, increment or decrement a key's remaining credits. Use set with no value for unlimited.
- `unkey_delete_key`: Delete a key. Revoke a key. By default this is a soft delete the key stops working but stays queryable; pass permanent to erase it.
- `unkey_create_identity`: Create an identity. Create an identity — an end user or organisation that keys and shared rate limits attach to.
- `unkey_set_ratelimit_override`: Set a rate-limit override. Set a custom rate limit for one identifier in a namespace — how you raise or lower a single customer's limit.

### Your UsefulAPI plan (4)

- `unkey_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `unkey_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Unkey tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `unkey_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Unkey (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `unkey_cancel_subscription`: Cancel the paid plan. Cancel every paid Unkey subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run unkey\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Unkey in Claude or ChatGPT?

Look up a key and its settings. List the keys of an API or of one customer. Count passed and failed key checks in a period. Review identities, roles and permissions. Issue, change or revoke an API key. See [what you can do](https://usefulapi.io/unkey/#uses) for the details.

### Is this an official Unkey product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Unkey. The server calls the Unkey API with your own Unkey access, so it sees only the data that your account can see.

### How do I connect Unkey to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Unkey by UsefulAPI** and the URL `https://unkey.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Unkey root key**. Then turn on **Unkey by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http unkey https://unkey.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/unkey/#connect).

### How do I connect Unkey to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Unkey by UsefulAPI** and the URL `https://unkey.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Unkey root key**. Then install **Unkey by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Unkey MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Unkey root key**. See [Before you connect](https://usefulapi.io/unkey/#setup) for where to find it.

### Do I put my Unkey key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Unkey root key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Unkey credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Unkey API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Unkey.

### Can the AI change my Unkey data?

Yes, if you approve it. 7 of the 19 Unkey tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`unkey_usage_status` is free). They do not change the limits of the Unkey API, which still apply. Each subscription covers this Unkey server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `unkey_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `unkey_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `unkey_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Unkey tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `unkey_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Unkey MCP server page](https://usefulapi.io/unkey/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
