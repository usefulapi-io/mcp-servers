# Humaans MCP server

> Read people, org units and time away, and book time away in Humaans. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Humaans).

- Server URL: https://humaans.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/humaans/

## Connect Humaans to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Humaans by UsefulAPI, URL https://humaans.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Humaans%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhumaans.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http humaans https://humaans.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install humaans@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Humaans by UsefulAPI' https://humaans.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add humaans --url https://humaans.usefulapi.io/mcp`, then `codex mcp login humaans`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Humaans by UsefulAPI, URL https://humaans.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Humaans by UsefulAPI, URL https://humaans.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://humaans.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Humaans API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Humaans under **API access tokens** (owner or admin). Pick the scopes you want to allow: **public:read** for public fields only, **private:read** for full profiles, **private:write** to book time away, and **orgModel:read** for org units. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who is on leave this week, and who is still waiting for approval?
- Show the org units and who leads each one.
- How many days of annual leave has each person taken this year?
- Book annual leave for Maya from 14 to 18 July.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Humaans server only.

## Tools (21)

### Read only (16)

- `humaans_token_info`: Show token scopes and expiry. Show the scopes of the current API access token and when it expires (null = never). Call this first to see what the token can read.
- `humaans_get_me`: Get my profile. Get the profile of the person who owns the current token. The fields returned are the ones the token's scopes allow (public:read gives public fields; private:read gives full profile fields).
- `humaans_list_people`: List people. List people with their profile fields. By default only active people come back; use status to include others (offboarded, newHire, all). Which fields come back depends on the token's scopes (public:read = public fields only; private:read = full profiles except compensation and documents). Use limit and skip to page.
- `humaans_get_person`: Get a person. Get one person's profile by id.
- `humaans_list_job_roles`: List job roles. List job roles (job title, department, reporting line, effective dates). Optionally filter by person.
- `humaans_list_locations`: List locations. List office locations with their address and time zone. Remote staff keep their own city and time zone on their person record (see humaans\_list\_people).
- `humaans_list_org_units`: List org units. List organisation units (teams, departments and their parents) with reporting leaders. Optionally filter by hierarchy or archived state. Needs the orgModel:read scope.
- `humaans_list_contract_types`: List contract types. List the contract types the company uses (for example full-time or contractor).
- `humaans_list_working_patterns`: List working patterns. List working patterns (weekly working hours and days).
- `humaans_list_custom_fields`: List custom fields. List the company's custom field definitions (names and types). This returns definitions only; use humaans\_list\_custom\_values for the values people have.
- `humaans_list_custom_values`: List custom values. List the custom field values set on people (each value links a custom field to a person). Use humaans\_list\_custom\_fields for the field names and types.
- `humaans_list_time_away`: List time away. List holiday, sick and other time-away entries. Filter by person, request status (pending, approved or declined) and start date range.
- `humaans_list_time_away_types`: List time away types. List the time-away types (for example Annual leave, Sick leave) with their category.
- `humaans_list_time_away_policies`: List time away policies. List time-away policies with their rules and yearly allowances.
- `humaans_list_time_away_allocations`: List time away allocations. List which time-away policy each person is on, with effective dates.
- `humaans_list_timesheet_entries`: List timesheet entries. List logged timesheet entries (date, start, end, duration) for a date range.

### Changes data (1)

- `humaans_create_time_away`: Book time away. Book a time-away entry for a person (creates a record; cannot be undone by this tool). Call once per booking: a repeated call creates a second entry, so check humaans\_list\_time\_away first after a timeout. The result shows requestStatus (pending, approved or declined), set by the company's approval rules. Needs private:write.

### Your UsefulAPI plan (4)

- `humaans_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `humaans_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Humaans tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `humaans_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Humaans (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `humaans_cancel_subscription`: Cancel the paid plan. Cancel every paid Humaans subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run humaans\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Humaans in Claude or ChatGPT?

See who is on leave this week. Check org units and their leaders. Review yearly leave allowances. Find a person and their job role. Book time away for a person. See [what you can do](https://usefulapi.io/humaans/#uses) for the details.

### Is this an official Humaans product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Humaans. The server calls the Humaans API with your own Humaans access, so it sees only the data that your account can see.

### How do I connect Humaans to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Humaans by UsefulAPI** and the URL `https://humaans.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Humaans API access token**. Then turn on **Humaans by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http humaans https://humaans.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/humaans/#connect).

### How do I connect Humaans to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Humaans by UsefulAPI** and the URL `https://humaans.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Humaans API access token**. Then install **Humaans by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Humaans MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Humaans API access token**. See [Before you connect](https://usefulapi.io/humaans/#setup) for where to find it.

### Do I put my Humaans key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Humaans API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Humaans credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Humaans API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Humaans.

### Can the AI change my Humaans data?

Yes, if you approve it. 1 of the 17 Humaans tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`humaans_usage_status` is free). They do not change the limits of the Humaans API, which still apply. Each subscription covers this Humaans server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `humaans_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `humaans_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `humaans_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Humaans tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `humaans_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Humaans MCP server page](https://usefulapi.io/humaans/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
