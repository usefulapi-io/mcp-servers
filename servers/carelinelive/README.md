# CareLineLive MCP server

> Read carers, teams, leave and visit rounds; update carer payroll codes in CareLineLive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CareLineLive).

- Server URL: https://carelinelive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/carelinelive/

## Connect CareLineLive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CareLineLive by UsefulAPI, URL https://carelinelive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CareLineLive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcarelinelive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http carelinelive https://carelinelive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install carelinelive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CareLineLive by UsefulAPI' https://carelinelive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add carelinelive --url https://carelinelive.usefulapi.io/mcp`, then `codex mcp login carelinelive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CareLineLive by UsefulAPI, URL https://carelinelive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CareLineLive by UsefulAPI, URL https://carelinelive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://carelinelive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment address** and **Personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The address is the part before **.carelinelive.app** in your CareLineLive web address. Create the token in CareLineLive under **Accounts → API tokens → Add personal access token**. The API must be enabled for your environment: ask CareLineLive support if it is not. The token gets your user's permissions. It is shown only once, so copy it before you close the page. Your details are used only to call your own environment and are never shown to anyone.

## Example requests

- Which carers are on leave next week?
- Show me the carers whose payroll number starts with 1042, and their teams.
- List the clients in our East team, page by page.
- Set the cost centre code for carer 12345 to CC-NORTH.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CareLineLive server only.

## Tools (18)

### Read only (13)

- `carelinelive_list_carers`: List carers. List carers (care workers) in the CareLineLive environment, with their contract, team and employment fields. Filters are partial matches; not\_on\_leave excludes carers on leave in a period.
- `carelinelive_get_carer`: Get carer. Show one carer by id, with optional related resources.
- `carelinelive_list_clients`: List clients. List clients (people receiving care) with their details and status.
- `carelinelive_get_client`: Get client. Show one client by id, with optional related resources.
- `carelinelive_list_users`: List users. List office users (accounts that sign in to CareLineLive).
- `carelinelive_get_user`: Get user. Show one office user by id.
- `carelinelive_list_teams`: List teams. List the teams (branches or groups of carers and clients) in the environment.
- `carelinelive_list_visit_rounds`: List visit rounds. List visit rounds (planned visit runs for carers).
- `carelinelive_list_leaves`: List leave. List carer leave records (holiday and other absences).
- `carelinelive_list_incidents`: List incidents. List recorded incidents (care events that need follow-up).
- `carelinelive_list_public_holidays`: List public holidays. List the public holidays set up for the environment.
- `carelinelive_list_work_patterns`: List work patterns. List the work patterns (standard weekly hours) used to plan carer contracts.
- `carelinelive_list_permissions`: List permissions. List the permissions in the environment, so you can see what the access token can read.

### Changes data (1)

- `carelinelive_update_carer`: Update carer payroll details. Change a carer's payroll number, payroll department code or cost centre code. Only the fields you send change; sending the same values again has no further effect. Other carer fields are not changed by this tool.

### Your UsefulAPI plan (4)

- `carelinelive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `carelinelive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CareLineLive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `carelinelive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CareLineLive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `carelinelive_cancel_subscription`: Cancel the paid plan. Cancel every paid CareLineLive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run carelinelive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CareLineLive in Claude or ChatGPT?

Find carers on leave in a period. Look up a carer by payroll number. Review visit rounds and work patterns. Check office users and token permissions. Update payroll and cost centre codes. See [what you can do](https://usefulapi.io/carelinelive/#uses) for the details.

### Is this an official CareLineLive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CareLineLive. The server calls the CareLineLive API with your own CareLineLive access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect CareLineLive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CareLineLive by UsefulAPI** and the URL `https://carelinelive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Environment address** and **Personal access token**. Then turn on **CareLineLive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http carelinelive https://carelinelive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/carelinelive/#connect).

### How do I connect CareLineLive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CareLineLive by UsefulAPI** and the URL `https://carelinelive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Environment address** and **Personal access token**. Then install **CareLineLive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CareLineLive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Environment address** and **Personal access token**. See [Before you connect](https://usefulapi.io/carelinelive/#setup) for where to find them.

### Do I put my CareLineLive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Environment address** and **Personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CareLineLive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CareLineLive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CareLineLive.

### Can the AI change my CareLineLive data?

Yes, if you approve it. 1 of the 14 CareLineLive tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`carelinelive_usage_status` is free). They do not change the limits of the CareLineLive API, which still apply. Each subscription covers this CareLineLive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `carelinelive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `carelinelive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `carelinelive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CareLineLive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `carelinelive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CareLineLive MCP server page](https://usefulapi.io/carelinelive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
