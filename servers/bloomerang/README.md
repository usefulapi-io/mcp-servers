# Bloomerang MCP server

> Search Bloomerang constituents and donations; log interactions, notes and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bloomerang).

- Server URL: https://bloomerang.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bloomerang/

## Connect Bloomerang to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bloomerang by UsefulAPI, URL https://bloomerang.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bloomerang%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbloomerang.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bloomerang https://bloomerang.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bloomerang@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bloomerang by UsefulAPI' https://bloomerang.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bloomerang --url https://bloomerang.usefulapi.io/mcp`, then `codex mcp login bloomerang`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bloomerang by UsefulAPI, URL https://bloomerang.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bloomerang by UsefulAPI, URL https://bloomerang.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bloomerang.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bloomerang private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Bloomerang, click your **User icon → Edit My User** and generate a private API key (only an **Administrator User** can). The key carries that user's full privileges; it is used only to call the Bloomerang API on your behalf and to derive a private account id, and is never shown to anyone.

## Example requests

- Show the 20 most recent donations with their dates and amounts.
- Show me the full giving and contact history for Jane Smith.
- What tasks are due this week and who are they assigned to?
- Log a call with Jane Smith today saying she wants to renew her pledge.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bloomerang server only.

## Tools (24)

### Read only (15)

- `bloomerang_get_current_user`: Get the current user. Fetch the Bloomerang user the API key belongs to — name, email and permission level. A cheap way to confirm the key works and see what it may do.
- `bloomerang_search_constituents`: Search constituents. Full-text search across constituents (individuals and organizations) and households by name, email, etc. Start here to find a donor's Id.
- `bloomerang_list_constituents`: List constituents. List constituents with filters — by Id, type, favorites, last-modified date, or a custom field value — and sorting. Good for syncing recent changes.
- `bloomerang_get_constituent`: Get one constituent. Fetch one constituent's full profile — names, primary and secondary contact details, household, communication preferences, engagement score and custom values.
- `bloomerang_get_constituent_timeline`: Get a constituent's timeline. The activity timeline for a constituent — gifts, interactions, notes, tasks and more, newest first. Pass a household Id to get the timeline of every member.
- `bloomerang_list_constituent_relationships`: List a constituent's relationships. Relationships between this constituent and others (spouse, employer, board member ...), with the role on each side.
- `bloomerang_get_household`: Get one household. Fetch a household — its names, head of household (HeadId) and member constituent Ids. A constituent's HouseholdId points here.
- `bloomerang_list_transactions`: List transactions (gifts). List transactions — donations, pledges, pledge payments, recurring donations and their payments — with their designations (fund, campaign, appeal). Filter by constituent, amount range, type or last-modified date. Read only.
- `bloomerang_get_transaction`: Get one transaction. Fetch one transaction with its payment method, amounts, refund status and every designation (fund, campaign, appeal, tribute, acknowledgement status).
- `bloomerang_list_funds`: List funds. List the funds gifts can be designated to (e.g. General Operating, Scholarship).
- `bloomerang_list_campaigns`: List campaigns. List fundraising campaigns with their goals and dates.
- `bloomerang_list_appeals`: List appeals. List appeals — the specific asks (a year-end letter, a gala invitation) that gifts are attributed to.
- `bloomerang_list_interactions`: List interactions. List logged interactions (calls, emails, meetings, letters ...) — filter by constituent, channel or purpose.
- `bloomerang_list_notes`: List notes. List notes, optionally for specific constituents.
- `bloomerang_list_tasks`: List tasks. List tasks (follow-ups) — filter by status, due-date range, assignee user, constituent, channel or purpose.

### Changes data (5)

- `bloomerang_create_constituent`: Create a constituent. WRITE: create a new individual or organization constituent. For an individual give first\_name/last\_name; for an organization give full\_name. Search first (bloomerang\_search\_constituents) to avoid creating a duplicate donor.
- `bloomerang_update_constituent`: Update a constituent. WRITE: update fields on an existing constituent's profile (names, job, status, primary address/email/phone). Only the fields you supply are sent.
- `bloomerang_create_interaction`: Log an interaction. WRITE: log an interaction with a constituent — a call, email, meeting, letter, etc. — on their timeline.
- `bloomerang_create_note`: Add a note. WRITE: add a note to a constituent's record.
- `bloomerang_create_task`: Create a task. WRITE: create a follow-up task, optionally tied to a constituent and assigned to a user (find user Ids via bloomerang\_get\_current\_user or existing tasks).

### Your UsefulAPI plan (4)

- `bloomerang_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bloomerang_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bloomerang tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bloomerang_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bloomerang (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bloomerang_cancel_subscription`: Cancel the paid plan. Cancel every paid Bloomerang subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bloomerang\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bloomerang in Claude or ChatGPT?

Find a donor and review their giving history. List gifts by fund, campaign or appeal. See which tasks are due and who has them. Review past interactions and notes. Log an interaction or note, or add a task. Add or update a constituent. See [what you can do](https://usefulapi.io/bloomerang/#uses) for the details.

### Is this an official Bloomerang product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bloomerang. The server calls the Bloomerang API with your own Bloomerang access, so it sees only the data that your account can see.

### How do I connect Bloomerang to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bloomerang by UsefulAPI** and the URL `https://bloomerang.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bloomerang private API key**. Then turn on **Bloomerang by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bloomerang https://bloomerang.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bloomerang/#connect).

### How do I connect Bloomerang to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bloomerang by UsefulAPI** and the URL `https://bloomerang.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bloomerang private API key**. Then install **Bloomerang by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bloomerang MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bloomerang private API key**. See [Before you connect](https://usefulapi.io/bloomerang/#setup) for where to find it.

### Do I put my Bloomerang key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bloomerang private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bloomerang credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bloomerang API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bloomerang.

### Can the AI change my Bloomerang data?

Yes, if you approve it. 5 of the 20 Bloomerang tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bloomerang_usage_status` is free). They do not change the limits of the Bloomerang API, which still apply. Each subscription covers this Bloomerang server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bloomerang_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bloomerang_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bloomerang_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bloomerang tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bloomerang_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bloomerang MCP server page](https://usefulapi.io/bloomerang/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
