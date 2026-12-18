# Little Green Light MCP server

> Search Little Green Light donors, gifts, notes and memberships, and add gifts and contact reports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Little Green Light).

- Server URL: https://little-green-light.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/little-green-light/

## Connect Little Green Light to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Little Green Light by UsefulAPI, URL https://little-green-light.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Little%20Green%20Light%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flittle-green-light.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http little-green-light https://little-green-light.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install little-green-light@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Little Green Light by UsefulAPI' https://little-green-light.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add little-green-light --url https://little-green-light.usefulapi.io/mcp`, then `codex mcp login little-green-light`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Little Green Light by UsefulAPI, URL https://little-green-light.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Little Green Light by UsefulAPI, URL https://little-green-light.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://little-green-light.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Little Green Light API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Little Green Light go to **Settings → Integration settings → LGL API**. An account **administrator** generates the key there. If you don't see the LGL API link, API access isn't enabled for your account yet — ask LGL support (support@littlegreenlight.com) to turn it on. Your key is used only to call the LGL API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which gifts did we receive last month and from whom?
- Show me Jane Smith's complete giving history.
- Does Acme Ltd have an active membership, and when does it end?
- Log a contact report that I met Jane Smith for coffee today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Little Green Light server only.

## Tools (24)

### Read only (15)

