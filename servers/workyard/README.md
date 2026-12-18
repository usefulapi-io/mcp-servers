# Workyard MCP server

> Read Workyard employees, projects, time cards and geofences; approve time cards and add notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Workyard).

- Server URL: https://workyard.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/workyard/

## Connect Workyard to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Workyard by UsefulAPI, URL https://workyard.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Workyard%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fworkyard.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http workyard https://workyard.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install workyard@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Workyard by UsefulAPI' https://workyard.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add workyard --url https://workyard.usefulapi.io/mcp`, then `codex mcp login workyard`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Workyard by UsefulAPI, URL https://workyard.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Workyard by UsefulAPI, URL https://workyard.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://workyard.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workyard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Workyard (web or desktop app) go to **Integrations → API Token → Generate API Token** (account Admin; API access needs the Autopilot plan). The Organization ID is only needed if your token sees several organizations. Your token is used only to call the Workyard API on your behalf; it is never shown to anyone.

## Example requests

- Which employees are clocked in right now?
- Show all submitted time cards from last week that are not approved yet.
- List my active projects and the geofences they use.
- Approve time card 12345 and add the note 'checked with the foreman'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per organization, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per organization, 100,000 tool calls / month
- Max: $95/mo · $950/yr per organization, 1,000,000 tool calls / month

Each paid plan covers this Workyard server only.

## Tools (16)

### Read only (10)

- `workyard_get_organization`: Get Workyard organization. The organization this connection uses (id, name, settings such as timezone) from GET /orgs/{org\_id}.
- `workyard_list_employees`: List Workyard employees. List employees of the organization (employee\_id, profile\_id, name, title, role, status, contact data). Filter by status (active, removed, saas\_disabled, expired; comma list), email, role name or free-text search. Paged: use next\_page.
- `workyard_list_projects`: List Workyard projects. List projects (id, name, identifier, customer, locations). Optionally filter by name or archived state. Paged: use next\_page.
- `workyard_get_project`: Get Workyard project. One project by id (workyard\_list\_projects gives the ids).
- `workyard_list_time_cards`: List Workyard time cards. List time cards (id, employee\_id, start\_dt\_unix, end\_dt\_unix, status, approver, totals). Workyard returns only status=working when no status is given, so pass status (for example submitted,approved) for finished work. Filter by employee and by start time (unix seconds, interpreted in the organization timezone). Paged: use next\_page; the reply also carries time\_summary.
- `workyard_get_time_card`: Get Workyard time card. One time card by id, with its details (workyard\_list\_time\_cards gives the ids).
- `workyard_list_time_card_activity_segments`: List Workyard time card activity segments. The activity segments of one time card (where and on which project the employee worked, segment by segment). Not paged.
- `workyard_list_geofences`: List Workyard geofences (work sites). List geofences / work sites (id, name, place, enabled, radius). Filter by name, enabled state or project. Paged: use next\_page.
- `workyard_list_active_geofences`: List active Workyard geofences. All active geofences with limited data (Workyard: GET active\_geofences). It does not say who is clocked in; use workyard\_list\_time\_cards with status working for that.
- `workyard_list_geofence_projects`: List projects of a Workyard geofence. The projects attached to one geofence (work site). Paged: use next\_page.

### Changes data (2)

- `workyard_approve_time_card`: Approve a Workyard time card. WRITE: approve ONE time card (PATCH .../time\_cards/{id}/approve). Approval feeds payroll in Workyard and may not be undoable through the API: only call it when the user asked to approve this exact time card.
- `workyard_add_time_card_note`: Add a note to a Workyard time card. WRITE: add a text note to one time card (POST .../time\_cards/{id}/notes). Adds a new note on every call; it does not edit or delete existing notes.

### Your UsefulAPI plan (4)

- `workyard_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `workyard_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Workyard tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `workyard_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Workyard (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `workyard_cancel_subscription`: Cancel the paid plan. Cancel every paid Workyard subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run workyard\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Workyard in Claude or ChatGPT?

Check who is clocked in. Review submitted time cards. Find projects and work sites. Approve a reviewed time card. Add context to a time card. See [what you can do](https://usefulapi.io/workyard/#uses) for the details.

### Is this an official Workyard product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Workyard. The server calls the Workyard API with your own Workyard access, so it sees only the data that your account can see.

### How do I connect Workyard to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Workyard by UsefulAPI** and the URL `https://workyard.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Workyard API token**. Then turn on **Workyard by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http workyard https://workyard.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/workyard/#connect).

### How do I connect Workyard to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Workyard by UsefulAPI** and the URL `https://workyard.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Workyard API token**. Then install **Workyard by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Workyard MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Workyard API token**. See [Before you connect](https://usefulapi.io/workyard/#setup) for where to find it.

### Do I put my Workyard key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Workyard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Workyard credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Workyard API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Workyard.

### Can the AI change my Workyard data?

Yes, if you approve it. 2 of the 12 Workyard tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`workyard_usage_status` is free). They do not change the limits of the Workyard API, which still apply. Each subscription covers this Workyard server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `workyard_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `workyard_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `workyard_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Workyard tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `workyard_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Workyard MCP server page](https://usefulapi.io/workyard/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
