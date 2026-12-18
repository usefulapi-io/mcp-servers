# Dialpad MCP server

> Read calls, transcripts, AI call recaps, contacts, call centers and users in Dialpad. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Dialpad).

- Server URL: https://dialpad.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dialpad/

## Connect Dialpad to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Dialpad by UsefulAPI, URL https://dialpad.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Dialpad%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdialpad.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dialpad https://dialpad.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dialpad@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Dialpad by UsefulAPI' https://dialpad.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dialpad --url https://dialpad.usefulapi.io/mcp`, then `codex mcp login dialpad`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Dialpad by UsefulAPI, URL https://dialpad.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Dialpad by UsefulAPI, URL https://dialpad.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dialpad.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dialpad API key** and **Dialpad environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A **Company Admin** creates the key in Dialpad → Admin Settings → My Company → Authentication → API Keys. Select the scopes **calls:list** (call list) and **ai_recap** (call AI recap) before you save: scopes cannot change later. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which calls did our sales office take last week, and which of them went to voicemail?
- Show the transcript of the call with the longest duration yesterday.
- Who are the company admins, and which offices are still active?
- What is the live status of the support call center right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Dialpad server only.

## Tools (27)

### Read only (23)

- `dialpad_get_company`: Get company. Get the Dialpad company that the API key belongs to: name, domain, office count, account type and admin email. Good first call to check the connection.
- `dialpad_list_users`: List users. List company users with optional filters (name, email, state, company admin, phone number). Returns one page with a cursor.
- `dialpad_search_users`: Search users. Search users by a text query (name, email or number).
- `dialpad_get_user`: Get a user. Get one user by id: name, emails, phone numbers, office, state and roles.
- `dialpad_list_offices`: List offices. List the company's offices, optionally only active ones or matching a name.
- `dialpad_get_office`: Get an office. Get one office by id: name, address, main number and settings.
- `dialpad_list_departments`: List departments. List departments (groups of users), optionally for one office or matching a name.
- `dialpad_get_department`: Get a department. Get one department by id, with its name, office and members summary.
- `dialpad_list_calls`: List calls. List concluded calls, newest first, filtered by start time or target. Needs the calls:list scope on the API key.
- `dialpad_get_call`: Get a call. Get one call by id: start and end time, direction, participants, duration and recording flags. The endpoint allows 10 requests per 60 seconds.
- `dialpad_get_call_transcript`: Get a call transcript. Get the transcript lines of one call (speaker name, time, text). Empty when the call has no transcript.
- `dialpad_get_call_ai_recap`: Get a call AI recap. Get the AI summary of one call in the chosen length. Needs the ai\_recap scope on the API key. The endpoint allows 1 request per 5 seconds.
- `dialpad_list_contacts`: List contacts. List company contacts, optionally by name or owner. Returns one page with a cursor.
- `dialpad_get_contact`: Get a contact. Get one contact by id: name, phone numbers, emails and company.
- `dialpad_search_contacts`: Search contacts. Search contacts by phone number, email or name.
- `dialpad_list_call_centers`: List call centers. List call centers, optionally for one office or matching a name.
- `dialpad_get_call_center`: Get a call center. Get one call center by id: name, office, routing and operator settings.
- `dialpad_get_call_center_status`: Get call center status. Get the live status of one call center: operators on duty, calls waiting and service level.
- `dialpad_get_call_center_queue`: Get call center queue. List the calls waiting in one call center queue now. The endpoint has its own limit of 30 requests per 60 seconds.
- `dialpad_list_call_labels`: List call labels. List the call labels the company uses to tag calls.
- `dialpad_list_dispositions`: List dispositions. List call dispositions (call outcomes) for a call center, office or other target.
- `dialpad_list_numbers`: List Dialpad numbers. List the company's Dialpad phone numbers. Needs a company admin API key.
- `dialpad_get_number`: Get a Dialpad number. Get one Dialpad phone number in E.164 form: owner, type, status and routing target.

### Your UsefulAPI plan (4)

- `dialpad_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dialpad_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Dialpad tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dialpad_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Dialpad (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dialpad_cancel_subscription`: Cancel the paid plan. Cancel every paid Dialpad subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dialpad\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Dialpad in Claude or ChatGPT?

Review the calls of last week. Read a call transcript and its AI recap. Check a call center's live status and queue. Find a contact or user by name or number. Map offices, departments and phone numbers. See [what you can do](https://usefulapi.io/dialpad/#uses) for the details.

### Is this an official Dialpad product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Dialpad. The server calls the Dialpad API with your own Dialpad access, so it sees only the data that your account can see.

### How do I connect Dialpad to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Dialpad by UsefulAPI** and the URL `https://dialpad.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Dialpad API key** and **Dialpad environment**. Then turn on **Dialpad by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dialpad https://dialpad.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dialpad/#connect).

### How do I connect Dialpad to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Dialpad by UsefulAPI** and the URL `https://dialpad.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Dialpad API key** and **Dialpad environment**. Then install **Dialpad by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Dialpad MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Dialpad API key** and **Dialpad environment**. See [Before you connect](https://usefulapi.io/dialpad/#setup) for where to find them.

### Do I put my Dialpad key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Dialpad API key** and **Dialpad environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Dialpad credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Dialpad API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Dialpad.

### Can the AI change my Dialpad data?

All 23 Dialpad tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dialpad_usage_status` is free). They do not change the limits of the Dialpad API, which still apply. Each subscription covers this Dialpad server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dialpad_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dialpad_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dialpad_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Dialpad tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dialpad_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Dialpad MCP server page](https://usefulapi.io/dialpad/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
