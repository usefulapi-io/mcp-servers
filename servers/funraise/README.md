# Funraise MCP server

> Read Funraise supporters, donations, recurring gifts and forms; add notes, tasks and supporters. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Funraise).

- Server URL: https://funraise.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/funraise/

## Connect Funraise to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Funraise by UsefulAPI, URL https://funraise.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Funraise%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffunraise.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http funraise https://funraise.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install funraise@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Funraise by UsefulAPI' https://funraise.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add funraise --url https://funraise.usefulapi.io/mcp`, then `codex mcp login funraise`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Funraise by UsefulAPI, URL https://funraise.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Funraise by UsefulAPI, URL https://funraise.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://funraise.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Funraise API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Funraise under **Settings → API Keys** (the API is included in paid plans; the base plan allows 3,000 requests a month). Your key is used only to call the Funraise API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who donated in the last 24 hours and how much?
- Show every active monthly subscription with its next payment date.
- Find the supporter with email jane@example.org and list her notes and interactions.
- Create a follow-up task for supporter 1234: thank them for their gift, due Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Funraise server only.

## Tools (32)

### Read only (22)

- `funraise_list_supporters`: List supporters. List supporters (donors) in the Funraise CRM, newest first as Funraise returns them. Filter by exact email or by records changed in the last N hours.
- `funraise_get_supporter`: Get supporter. One supporter: name, email, phone, tags, opt-ins, household, primary address, institution.
- `funraise_list_donations`: List donations. List donations (transactions) with amount, date, supporter, form, campaign page, allocation, fees and tags. Filter by an exact transactionId, by last N hours, or by a lastUpdated timestamp; use last\_id to continue from the last donation id of the previous page.
- `funraise_get_donation`: Get donation. One donation by its Funraise id: amount, date, supporter, household, form, allocation, dedication, fees, UTM, subscription.
- `funraise_list_subscriptions`: List recurring subscriptions. List recurring gifts (subscriptions) with status, frequency, amount, next payment date and supporter. The q filter is a Funraise expression (Funraise requires it; default: id \> 0 order by id asc), for example: id \> 10 and status = "Cancelled" order by id asc.
- `funraise_get_subscription`: Get recurring subscription. One recurring gift by id: status, frequency, amount, last and next payment date, cancel date, supporter.
- `funraise_list_forms`: List forms. List donation and event forms, filtered by type, status and version. Needs the CREATOR role on the key.
- `funraise_list_campaign_sites`: List campaign sites. List campaign sites (fundraising pages), active by default or archived. Returns campaignSites with totalPageCount and totalRowCount.
- `funraise_get_campaign_site`: Get campaign site. One campaign site by UUID: configuration preview (payment options, goals, form, homepage, fundraiser settings).
- `funraise_list_form_custom_questions`: List form custom questions. The custom questions attached to a form.
- `funraise_get_household`: Get household. One household: name, salutation, member count, primary contact, preferred address, total giving.
- `funraise_get_household_member`: Get household of a supporter. The household membership of a supporter (household and supporter details).
- `funraise_list_household_addresses`: List household addresses. Addresses of a household (paginated: list, page, pageSize, totalPageCount, totalRowCount).
- `funraise_list_supporter_addresses`: List supporter addresses. Addresses of a supporter (paginated).
- `funraise_get_address`: Get address. One address by id (street, city, state, postal code, country, primary flag, household and supporter).
- `funraise_list_supporter_notes`: List supporter notes. Notes on a supporter's record (paginated).
- `funraise_list_household_notes`: List household notes. Notes on a household's record (paginated).
- `funraise_get_note`: Get note. One note by id, with title, body, importance and author.
- `funraise_list_supporter_interactions`: List supporter interactions. The interaction log of a supporter (calls, emails, meetings): subject, description, action, assigned user, dates.
- `funraise_list_user_interactions`: List interactions assigned to a user. Interactions assigned to a Funraise user (staff member).
- `funraise_get_interaction`: Get interaction. One interaction by id.
- `funraise_get_task`: Get task. One task by id: title, description, due date, status, assigned user, supporter, linked donation.

### Changes data (6)

- `funraise_create_supporter_note`: Add a note to a supporter. WRITE: add a note to a supporter's record in Funraise. Creates a new note each call.
- `funraise_create_household_note`: Add a note to a household. WRITE: add a note to a household's record in Funraise. Creates a new note each call.
- `funraise_create_interaction`: Log an interaction. WRITE: log an interaction (call, email, meeting) on a supporter's record. Creates a new interaction each call.
- `funraise_create_task`: Create a task. WRITE: create a task in Funraise, linked to a supporter or to a donation (give at least one). Title is 40 characters at most. Creates a new task each call.
- `funraise_complete_task`: Complete a task. WRITE: mark a task complete (sets the completed date to now; Funraise may also log an interaction if the task automation says so).
- `funraise_create_supporter`: Create a supporter. WRITE: create a supporter (donor) record in Funraise. Creates a new record each call, so search with funraise\_list\_supporters (email) first to avoid duplicates.

### Your UsefulAPI plan (4)

- `funraise_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `funraise_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Funraise tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `funraise_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Funraise (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `funraise_cancel_subscription`: Cancel the paid plan. Cancel every paid Funraise subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run funraise\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Funraise in Claude or ChatGPT?

See recent donations. Check recurring gifts and their next payment. Look up a supporter with notes and interactions. Review your donation forms and campaign sites. Add a supporter, a note or an interaction. Create or complete a follow-up task. See [what you can do](https://usefulapi.io/funraise/#uses) for the details.

### Is this an official Funraise product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Funraise. The server calls the Funraise API with your own Funraise access, so it sees only the data that your account can see.

### How do I connect Funraise to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Funraise by UsefulAPI** and the URL `https://funraise.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Funraise API key**. Then turn on **Funraise by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http funraise https://funraise.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/funraise/#connect).

### How do I connect Funraise to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Funraise by UsefulAPI** and the URL `https://funraise.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Funraise API key**. Then install **Funraise by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Funraise MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Funraise API key**. See [Before you connect](https://usefulapi.io/funraise/#setup) for where to find it.

### Do I put my Funraise key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Funraise API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Funraise credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Funraise API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Funraise.

### Can the AI change my Funraise data?

Yes, if you approve it. 6 of the 28 Funraise tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`funraise_usage_status` is free). They do not change the limits of the Funraise API, which still apply. Each subscription covers this Funraise server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `funraise_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `funraise_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `funraise_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Funraise tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `funraise_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Funraise MCP server page](https://usefulapi.io/funraise/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
