# WhatConverts MCP server

> Read WhatConverts leads, calls, forms, accounts and profiles; add leads and update lead value. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WhatConverts).

- Server URL: https://whatconverts.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/whatconverts/

## Connect WhatConverts to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WhatConverts by UsefulAPI, URL https://whatconverts.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WhatConverts%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwhatconverts.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http whatconverts https://whatconverts.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install whatconverts@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WhatConverts by UsefulAPI' https://whatconverts.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add whatconverts --url https://whatconverts.usefulapi.io/mcp`, then `codex mcp login whatconverts`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WhatConverts by UsefulAPI, URL https://whatconverts.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WhatConverts by UsefulAPI, URL https://whatconverts.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://whatconverts.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In WhatConverts open **Tracking → Integrations → API Keys** inside a profile and click Generate API Key (a profile key sees that profile). Agency plans can use **Integrations → API Keys** in the agency dashboard for a master key that also reaches accounts, profiles and users. Your key is used only to call the WhatConverts API on your behalf; it is never shown to anyone.

## Example requests

- How many leads did we get last month, by type?
- Show this week's phone call leads and where they came from.
- Which web form leads came in today and where did they come from?
- Show lead 12345 with its quote value, sales value and source.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WhatConverts server only.

## Tools (19)

### Read only (13)

- `whatconverts_list_leads`: List leads. List tracked leads (phone calls, web forms, chats, texts, emails, events, transactions) with source/medium/campaign/keyword attribution, contact details, quote and sales values, call duration and transcripts. start\_date is REQUIRED because WhatConverts otherwise returns only today's leads; a range is at most 400 days. A Profile key sees its own profile; an Agency key can narrow by account\_id/profile\_id.
- `whatconverts_get_lead`: Get lead. One lead by id with every field: type, status, attribution (source, medium, campaign, keyword, landing page), contact details, location, device, quote/sales value, call details, transcripts, form/message content, and custom fields.
- `whatconverts_get_call_recording_info`: Get call recording info. Recording and voicemail facts for a phone-call lead: the recording and voicemail links, call duration, answer status, tracking/caller numbers and the call/voicemail transcripts. Returns links and text only, never audio. Taken from GET /leads/{lead\_id} (the audio endpoint GET /recording returns raw MP3 and is not used).
- `whatconverts_list_accounts`: List accounts. Agency key only: list the accounts (clients) of the agency with their profiles (id, name, date created). Use the ids to filter leads. start\_date/end\_date filter by creation date (WhatConverts defaults start\_date to today, so pass an early start\_date to see all).
- `whatconverts_get_account`: Get account. Agency key only: one account by id with its profiles.
- `whatconverts_list_profiles`: List profiles. Agency key only: list the profiles (websites/campaign sets) of one account. start\_date/end\_date filter by creation date (WhatConverts defaults start\_date to today, so pass an early start\_date to see all).
- `whatconverts_get_profile`: Get profile. Agency key only: one profile by id (name, date created).
- `whatconverts_list_users`: List users. Agency key only: list WhatConverts users (email, role, whether activation is pending) of the master account or of client accounts. start\_date/end\_date filter by creation date (WhatConverts defaults start\_date to today, so pass an early start\_date to see all).
- `whatconverts_get_user`: Get user. Agency key only: one user by id with role, notification settings and (for account users) the accounts they can access.
- `whatconverts_list_roles`: List roles. Agency key only: list user roles (id, name, master-account or account type).
- `whatconverts_get_role`: Get role. Agency key only: one role with its permission levels (none/view/edit) per area.
- `whatconverts_list_phone_numbers`: List tracking phone numbers. List the call-tracking numbers: tracking and destination number, call flow, trigger (source/medium), call recording and messaging flags, last used. A Profile key lists its own profile; an Agency key may filter by account\_id/profile\_id.
- `whatconverts_list_web_forms`: List tracked web forms. List the web forms WhatConverts tracks (id, name, how the form and its submit are matched on the page). A Profile key lists its own profile; an Agency key may filter by account\_id/profile\_id.

### Changes data (2)

- `whatconverts_update_lead`: Update lead. WRITE: update a lead's sales data in WhatConverts: quotable state, quote value, sales value, the URL where the lead occurred, and/or custom/additional field values. Only the fields you pass change; it overwrites the previous values of those fields. Sends no notifications. At least one field is required.
- `whatconverts_create_lead`: Create lead. WRITE: add a lead to WhatConverts, for example an offline phone call, a form submission from another system or a sale you want attributed. It appears in reports and counts toward lead totals; send\_notification is always off, so no emails go out. Not idempotent: calling twice creates two leads. A Profile key adds to its own profile; an Agency key must pass profile\_id.

### Your UsefulAPI plan (4)

- `whatconverts_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `whatconverts_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WhatConverts tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `whatconverts_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WhatConverts (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `whatconverts_cancel_subscription`: Cancel the paid plan. Cancel every paid WhatConverts subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run whatconverts\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WhatConverts in Claude or ChatGPT?

Count leads by type and source for a period. Open one lead with its full details. Read a phone call's transcript and recording links. Review tracking phone numbers and web forms. Add a lead or update a lead's value. List an agency's accounts, profiles, users and roles. See [what you can do](https://usefulapi.io/whatconverts/#uses) for the details.

### Is this an official WhatConverts product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WhatConverts. The server calls the WhatConverts API with your own WhatConverts access, so it sees only the data that your account can see.

### How do I connect WhatConverts to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WhatConverts by UsefulAPI** and the URL `https://whatconverts.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API token** and **API secret**. Then turn on **WhatConverts by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http whatconverts https://whatconverts.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/whatconverts/#connect).

### How do I connect WhatConverts to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WhatConverts by UsefulAPI** and the URL `https://whatconverts.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API token** and **API secret**. Then install **WhatConverts by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WhatConverts MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API token** and **API secret**. See [Before you connect](https://usefulapi.io/whatconverts/#setup) for where to find them.

### Do I put my WhatConverts key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API token** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WhatConverts credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WhatConverts API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WhatConverts.

### Can the AI change my WhatConverts data?

Yes, if you approve it. 2 of the 15 WhatConverts tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`whatconverts_usage_status` is free). They do not change the limits of the WhatConverts API, which still apply. Each subscription covers this WhatConverts server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `whatconverts_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `whatconverts_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `whatconverts_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WhatConverts tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `whatconverts_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WhatConverts MCP server page](https://usefulapi.io/whatconverts/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
