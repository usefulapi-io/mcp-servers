# Instatus MCP server

> Manage status pages: components, incidents and maintenances; set live component status. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Instatus).

- Server URL: https://instatus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/instatus/

## Connect Instatus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Instatus by UsefulAPI, URL https://instatus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Instatus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finstatus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http instatus https://instatus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install instatus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Instatus by UsefulAPI' https://instatus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add instatus --url https://instatus.usefulapi.io/mcp`, then `codex mcp login instatus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Instatus by UsefulAPI, URL https://instatus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Instatus by UsefulAPI, URL https://instatus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://instatus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Instatus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Instatus → **User settings → Developer → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What is the current status of each component on my status page?
- Show the latest incidents on my status page and when each began.
- Which maintenance windows are scheduled for my status page?
- Show the current status and details of my website component.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Instatus server only.

## Tools (18)

### Read only (7)

- `instatus_list_pages`: List pages. List all status pages on the account — each page's id, subdomain, name, status, url, custom domain, and timestamps. The page id is what every other tool takes as `page_id`.
- `instatus_list_components`: List components. List a status page's components — id, name, description, status, order, showUptime, grouped, archived. The component ids are what you set impact on.
- `instatus_get_component`: Get component. Get a single component by id — its full state (name, description, status, order, showUptime, grouped, archived).
- `instatus_list_incidents`: List incidents. List a status page's incidents, most recent first — optionally filtered by status. Each incident: id, name, status, impact, affected components, updates, timestamps.
- `instatus_get_incident`: Get incident. Get a single incident by id — its full state including its update timeline and affected components.
- `instatus_list_maintenances`: List maintenances. List a status page's scheduled maintenances, most recent first — id, name, status, affected components, start/end, updates.
- `instatus_get_maintenance`: Get maintenance. Get a single scheduled maintenance by id — its full state including its update timeline and affected components.

### Changes data (7)

- `instatus_update_component`: Update component. UPDATES a component by id — this MODIFIES live status-page data. The key way to set a component's operational status (OPERATIONAL, UNDERMAINTENANCE, DEGRADEDPERFORMANCE, PARTIALOUTAGE, MAJOROUTAGE). Send only the fields you want to change. Instatus: PUT /v2/{page\_id}/components/{component\_id}. Returns the updated component.
- `instatus_create_incident`: Create incident. CREATES a new incident — this MODIFIES live status-page data and can notify subscribers. Provide `name` (required); optionally set the initial `message`, affected `components`, per-component impact via `statuses`, `status`, `started`, `notify`, and `shouldPublish`. Instatus: POST /v1/{page\_id}/incidents. Returns the created incident.
- `instatus_update_incident`: Update incident. UPDATES an existing incident by id — this MODIFIES live status-page data and can notify subscribers (e.g. move it to MONITORING or RESOLVED). Send only the fields you want to change. Instatus: PUT /v1/{page\_id}/incidents/{incident\_id}. Returns the updated incident.
- `instatus_delete_incident`: Delete incident. PERMANENTLY DELETES an incident by id — this MODIFIES live status-page data and cannot be undone.
- `instatus_create_maintenance`: Create maintenance. CREATES a new scheduled maintenance — this MODIFIES live status-page data and can notify subscribers. Provide `name` (required); optionally set `message`, affected `components`, per-component impact via `statuses`, `status`, `start`/`end`, `duration`, and `notify`. Instatus: POST /v1/{page\_id}/maintenances. Returns the created maintenance.
- `instatus_update_maintenance`: Update maintenance. UPDATES an existing scheduled maintenance by id — this MODIFIES live status-page data and can notify subscribers. Send only the fields you want to change. Instatus: PUT /v1/{page\_id}/maintenances/{maintenance\_id}. Returns the updated maintenance.
- `instatus_delete_maintenance`: Delete maintenance. PERMANENTLY DELETES a scheduled maintenance by id — this MODIFIES live status-page data and cannot be undone.

### Your UsefulAPI plan (4)

- `instatus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `instatus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Instatus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `instatus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Instatus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `instatus_cancel_subscription`: Cancel the paid plan. Cancel every paid Instatus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run instatus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Instatus in Claude or ChatGPT?

Check the status of each component on a status page. Review recent incidents and their update timeline. Check scheduled maintenances on a status page. Open an incident and set component status. Update or resolve an incident, or schedule maintenance. See [what you can do](https://usefulapi.io/instatus/#uses) for the details.

### Is this an official Instatus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Instatus. The server calls the Instatus API with your own Instatus access, so it sees only the data that your account can see.

### How do I connect Instatus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Instatus by UsefulAPI** and the URL `https://instatus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Instatus API key**. Then turn on **Instatus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http instatus https://instatus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/instatus/#connect).

### How do I connect Instatus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Instatus by UsefulAPI** and the URL `https://instatus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Instatus API key**. Then install **Instatus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Instatus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Instatus API key**. See [Before you connect](https://usefulapi.io/instatus/#setup) for where to find it.

### Do I put my Instatus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Instatus API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Instatus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Instatus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Instatus.

### Can the AI change my Instatus data?

Yes, if you approve it. 7 of the 14 Instatus tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`instatus_usage_status` is free). They do not change the limits of the Instatus API, which still apply. Each subscription covers this Instatus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `instatus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `instatus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `instatus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Instatus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `instatus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Instatus MCP server page](https://usefulapi.io/instatus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
