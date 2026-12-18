# Persona MCP server

> Read Persona inquiries, accounts, verifications and reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Persona).

- Server URL: https://persona.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/persona/

## Connect Persona to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Persona by UsefulAPI, URL https://persona.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Persona%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpersona.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http persona https://persona.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install persona@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Persona by UsefulAPI' https://persona.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add persona --url https://persona.usefulapi.io/mcp`, then `codex mcp login persona`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Persona by UsefulAPI, URL https://persona.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Persona by UsefulAPI, URL https://persona.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://persona.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Persona API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Persona → **Settings → API**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many identity verification inquiries are pending review this week?
- Show failed verification inquiries created this week and their check results.
- Which cases are still open for manual review?
- Tag the account with reference ID cust-1042 as 'vip'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Persona server only.

## Tools (18)

### Read only (13)

- `persona_list_inquiries`: List inquiries. List identity-verification inquiries (an end-user's KYC verification session). Optionally filter by status, account\_id, reference\_id, inquiry\_template\_id, and a created-at date range, and paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — objects contain PII.
- `persona_get_inquiry`: Get inquiry. Get a single identity-verification inquiry by id, including its status, template, and relationships (verifications, account). Returns JSON:API { data } containing PII.
- `persona_list_accounts`: List accounts. List accounts (a persistent identity record for an end user, linking their inquiries/verifications over time). Optionally filter by reference\_id and paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — objects contain PII.
- `persona_get_account`: Get account. Get a single account by id — the persistent identity record for an end user. Returns JSON:API { data } containing PII.
- `persona_get_verification`: Get verification. Get a single verification by id — one identity check within an inquiry (e.g. government-id, selfie, database, document). Returns JSON:API { data } with check results and PII.
- `persona_list_reports`: List reports. List reports (screening/monitoring results such as watchlist, adverse-media, or business lookups). Paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — objects may contain PII.
- `persona_get_report`: Get report. Get a single report by id — a screening/monitoring result (e.g. watchlist, adverse-media, business lookup). Returns JSON:API { data } containing PII.
- `persona_list_cases`: List cases. List cases (manual-review workflow items grouping inquiries/reports for an analyst to adjudicate). Optionally filter by status, case\_template\_id, account\_id, reference\_id, inquiry\_id, report\_id, and paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — objects contain PII.
- `persona_get_case`: Get case. Get a single case by id — a manual-review workflow item. Returns JSON:API { data } containing PII.
- `persona_list_transactions`: List transactions. List transactions (records submitted for transaction fraud/monitoring analysis). Optionally filter by reference\_id and transaction\_type\_id, and paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — objects may contain PII.
- `persona_get_transaction`: Get transaction. Get a single transaction by id — a record submitted for transaction fraud/monitoring analysis. Returns JSON:API { data } containing PII.
- `persona_list_events`: List events. List audit-trail events (an immutable log of actions across your Persona account — inquiry/account/case state changes, etc.). Paginate via the JSON:API links.next cursor (page\_after) / links.prev (page\_before). Returns JSON:API { data:\[...\], links } — payloads may reference PII.
- `persona_get_event`: Get event. Get a single audit-trail event by id, including its name and payload. Returns JSON:API { data } — payloads may reference PII.

### Changes data (1)

- `persona_add_account_tag`: Add account tag. WRITE: adds a tag to an account (mutates state). Tags label/segment accounts for review and automation. Sends JSON body { meta: { "tag-name": \<tag\_name\> } }.

### Your UsefulAPI plan (4)

- `persona_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `persona_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Persona tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `persona_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Persona (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `persona_cancel_subscription`: Cancel the paid plan. Cancel every paid Persona subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run persona\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Persona in Claude or ChatGPT?

Find inquiries by status, account or reference. Check the verifications behind one inquiry. List open cases waiting for manual review. Review screening reports and transactions. Tag an account for review. See [what you can do](https://usefulapi.io/persona/#uses) for the details.

### Is this an official Persona product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Persona. The server calls the Persona API with your own Persona access, so it sees only the data that your account can see.

### How do I connect Persona to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Persona by UsefulAPI** and the URL `https://persona.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Persona API key**. Then turn on **Persona by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http persona https://persona.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/persona/#connect).

### How do I connect Persona to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Persona by UsefulAPI** and the URL `https://persona.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Persona API key**. Then install **Persona by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Persona MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Persona API key**. See [Before you connect](https://usefulapi.io/persona/#setup) for where to find it.

### Do I put my Persona key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Persona API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Persona credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Persona API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Persona.

### Can the AI change my Persona data?

Yes, if you approve it. 1 of the 14 Persona tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`persona_usage_status` is free). They do not change the limits of the Persona API, which still apply. Each subscription covers this Persona server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `persona_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `persona_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `persona_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Persona tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `persona_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Persona MCP server page](https://usefulapi.io/persona/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
