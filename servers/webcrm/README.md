# webCRM MCP server

> Search persons; read organisations and opportunities; create activities and notes in webCRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by webCRM).

- Server URL: https://webcrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/webcrm/

## Connect webCRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name webCRM by UsefulAPI, URL https://webcrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=webCRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwebcrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http webcrm https://webcrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install webcrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'webCRM by UsefulAPI' https://webcrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add webcrm --url https://webcrm.usefulapi.io/mcp`, then `codex mcp login webcrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name webCRM by UsefulAPI, URL https://webcrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name webCRM by UsefulAPI, URL https://webcrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://webcrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **webCRM application token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in webCRM → **Configuration → Integration → API → REST**. The REST API needs a webCRM Plus or Enterprise subscription. Give the token only the access rights this server needs. It is used only to call the API on your behalf.

## Example requests

- Which open opportunities are at the proposal stage, and who owns each one?
- Find the person named Anna de Vries and show her organisation and recent activities.
- List the support cases opened this week.
- Add a note to activity 4521 that the customer asked for a call on Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this webCRM server only.

## Tools (25)

### Read only (19)

- `webcrm_search_persons`: Search persons. Search persons (contacts) by free text such as a name, e-mail or phone.
- `webcrm_list_persons`: List persons. List persons (contacts), one page at a time. Use webcrm\_search\_persons to find one.
- `webcrm_get_person`: Get person. Get one person (contact) by id.
- `webcrm_list_organisations`: List organisations. List organisations (companies), one page at a time.
- `webcrm_get_organisation`: Get organisation. Get one organisation (company) by id.
- `webcrm_list_opportunities`: List opportunities. List sales opportunities, one page at a time.
- `webcrm_get_opportunity`: Get opportunity. Get one sales opportunity by id.
- `webcrm_list_opportunities_by_pipeline_level`: List opportunities by pipeline level. List opportunities at one pipeline level (use webcrm\_list\_pipelines for the level ids).
- `webcrm_list_activities`: List activities. List activities (tasks, calls and meetings), one page at a time.
- `webcrm_get_activity`: Get activity. Get one activity by id.
- `webcrm_list_activity_notes`: List activity notes. List the notes (history) of one activity.
- `webcrm_list_events`: List events. List events, one page at a time.
- `webcrm_list_meetings`: List meetings. List meetings between two dates, optionally for one user.
- `webcrm_list_support_cases`: List support cases. List support cases, one page at a time.
- `webcrm_get_support_case`: Get support case. Get one support case by id.
- `webcrm_list_users`: List users. List webCRM users (sales and service staff), one page at a time.
- `webcrm_list_pipelines`: List pipelines. List the sales pipelines and their levels.
- `webcrm_list_products`: List products. List products (catalogue items), one page at a time.
- `webcrm_get_field_metadata`: Get field metadata. Describe the fields of one or more entity types, including custom fields.

### Changes data (2)

- `webcrm_create_activity`: Create activity. Create a new activity (task, call or meeting) on a person, organisation or opportunity. POST /Activities. Creates a record: no existing data is changed.
- `webcrm_add_activity_note`: Add activity note. Add a note to an existing activity. POST /Activities/{id}/Notes. Creates a note: no existing note is changed.

### Your UsefulAPI plan (4)

- `webcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `webcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the webCRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `webcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for webCRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `webcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid webCRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run webcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with webCRM in Claude or ChatGPT?

Find a person and their organisation. Review opportunities by pipeline stage. Check support cases and meetings for a week. Log a follow-up call and its notes. See [what you can do](https://usefulapi.io/webcrm/#uses) for the details.

### Is this an official webCRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by webCRM. The server calls the webCRM API with your own webCRM access, so it sees only the data that your account can see.

### How do I connect webCRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **webCRM by UsefulAPI** and the URL `https://webcrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **webCRM application token**. Then turn on **webCRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http webcrm https://webcrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/webcrm/#connect).

### How do I connect webCRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **webCRM by UsefulAPI** and the URL `https://webcrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **webCRM application token**. Then install **webCRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted webCRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **webCRM application token**. See [Before you connect](https://usefulapi.io/webcrm/#setup) for where to find it.

### Do I put my webCRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **webCRM application token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my webCRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the webCRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in webCRM.

### Can the AI change my webCRM data?

Yes, if you approve it. 2 of the 21 webCRM tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`webcrm_usage_status` is free). They do not change the limits of the webCRM API, which still apply. Each subscription covers this webCRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `webcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `webcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `webcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a webCRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `webcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [webCRM MCP server page](https://usefulapi.io/webcrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
