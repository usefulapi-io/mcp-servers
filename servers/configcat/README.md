# ConfigCat MCP server

> Read flags, stale flags, segments and audit logs; create flags and tags in ConfigCat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ConfigCat).

- Server URL: https://configcat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/configcat/

## Connect ConfigCat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ConfigCat by UsefulAPI, URL https://configcat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ConfigCat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconfigcat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http configcat https://configcat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install configcat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ConfigCat by UsefulAPI' https://configcat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add configcat --url https://configcat.usefulapi.io/mcp`, then `codex mcp login configcat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ConfigCat by UsefulAPI, URL https://configcat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ConfigCat by UsefulAPI, URL https://configcat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://configcat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public API identity** and **Public API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in ConfigCat → **My Account → Public API credentials**. Use a credential that is only for this connection. Your secret is sent to ConfigCat on each call, as the API requires. Delete the credential in ConfigCat to stop access.

## Example requests

- Which feature flags are stale in our product, and how old are they?
- Create a boolean flag called new-checkout in the Staging config.
- Show the audit log entries for the Production environment from last week.
- How much of our monthly request quota have we used?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ConfigCat server only.

## Tools (21)

### Read only (14)

- `configcat_get_me`: Get the signed-in user. Show the user that the Public API credentials belong to (id, email, full name). Use it to confirm which account is connected.
- `configcat_list_organizations`: List organizations. List the organizations the user can access, with their ids. Start here to find an organization id for usage and quota.
- `configcat_list_products`: List products. List the products (projects) the user can access, with their ids and approval settings.
- `configcat_get_product`: Get a product. Show one product by id: name, description, whether reasons and approvals are required.
- `configcat_list_configs`: List configs. List the configs of a product (a config holds one set of flags, for example a web app).
- `configcat_list_environments`: List environments. List the environments of a product (for example Development, Staging, Production).
- `configcat_list_flags`: List feature flags. List the feature flags (settings) of one config: key, name, hint, type (boolean, string, int, double), tags.
- `configcat_get_flag`: Get a feature flag. Show one feature flag by its numeric setting id: key, name, hint, type, config, tags, predefined variations.
- `configcat_list_stale_flags`: List stale flags. List flags that look stale (old and unused, called zombie flags by ConfigCat) in a product, so you can plan their removal.
- `configcat_list_tags`: List tags. List the tags of a product. Tags group flags (for example by team or by feature).
- `configcat_list_segments`: List segments. List the user segments of a product (reusable targeting rules, for example beta testers).
- `configcat_list_webhooks`: List webhooks. List the webhooks of a product (URLs that ConfigCat calls when a flag changes). The signing secret is not returned.
- `configcat_list_audit_logs`: List audit log items. List audit log items of a product: who changed what and when (for example settingChanged, settingValueChanged, environmentCreated).
- `configcat_get_usage_and_quota`: Get usage and quota. Show the monthly request usage, the request limit and the traffic limit of an organization, optionally for one product.

### Changes data (3)

- `configcat_create_flag`: Create a feature flag. CREATES a new feature flag (setting) in a config. The key must be unique in that config. It does not change any flag value in any environment.
- `configcat_update_flag`: Update a feature flag's name or hint. CHANGES the name and/or hint (description) of one feature flag. Flag values are NOT changed. Send at least one of name or hint. PATCH /v1/settings/{settingId} (JSON Patch).
- `configcat_create_tag`: Create a tag. CREATES a tag in a product. Tags group flags. It does not attach the tag to any flag.

### Your UsefulAPI plan (4)

- `configcat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `configcat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ConfigCat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `configcat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ConfigCat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `configcat_cancel_subscription`: Cancel the paid plan. Cancel every paid ConfigCat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run configcat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ConfigCat in Claude or ChatGPT?

Find stale flags and plan their removal. Check who changed a flag and when. Track request usage against the monthly quota. Review the flags, configs and segments of a product. Create a flag and a tag for its team. Rename a flag or change its hint. See [what you can do](https://usefulapi.io/configcat/#uses) for the details.

### Is this an official ConfigCat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ConfigCat. The server calls the ConfigCat API with your own ConfigCat access, so it sees only the data that your account can see.

### How do I connect ConfigCat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ConfigCat by UsefulAPI** and the URL `https://configcat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Public API identity** and **Public API secret**. Then turn on **ConfigCat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http configcat https://configcat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/configcat/#connect).

### How do I connect ConfigCat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ConfigCat by UsefulAPI** and the URL `https://configcat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Public API identity** and **Public API secret**. Then install **ConfigCat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ConfigCat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Public API identity** and **Public API secret**. See [Before you connect](https://usefulapi.io/configcat/#setup) for where to find them.

### Do I put my ConfigCat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public API identity** and **Public API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ConfigCat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ConfigCat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ConfigCat.

### Can the AI change my ConfigCat data?

Yes, if you approve it. 3 of the 17 ConfigCat tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`configcat_usage_status` is free). They do not change the limits of the ConfigCat API, which still apply. Each subscription covers this ConfigCat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `configcat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `configcat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `configcat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ConfigCat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `configcat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ConfigCat MCP server page](https://usefulapi.io/configcat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
