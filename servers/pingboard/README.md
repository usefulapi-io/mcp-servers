# Pingboard MCP server

> Read users, groups, out-of-office statuses and custom profile fields in Pingboard. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pingboard).

- Server URL: https://pingboard.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pingboard/

## Connect Pingboard to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pingboard by UsefulAPI, URL https://pingboard.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pingboard%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpingboard.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pingboard https://pingboard.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pingboard@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pingboard by UsefulAPI' https://pingboard.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pingboard --url https://pingboard.usefulapi.io/mcp`, then `codex mcp login pingboard`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pingboard by UsefulAPI, URL https://pingboard.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pingboard by UsefulAPI, URL https://pingboard.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pingboard.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Service account client ID** and **Service account client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Pingboard admin creates the service account on the Service Accounts page and gives you its client ID and secret. Choose the role with care: a company admin account can read private data about every user, while a regular user account reads only the data shared with all users. The client secret is stored **encrypted** in this connection's authorization grant and used only to request access tokens. It is never shown to anyone, and the client ID is hashed into a private account id for usage metering.

## Example requests

- Who reports to Alex Morgan, and which groups are they in?
- List the people in the Engineering group with their job titles.
- Which users are out of office this week?
- Show the custom profile fields the company uses.
- Find everyone whose profile mentions Kubernetes.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pingboard server only.

## Tools (15)

### Read only (11)

- `pingboard_get_company`: Get the company. Get the company the service account belongs to (name, subdomain, terminology).
- `pingboard_list_users`: List users. List users (name, email, phone, job title, start date, reports-to id, group ids, custom fields). API: GET /users. Filters match exactly.
- `pingboard_get_user`: Get a user. Get one user by id, with groups, custom fields and linked accounts.
- `pingboard_search_users`: Search users. Search users by a free-text query (name, job title, skills, interests).
- `pingboard_list_groups`: List groups. List groups (teams, departments and other groups): name, description, type, member count.
- `pingboard_get_group`: Get a group. Get one group by id, with its member user ids.
- `pingboard_search_groups`: Search groups. Search groups by a free-text query.
- `pingboard_list_statuses`: List statuses. List status entries (out-of-office and other status messages) with their time period.
- `pingboard_get_status`: Get a status. Get one status entry by id.
- `pingboard_list_status_types`: List status types. List the status types a company can use (name, slug, colour, availability).
- `pingboard_list_custom_fields`: List custom fields. List the custom profile fields of the company (name, field type, valid values, visibility).

### Your UsefulAPI plan (4)

- `pingboard_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pingboard_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pingboard tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pingboard_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pingboard (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pingboard_cancel_subscription`: Cancel the paid plan. Cancel every paid Pingboard subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pingboard\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pingboard in Claude or ChatGPT?

Find who reports to a person and their groups. Search the directory by job title or skill. List the members of a team or department. Check who is out of office this week. Review the custom profile fields. See [what you can do](https://usefulapi.io/pingboard/#uses) for the details.

### Is this an official Pingboard product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pingboard. The server calls the Pingboard API with your own Pingboard access, so it sees only the data that your account can see.

### How do I connect Pingboard to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pingboard by UsefulAPI** and the URL `https://pingboard.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Service account client ID** and **Service account client secret**. Then turn on **Pingboard by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pingboard https://pingboard.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pingboard/#connect).

### How do I connect Pingboard to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pingboard by UsefulAPI** and the URL `https://pingboard.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Service account client ID** and **Service account client secret**. Then install **Pingboard by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pingboard MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Service account client ID** and **Service account client secret**. See [Before you connect](https://usefulapi.io/pingboard/#setup) for where to find them.

### Do I put my Pingboard key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Service account client ID** and **Service account client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pingboard credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pingboard API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pingboard.

### Can the AI change my Pingboard data?

All 11 Pingboard tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pingboard_usage_status` is free). They do not change the limits of the Pingboard API, which still apply. Each subscription covers this Pingboard server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pingboard_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pingboard_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pingboard_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pingboard tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pingboard_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pingboard MCP server page](https://usefulapi.io/pingboard/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
