# Clever Cloud MCP server

> Read applications, deployments, instances, domains, add-ons and zones in Clever Cloud. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clever Cloud).

- Server URL: https://clever-cloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clever-cloud/

## Connect Clever Cloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clever Cloud by UsefulAPI, URL https://clever-cloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clever%20Cloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclever-cloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clever-cloud https://clever-cloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clever-cloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clever Cloud by UsefulAPI' https://clever-cloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clever-cloud --url https://clever-cloud.usefulapi.io/mcp`, then `codex mcp login clever-cloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clever Cloud by UsefulAPI, URL https://clever-cloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clever Cloud by UsefulAPI, URL https://clever-cloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clever-cloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clever Cloud personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in the Clever Cloud console under **Users → API tokens**. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our applications are down, and what did the last deployment change?
- List the add-ons we pay for and the applications linked to each one.
- Show the instances running for our production app and their zone.
- Which domain names point at our marketing app, and which one is the favourite?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clever Cloud server only.

## Tools (17)

### Read only (13)

- `clevercloud_get_account`: Get the account. Get the account behind the API token: id, name and billing flags. Email, phone and address are left out. Good first call.
- `clevercloud_list_organisations`: List organisations. List the organisations the account belongs to. Use each id as owner\_id in the other tools.
- `clevercloud_list_applications`: List applications. List the applications of an owner: name, state, zone, branch and deploy status. Environment variables and webhook secrets are redacted.
- `clevercloud_get_application`: Get an application. Get one application: state, zone, branch, commit, vhosts and last deploy. Environment variables and webhook secrets are redacted.
- `clevercloud_list_application_instances`: List application instances. List the running instances of an application: id, state, zone, deployment and start time.
- `clevercloud_list_deployments`: List deployments. List the recent deployments of an application: id, state, date, commit and cause.
- `clevercloud_get_deployment`: Get a deployment. Get one deployment of an application: state, action, author, commit, date and instances.
- `clevercloud_list_domains`: List application domains. List the domain names (vhosts) of an application, with the favourite one.
- `clevercloud_list_addons`: List add-ons. List the add-ons (databases, caches, storage and other managed services) of an owner: id, name, provider, plan and zone.
- `clevercloud_get_addon`: Get an add-on. Get one add-on: provider, plan, zone and status. Single sign-on data and environment variables are not returned.
- `clevercloud_list_addon_applications`: List applications linked to an add-on. List the applications linked to an add-on: which apps use this database or service.
- `clevercloud_list_zones`: List zones. List the Clever Cloud zones (hosting regions) an owner can deploy in.
- `clevercloud_list_instance_types`: List instance types. List the instance types (runtimes and sizes) that can be deployed, with their prices and limits.

### Your UsefulAPI plan (4)

- `clevercloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clevercloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clever Cloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clevercloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clever Cloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clevercloud_cancel_subscription`: Cancel the paid plan. Cancel every paid Clever Cloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clevercloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clever Cloud in Claude or ChatGPT?

Check application state and recent deployments. Check running instances and domain names. Map add-ons to the applications that use them. Plan zones and instance sizes. Check the account and its organisations. See [what you can do](https://usefulapi.io/clever-cloud/#uses) for the details.

### Is this an official Clever Cloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clever Cloud. The server calls the Clever Cloud API with your own Clever Cloud access, so it sees only the data that your account can see.

### How do I connect Clever Cloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clever Cloud by UsefulAPI** and the URL `https://clever-cloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Clever Cloud personal API token**. Then turn on **Clever Cloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clever-cloud https://clever-cloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clever-cloud/#connect).

### How do I connect Clever Cloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clever Cloud by UsefulAPI** and the URL `https://clever-cloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Clever Cloud personal API token**. Then install **Clever Cloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clever Cloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Clever Cloud personal API token**. See [Before you connect](https://usefulapi.io/clever-cloud/#setup) for where to find it.

### Do I put my Clever Cloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Clever Cloud personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clever Cloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clever Cloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Clever Cloud.

### Can the AI change my Clever Cloud data?

All 13 Clever Cloud tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clevercloud_usage_status` is free). They do not change the limits of the Clever Cloud API, which still apply. Each subscription covers this Clever Cloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clevercloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clevercloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clevercloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clever Cloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clevercloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clever Cloud MCP server page](https://usefulapi.io/clever-cloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
