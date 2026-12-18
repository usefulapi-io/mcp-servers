# Sorry MCP server

> Read status pages and incidents; make confirmed public changes and manage individual subscribers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sorry).

- Server URL: https://sorry-app.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sorry-app/

## Connect Sorry to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sorry by UsefulAPI, URL https://sorry-app.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sorry%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsorry-app.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sorry-app https://sorry-app.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sorry-app@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sorry by UsefulAPI' https://sorry-app.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sorry-app --url https://sorry-app.usefulapi.io/mcp`, then `codex mcp login sorry-app`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sorry by UsefulAPI, URL https://sorry-app.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sorry by UsefulAPI, URL https://sorry-app.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sorry-app.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sorry API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a user-specific token at app.sorryapp.com → My Account → API Tokens. The token is encrypted for authorized API calls. Requested status records and subscriber contact details reach your selected AI client/LLM provider; webhook URLs and credentials are redacted. Status writes are public even with publish=false; publish=true additionally requests subscriber/integration broadcasts and SMS charges may apply. Explicit confirmation is required. No operation is automatically replayed: check Sorry after an uncertain write. Revoke the token in Sorry to stop access; disconnect UsefulAPI to stop this connection. Usage and billing are tied to this token: rotating it creates a new UsefulAPI identity. Cancel the old UsefulAPI plan before rotation or contact support to arrange a transfer. Vendor subscriptions, quotas and charges remain separate.

## Example requests

- Show the open incident notices for our status page.
- Review the latest public updates for incident 77.
- Find maintenance scheduled for our database components.
- Draft the text for an incident, then ask me before creating its public notice.

## Pricing

- Free: $0 per connected Sorry API token, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected Sorry API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected Sorry API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected Sorry API token, 1,000,000 tool calls / month

Each paid plan covers this Sorry server only.

## Tools (25)

### Read only (13)

- `sorryapp_list_pages`: List status pages. List the status pages the API token's user can access: id, name, state (operational/degraded/...), timezone, locale, support contacts, notification channels. The id is the page\_id every other tool takes.
- `sorryapp_get_page`: Get status page. Get one status page, optionally with related resources embedded (brand, components, custom\_domain, notices, notices.updates, theme).
- `sorryapp_list_components`: List components. List a status page's components (the parts of your service shown on the page): id, name, description, state (operational/degraded/partially-degraded), position, parent\_id.
- `sorryapp_get_component`: Get component. Get one component of a status page.
- `sorryapp_list_notices`: List notices. List a status page's notices (incidents = type unplanned, maintenance = type planned): id, type, state, timeline\_state, subject, synopsis, began/ended times, public link. Optional filters and embedded updates/components.
- `sorryapp_get_notice`: Get notice. Get one notice (incident or maintenance) with its state, times and public link.
- `sorryapp_list_notice_updates`: List notice updates. List the updates (timeline comments) of one notice: id, content, should\_publish, public link, times.
- `sorryapp_get_notice_update`: Get notice update. Get one update of a notice.
- `sorryapp_list_notice_templates`: List notice templates. List the page's notice templates (reusable subject + opening comment for new incidents or maintenance): id, name, subject, initial\_comment, optional component\_id. Returns the vendor-default template page; paging controls are withheld pending a verified request contract.
- `sorryapp_list_update_templates`: List update templates. List the page's update templates (reusable text for one notice update): id, name, content, optional component\_id. Returns the vendor-default template page; paging controls are withheld pending a verified request contract.
- `sorryapp_list_subscribers`: List subscribers. List a status page's subscribers (people and channels notified of notices): id, email, phone number, name, company, tags, created time. Webhook URLs of Slack/Teams subscribers are redacted. Contains personal data.
- `sorryapp_get_subscriber`: Get subscriber. Get one subscriber of a status page (personal data; webhook URLs redacted).
- `sorryapp_list_timezones`: List timezones. List the timezone names Sorry accepts for a status page (name and GMT offset label).

### Changes data (8)

