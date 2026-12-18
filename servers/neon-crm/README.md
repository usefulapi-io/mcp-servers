# Neon CRM MCP server

> Search Neon CRM accounts, donations, memberships and events; create accounts and activities. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Neon CRM).

- Server URL: https://neon-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/neon-crm/

## Connect Neon CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Neon CRM by UsefulAPI, URL https://neon-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Neon%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fneon-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http neon-crm https://neon-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install neon-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Neon CRM by UsefulAPI' https://neon-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add neon-crm --url https://neon-crm.usefulapi.io/mcp`, then `codex mcp login neon-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Neon CRM by UsefulAPI, URL https://neon-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Neon CRM by UsefulAPI, URL https://neon-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://neon-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization ID**, **API key** and **Instance type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Organization ID:** Neon CRM → **Settings → Organization Profile**. **API key:** Neon CRM → **Settings → User Management** → open a user → enable **API Access** and copy the key (the key inherits that user’s permissions). Your credentials are used only to call the Neon CRM API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Show the donations Jane Smith has made this year.
- List the events coming up in the next 30 days.
- Which membership levels do we offer, and which of them are currently active?
- Log a call with Jane Smith asking about her membership renewal.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Neon CRM server only.

## Tools (27)

### Read only (18)

- `neon_get_organization_profile`: Get the organization profile. Fetch the Neon CRM organization these credentials belong to — its name, org ID and app URL. A cheap way to confirm the org ID and API key work.
- `neon_list_accounts`: List accounts. List constituent accounts of one type (INDIVIDUAL or COMPANY; Neon requires the type, so list both types with two calls), optionally filtered by email, first or last name. Returns accountId, names, email and userType. For richer queries use neon\_search.
- `neon_get_account`: Get one account. Fetch one account in full — returned as individualAccount or companyAccount with its primary contact, addresses, consent, custom fields, current membership status and timestamps.
- `neon_list_search_fields`: List search or output fields. Discover the field names neon\_search accepts for a resource: kind=searchFields gives filterable fields with their allowed operators; kind=outputFields gives the columns you can return (standard field names plus custom fields with numeric ids). Call this before neon\_search.
- `neon_search`: Search records. Report-style search over accounts, donations (includes pledges and pledge payments), activities or events. Give filter criteria (field + operator + value), the output columns to return (standard field NAMES as strings, or custom-field IDS as integers — both from neon\_list\_search\_fields), and 0-based pagination. Results come back as searchResults rows keyed by output field name, plus pagination totals. Neon allows only ONE concurrent search per endpoint.
- `neon_list_account_donations`: List an account's donations. List one account's donations (amount, date, fund, campaign, purpose, status, payments), newest first by default.
- `neon_list_account_memberships`: List an account's memberships. List one account's membership history — level, term, start and end dates, fee, status (e.g. SUCCEEDED/FAILED) and auto-renewal. Filter to active or the primary active membership.
- `neon_list_account_event_registrations`: List an account's event registrations. List the event registrations one account has made, optionally for a single event.
- `neon_get_donation`: Get one donation. Fetch one donation — amount, date, fund, campaign, purpose, source, tribute, soft-credit solicitor, payments and status.
- `neon_get_membership`: Get one membership. Fetch one membership — level, term, dates, fee, status, auto-renewal, sub-members and payments.
- `neon_list_membership_levels`: List membership levels. List the organization's membership levels (id, code, description, rank, type, status).
- `neon_list_events`: List events. List events, filterable by name, category, date window, published or archived state. Dates are YYYY-MM-DD. Only Neon's legacy events are exposed by the API.
- `neon_get_event`: Get one event. Fetch one event — name, summary, dates, location, capacity, category, campaign, registration and financial settings.
- `neon_list_event_registrations`: List an event's registrations. List the registrations for one event — registrant account, tickets and attendees, amount, payments. Optionally only one registrant.
- `neon_list_campaigns`: List campaigns. List fundraising campaigns (id, code, name, status).
- `neon_get_campaign`: Get one campaign. Fetch one campaign — dates, goal, fund, purpose, parent campaign, status, page URLs and fundraising statistics.
- `neon_get_activity`: Get one activity. Fetch one activity (a logged interaction or task) — subject, note, dates, linked accounts, assigned users, status and priority.
- `neon_list_properties`: List lookup values. List one of the organization's lookup lists — the ids other tools need: funds, purposes, sources, solicitation methods, activity statuses and system time zones (for neon\_create\_activity), system users, individual and company types, event categories, countries, states/provinces, genders, prefixes.

### Changes data (5)

- `neon_create_account`: Create an account. Create a constituent account: an INDIVIDUAL (a person) or a COMPANY (with company\_name, plus an optional primary contact). Neon's Account Match may merge it into an existing account with the same name and email, so check neon\_list\_accounts by email first (with user\_type set to the type you create). Returns the new id.
- `neon_update_account`: Update an account. Change an account's name, email, job title, company name or do-not-solicit / email opt-out flags. Only the fields you pass are changed (PATCH). The type must match the account (see neon\_get\_account). Addresses are not edited here.
- `neon_record_cash_donation`: Record an offline cash donation. Record one cash donation already received outside Neon CRM. Confirm the donor account, date and amount before recording it. Acknowledgements are disabled.
- `neon_create_activity`: Log an activity. Create an activity — log an interaction with a constituent (call, meeting, note) or schedule a task. Needs a subject, a start date, a time zone id (neon\_list\_properties name=systemTimezones), a status id (name=activityStatuses) and a priority; link it to accounts and assign it to system users. Returns the new id.
- `neon_update_activity`: Update an activity. Change an activity's subject, note, status (e.g. mark it completed) or priority. Only the fields you pass are changed (PATCH).

### Your UsefulAPI plan (4)

- `neon_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `neon_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Neon CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `neon_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Neon CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `neon_cancel_subscription`: Cancel the paid plan. Cancel every paid Neon CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run neon\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Neon CRM in Claude or ChatGPT?

Look up a supporter's donations and memberships. Find upcoming events and who registered. Check membership levels and renewal status. Check how a fundraising campaign is doing. Add a new account for a person or company. Log or update an activity with a supporter. See [what you can do](https://usefulapi.io/neon-crm/#uses) for the details.

### Is this an official Neon CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Neon CRM. The server calls the Neon CRM API with your own Neon CRM access, so it sees only the data that your account can see.

### How do I connect Neon CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Neon CRM by UsefulAPI** and the URL `https://neon-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Organization ID**, **API key** and **Instance type**. Then turn on **Neon CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http neon-crm https://neon-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/neon-crm/#connect).

### How do I connect Neon CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Neon CRM by UsefulAPI** and the URL `https://neon-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Organization ID**, **API key** and **Instance type**. Then install **Neon CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Neon CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Organization ID**, **API key** and **Instance type**. See [Before you connect](https://usefulapi.io/neon-crm/#setup) for where to find them.

### Do I put my Neon CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Organization ID**, **API key** and **Instance type**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Neon CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Neon CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Neon CRM.

### Can the AI change my Neon CRM data?

Yes, if you approve it. 5 of the 23 Neon CRM tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`neon_usage_status` is free). They do not change the limits of the Neon CRM API, which still apply. Each subscription covers this Neon CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `neon_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `neon_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `neon_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Neon CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `neon_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Neon CRM MCP server page](https://usefulapi.io/neon-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