- `lgl_search_constituents`: Search constituents. Search active constituents (donors, members, volunteers, organizations). Give `name` and/or `email` for the common case, or raw `terms`. Available term fields: name, eaddr (email contains), phone\_number, street, city, state (2-letter), postal\_code, country, keyword (keyword id), updated\_from / updated\_to (YYYY-MM-DDTHH:MM:SSZ), membership\_status (0 lapsed, 1 active), membership\_level (comma-separated ids), membership\_end\_date\_from / \_to (YYYY-MM-DD), external\_id, constituent\_type (0 individual, 1 organization), groups (comma-separated group ids), lists (comma-separated list ids), custom\_attr (key|op|value). At least one term is required.
- `lgl_get_constituent`: Get a constituent. Full details for one constituent by LGL id: names, salutations, addresses, phone numbers, email addresses, groups, memberships and custom attributes.
- `lgl_list_constituent_gifts`: List a constituent's gifts. A constituent's giving history: every gift with amount, date, gift type, fund, campaign, appeal, event and payment type.
- `lgl_search_gifts`: Search gifts. Search active gifts across the account — e.g. everything received in a date range, or gifts to one fund or campaign. Give date/updated bounds and/or raw `terms`. Available term fields: date\_from / date\_to (YYYY-MM-DD), gift\_types (in|ni + comma ids, e.g. in|1,7), gift\_amount (gte|lte|btw|gt|lt|eq|ne + number\[s\], e.g. btw|100|1000), payment\_types, campaigns, funds, appeals, events, categories (in|ni|bl + comma ids), appeal\_types, event\_types, constituent\_type (0/1), gift\_ids, external\_gift\_ids, created\_from / created\_to and updated\_from / updated\_to (YYYY-MM-DDTHH:MM:SSZ). At least one term is required.
- `lgl_get_gift`: Get a gift. Full details for one gift by id: amount, deductible amount, dates, fund/campaign/appeal/event, payment type, acknowledgment template, tribute and custom fields.
- `lgl_list_constituent_notes`: List a constituent's notes. Notes recorded on a constituent (type, text, original date).
- `lgl_list_constituent_contact_reports`: List a constituent's contact reports. Contact reports (calls, emails, meetings) logged for a constituent, with type, date, text and team member.
- `lgl_list_constituent_memberships`: List a constituent's memberships. A constituent's memberships: level, start date and finish date — use it to see whether someone is current or lapsed.
- `lgl_list_appeals`: List appeals. Fundraising appeals (mailings, emails, asks) with campaign, date, financial goal, cost and active flag. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_campaigns`: List campaigns. Campaigns with start/end dates, financial goal, code and active flag. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_funds`: List funds. Funds (where gifts are designated) with campaign, code, financial goal and active flag. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_events`: List events. Events (galas, lunches, board weekends) with dates, campaign, event type, goal and active flag. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_groups`: List groups. Constituent groups (e.g. Board Member, Staff, Volunteer) with their ids and keys. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_team_members`: List team members. LGL user accounts on the team (name, email, admin flag) — the values a gift or contact report's team\_member refers to. Use the ids and names when recording gifts or filtering searches.
- `lgl_list_type_values`: List lookup values. The account's configured lookup values for one type — the ids and names other tools accept. gift\_types, payment\_types and gift\_categories come from their own endpoints (GET /api/v1/gift\_types, /payment\_types, /gift\_categories — the last optionally filtered by gift\_type\_id); every other type from GET /api/v1/types/{type} (contact\_report\_types, note\_types, appeal\_types, event\_types, email/phone/street/web address types, mailing\_types, volunteering\_categories, list\_types).

### Changes data (5)

- `lgl_create_constituent`: Create a constituent. WRITE: add a new constituent (person or organization) to the account, optionally with email addresses, phone numbers, street addresses and group memberships. LGL's schema marks first\_name, last\_name and email\_addresses as required. Search first (lgl\_search\_constituents) to avoid creating a duplicate.
- `lgl_update_constituent`: Update a constituent. WRITE: change scalar fields on an existing constituent (name, salutation, job title, org name, deceased flag, etc.). Only the fields you pass are sent. LGL's update schema marks first\_name and last\_name as required, so pass the current values (from lgl\_get\_constituent) if you are not changing them. Addresses, emails and phones are not edited here.
- `lgl_create_gift`: Record a gift. WRITE: record a gift (donation, pledge payment, in-kind, etc.) on a constituent's record. This writes a CRM record of a gift that already happened — it does NOT charge a card or move money. Give gift\_type\_id or gift\_type\_name (required; see lgl\_list\_type\_values type=gift\_types). Fund, campaign, appeal, event, gift category and payment type may each be given by id or by exact name. Set ack\_template\_name to 'do\_not\_ack' to skip acknowledgment.
- `lgl_create_note`: Add a note. WRITE: add a note to a constituent's record. text and original\_date are required; the note type may be given by id or name (e.g. 'General'; see lgl\_list\_type\_values type=note\_types).
- `lgl_create_contact_report`: Log a contact report. WRITE: log a contact report (a call, email or meeting with a constituent). text is required; the type may be given by id or name (e.g. 'Call'; see lgl\_list\_type\_values type=contact\_report\_types).

### Your UsefulAPI plan (4)

- `lgl_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lgl_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Little Green Light tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lgl_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Little Green Light (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lgl_cancel_subscription`: Cancel the paid plan. Cancel every paid Little Green Light subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lgl\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Little Green Light in Claude or ChatGPT?

Look up a donor and their giving history. Find gifts received in a period. Check if a member is current or lapsed. Prepare for a donor meeting. Record a gift or log a contact report. See [what you can do](https://usefulapi.io/little-green-light/#uses) for the details.

### Is this an official Little Green Light product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Little Green Light. The server calls the Little Green Light API with your own Little Green Light access, so it sees only the data that your account can see.

### How do I connect Little Green Light to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Little Green Light by UsefulAPI** and the URL `https://little-green-light.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Little Green Light API key**. Then turn on **Little Green Light by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http little-green-light https://little-green-light.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/little-green-light/#connect).

### How do I connect Little Green Light to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Little Green Light by UsefulAPI** and the URL `https://little-green-light.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Little Green Light API key**. Then install **Little Green Light by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Little Green Light MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Little Green Light API key**. See [Before you connect](https://usefulapi.io/little-green-light/#setup) for where to find it.

### Do I put my Little Green Light key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Little Green Light API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Little Green Light credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Little Green Light API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Little Green Light.

### Can the AI change my Little Green Light data?

Yes, if you approve it. 5 of the 20 Little Green Light tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lgl_usage_status` is free). They do not change the limits of the Little Green Light API, which still apply. Each subscription covers this Little Green Light server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lgl_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lgl_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lgl_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Little Green Light tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lgl_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Little Green Light MCP server page](https://usefulapi.io/little-green-light/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
