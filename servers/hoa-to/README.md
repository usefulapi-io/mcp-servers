# HOA.to MCP server

> Read units, owners, charges and requests, and record payments and violations in HOA.to. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by HOA.to).

- Server URL: https://hoa-to.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hoa-to/

## Connect HOA.to to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name HOA.to by UsefulAPI, URL https://hoa-to.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=HOA.to%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhoa-to.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hoa-to https://hoa-to.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hoa-to@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'HOA.to by UsefulAPI' https://hoa-to.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hoa-to --url https://hoa-to.usefulapi.io/mcp`, then `codex mcp login hoa-to`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name HOA.to by UsefulAPI, URL https://hoa-to.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name HOA.to by UsefulAPI, URL https://hoa-to.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hoa-to.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HOA.to API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in HOA.to under **Integrations → API keys**. Each key works for one community. A **hoa_test_** key uses sandbox data, so you can try writes safely. The key is used only to call the HOA.to API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which owners in our community have unpaid balances, and how much do they owe?
- List the open maintenance requests for the common areas and their status.
- Show me the upcoming board meetings and the agenda for each.
- Record the check payment from unit 204 for the November assessment.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this HOA.to server only.

## Tools (28)

### Read only (14)

- `hoato_ping`: Check the API key. Show the association this key belongs to, whether it is a live or test key, and its scopes. Write tools need write: true. Call this first. Uses GET /ping.
- `hoato_list_units`: List units. List every unit in the association, ordered by unit number. Uses GET /units.
- `hoato_get_unit`: Get a unit. Fetch one unit by id, with its current owners and residents. Uses GET /units/{id}.
- `hoato_list_owners`: List owners and residents. List owners and residents, optionally for one unit. Past owners appear only when includeEnded is true. Uses GET /owners.
- `hoato_list_requests`: List maintenance and ARC requests. List maintenance and architectural review (ARC) requests. Filter by kind, status, unit or open (not finished). This list pages by limit only; it has no cursor. Uses GET /requests.
- `hoato_get_request`: Get a request. Fetch one maintenance or ARC request by id. Uses GET /requests/{id}.
- `hoato_list_charges`: List charges. List assessments and other charges. status "open" covers OPEN and PARTIAL charges. Uses GET /charges.
- `hoato_list_payments`: List payments. List payments recorded for the association, newest first. Uses GET /payments.
- `hoato_get_ledger`: Get a unit ledger. Get every charge and payment for one unit as a dated ledger with a running balance and the outstanding total. Charges are debits, payments are credits. Uses GET /ledger/{unit}.
- `hoato_list_violations`: List violations. List open and past violations, newest first. Uses GET /violations.
- `hoato_list_documents`: List documents. List published association documents, optionally in one category. Uses GET /documents.
- `hoato_list_meetings`: List meetings and minutes. List board, annual, special and committee meetings with their minutes. upcoming true returns future meetings, oldest first. Uses GET /meetings.
- `hoato_get_meeting`: Get a meeting. Fetch one meeting by id, with its agenda and minutes. Uses GET /meetings/{id}.
- `hoato_list_announcements`: List announcements. List published announcements to owners, newest first. Uses GET /announcements.

### Changes data (10)

- `hoato_create_unit`: Create a unit. Add a unit to the association. unitNumber must be unique; a duplicate returns 409. Needs a write key. Uses POST /units.
- `hoato_update_unit`: Update a unit. Change the fields you send on one unit. Omitted fields stay as they are. Needs a write key. Uses PATCH /units/{id}.
- `hoato_add_owner`: Attach an owner or resident. Attach an owner, co-owner, tenant, occupant or property manager to a unit, matched by email. Needs a write key. Uses POST /owners.
- `hoato_update_owner`: Update or end an ownership. Change the relation, primary flag or notes of one ownership, or end it with endDate and endReason. Ending an ownership removes it from current owners. Needs a write key. Uses PATCH /owners/{id}.
- `hoato_create_request`: Create a request. Open a maintenance request, or an ARC request (which needs unit and description). Defaults: NEW for maintenance, SUBMITTED for ARC. Needs a write key. Uses POST /requests.
- `hoato_update_request`: Update a request. Change the fields you send on one request, such as status, priority, schedule, cost or decision note. Omitted fields stay as they are. Needs a write key. Uses PATCH /requests/{id}.
- `hoato_record_payment`: Record a payment. Record a payment that was already collected elsewhere, for example by check or bank transfer. It applies to the unit's open charges, oldest first. It does NOT charge a card or move money. Needs a write key. Uses POST /payments.
- `hoato_file_violation`: File a violation. Record a violation against a unit, with photo URLs. It records the violation only: it sends no notice and sets no fine. A person decides the next step in HOA.to. Needs a write key. Uses POST /violations.
- `hoato_publish_document`: Publish a document. Publish a document that is already hosted at a URL, and set who can see it with visibility. Owners with that access can see it at once. Needs a write key. Uses POST /documents.
- `hoato_schedule_meeting`: Schedule a meeting. Schedule a meeting with an agenda and an optional quorum. Needs a write key. Uses POST /meetings.

### Your UsefulAPI plan (4)

- `hoato_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hoato_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the HOA.to tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hoato_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for HOA.to (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hoato_cancel_subscription`: Cancel the paid plan. Cancel every paid HOA.to subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hoato\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with HOA.to in Claude or ChatGPT?

Check the open balance of a unit. Track maintenance and ARC requests. Record a check or bank payment. File a violation with photos. Publish a document to owners. Review upcoming meetings and their agendas. See [what you can do](https://usefulapi.io/hoa-to/#uses) for the details.

### Is this an official HOA.to product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by HOA.to. The server calls the HOA.to API with your own HOA.to access, so it sees only the data that your account can see.

### How do I connect HOA.to to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **HOA.to by UsefulAPI** and the URL `https://hoa-to.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **HOA.to API key**. Then turn on **HOA.to by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hoa-to https://hoa-to.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hoa-to/#connect).

### How do I connect HOA.to to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **HOA.to by UsefulAPI** and the URL `https://hoa-to.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **HOA.to API key**. Then install **HOA.to by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted HOA.to MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **HOA.to API key**. See [Before you connect](https://usefulapi.io/hoa-to/#setup) for where to find it.

### Do I put my HOA.to key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **HOA.to API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my HOA.to credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the HOA.to API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in HOA.to.

### Can the AI change my HOA.to data?

Yes, if you approve it. 10 of the 24 HOA.to tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hoato_usage_status` is free). They do not change the limits of the HOA.to API, which still apply. Each subscription covers this HOA.to server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hoato_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hoato_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hoato_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a HOA.to tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hoato_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [HOA.to MCP server page](https://usefulapi.io/hoa-to/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