- `sorryapp_create_component`: Create component. WRITE: add a component to a status page. It appears on the PUBLIC status page immediately, as operational.
- `sorryapp_update_component`: Update component. WRITE: rename a component or change its description on the PUBLIC status page (overwrites the previous value). It cannot change the component's state: state follows open notices (use the notice tools).
- `sorryapp_create_incident`: Create incident notice. WRITE: open an incident (an unplanned notice) on the status page. These changes are PUBLIC on the status page, including publish=false. publish=true additionally requests delivery to subscribers and integrations (email, SMS, Slack, Teams, X); vendor SMS/notification charges may apply. Confirm the content and audience first. It marks the listed components degraded on the PUBLIC page. Starts in the investigating state. Sorry: POST /v1/pages/{page\_id}/notices with type=unplanned.
- `sorryapp_create_maintenance`: Create maintenance notice. WRITE: schedule maintenance (a planned notice) on the status page. These changes are PUBLIC on the status page, including publish=false. publish=true additionally requests delivery to subscribers and integrations (email, SMS, Slack, Teams, X); vendor SMS/notification charges may apply. Confirm the content and audience first. Sorry: POST /v1/pages/{page\_id}/notices with type=planned.
- `sorryapp_update_notice`: Update notice. WRITE: change a notice: its subject, state (for example resolved), affected components, schedule, and/or add a comment (an update) to its timeline. These changes are PUBLIC on the status page, including publish=false. publish=true additionally requests delivery to subscribers and integrations (email, SMS, Slack, Teams, X); vendor SMS/notification charges may apply. Confirm the content and audience first. Fields you pass overwrite the previous values.
- `sorryapp_create_notice_update`: Add notice update. WRITE: add one update (a comment) to a notice's timeline. It is PUBLIC on the status page, and Sorry's docs say a new update is also published to the page's configured integrations (email, SMS, Slack, Teams, X). The docs list no switch to suppress that on this endpoint, so confirm\_publish=true is required; this endpoint has no exposed suppression switch.
- `sorryapp_edit_notice_update`: Edit notice update. WRITE: rewrite the text of an existing notice update on the PUBLIC status page (overwrites the previous text; the old text is not kept).
- `sorryapp_create_subscriber`: Add one subscriber. WRITE: add ONE subscriber (an email address and/or a phone number) to a status page. From then on that person is emailed/texted about notices published on the page, and Sorry may send them a confirmation. Add only people who asked to be notified. No bulk import.

### Your UsefulAPI plan (4)

- `sorryapp_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sorryapp_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sorry tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sorryapp_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sorry (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sorryapp_cancel_subscription`: Cancel the paid plan. Cancel every paid Sorry subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sorryapp\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sorry in Claude or ChatGPT?

Review current incidents. Check service components. Publish an approved incident. Schedule agreed maintenance. Resolve an incident with an agreed update. See [what you can do](https://usefulapi.io/sorry-app/#uses) for the details.

### Is this an official Sorry product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sorry. The server calls the Sorry API with your own Sorry access, so it sees only the data that your account can see.

### How do I connect Sorry to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sorry by UsefulAPI** and the URL `https://sorry-app.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sorry API token**. Then turn on **Sorry by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sorry-app https://sorry-app.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sorry-app/#connect).

### How do I connect Sorry to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sorry by UsefulAPI** and the URL `https://sorry-app.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sorry API token**. Then install **Sorry by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sorry MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sorry API token**. See [Before you connect](https://usefulapi.io/sorry-app/#setup) for where to find it.

### Do I put my Sorry key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sorry API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sorry credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sorry API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sorry.

### Can the AI change my Sorry data?

Yes, if you approve it. 8 of the 21 Sorry tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sorryapp_usage_status` is free). They do not change the limits of the Sorry API, which still apply. Each subscription covers this Sorry server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sorryapp_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sorryapp_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sorryapp_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sorry tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sorryapp_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sorry MCP server page](https://usefulapi.io/sorry-app/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
