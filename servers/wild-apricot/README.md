# Wild Apricot MCP server

> Look up members, events, registrations, invoices and payments, and add contacts or check in guests. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Wild Apricot).

- Server URL: https://wild-apricot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wild-apricot/

## Connect Wild Apricot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Wild Apricot by UsefulAPI, URL https://wild-apricot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Wild%20Apricot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwild-apricot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wild-apricot https://wild-apricot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wild-apricot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Wild Apricot by UsefulAPI' https://wild-apricot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wild-apricot --url https://wild-apricot.usefulapi.io/mcp`, then `codex mcp login wild-apricot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Wild Apricot by UsefulAPI, URL https://wild-apricot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Wild Apricot by UsefulAPI, URL https://wild-apricot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wild-apricot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wild Apricot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in Wild Apricot → **Settings → Integration → Authorized applications** → authorize a **Server application** → copy its **API key**. The account ID is only needed if the key reaches more than one account (it is the number in your admin URLs). Your key is used only to call the Wild Apricot API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which events are coming up, and how many people have registered for each?
- Which invoices are still unpaid, and how much is outstanding in total?
- Find the member record for Jane Smith and show her membership level.
- What payments did we receive this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Wild Apricot server only.

## Tools (25)

### Read only (17)

- `wildapricot_list_accounts`: List accounts. List the Wild Apricot accounts this API key can reach — id, name, primary domain, currency, contact limit. A cheap way to confirm the key works.
- `wildapricot_get_account`: Get the account. Fetch the current account's details (name, primary domain, time zone, currency, billing plan, contact limit).
- `wildapricot_list_contacts`: Search contacts and members. Search contacts and members. Use simple\_query for a substring match on name, organization, email or phone, or filter for an OData-style expression over field names/system codes (e.g. "'Membership status' eq 'Active'", "'Profile last updated' gt 2026-01-01"). Runs synchronously ($async=false).
- `wildapricot_get_contact`: Get one contact. Fetch one contact or member with all field values, membership level and status. Set extended\_membership\_info for the pending membership order, its invoice and allowed actions.
- `wildapricot_list_contact_fields`: List contact fields. List the contact and membership field definitions — names, system codes, types, allowed values, whether each is searchable ($filter) and editable. Use it to build filters and field\_values.
- `wildapricot_list_membership_levels`: List membership levels. List membership levels — name, fee, renewal period, individual vs bundle, whether the public can apply.
- `wildapricot_list_member_groups`: List member groups. List ad hoc member groups (id, name, description).
- `wildapricot_list_saved_searches`: List saved searches. List the contact saved searches defined by admins (id, name, description).
- `wildapricot_get_saved_search`: Run a saved search. Run one saved search and return the ids of the contacts it currently matches.
- `wildapricot_list_events`: List events. List events. filter supports e.g. "IsUpcoming eq true", "StartDate gt 2026-01-01", "RegistrationEnabled eq true", "Tags in \[workshop\]", "Id in \[1,2\]".
- `wildapricot_get_event`: Get one event. Fetch one event with its details — description, registration types, registration fields, sessions, registration counts and totals paid/due.
- `wildapricot_list_event_registration_types`: List event registration types. List an event's registration types (ticket types) — price, availability, limits, waitlist. You need a type id to register someone.
- `wildapricot_list_event_registrations`: List event registrations. List registrations for an event (attendee list) or for a contact (what they signed up for) — registration type, fee, paid, checked in, waitlist.
- `wildapricot_list_invoices`: List invoices. List invoices, optionally for one contact, event or event registration, paid/unpaid only, or within a created-date range.
- `wildapricot_list_payments`: List payments. List payments received, optionally for one contact or event, unsettled only, or within a created-date range.
- `wildapricot_list_donations`: List donations. List donations — donor, amount, date, comments and donation field values — optionally within a date range.
- `wildapricot_list_audit_log`: List audit log items. List audit log items (membership changes, payments, invoices and other admin/member activity) within a date range.

### Changes data (4)

- `wildapricot_create_contact`: Create a contact or member. Create a contact. To make them a member set membership\_enabled=true and membership\_level\_id (Wild Apricot may create a membership invoice unless recreate\_invoice=false). Custom fields go in field\_values.
- `wildapricot_update_contact`: Update a contact or member. Update an existing contact: names, email, membership level/status, or custom field values. Only the fields you pass are sent.
- `wildapricot_create_event_registration`: Register a contact for an event. Register an existing contact for an event under one registration type (from wildapricot\_list\_event\_registration\_types). Can add to the waitlist instead.
- `wildapricot_check_in_attendee`: Check an attendee in or out. Mark an event registration as checked in (checked\_in=true) or undo it (false); for anonymous guests, set how many are checked in.

### Your UsefulAPI plan (4)

- `wildapricot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wildapricot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Wild Apricot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wildapricot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Wild Apricot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wildapricot_cancel_subscription`: Cancel the paid plan. Cancel every paid Wild Apricot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wildapricot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Wild Apricot in Claude or ChatGPT?

Find a member and their membership level. See upcoming events and who registered. Find unpaid invoices and recent payments. Review recent admin and member activity. Add or update a member and register them for an event. Check attendees in at an event. See [what you can do](https://usefulapi.io/wild-apricot/#uses) for the details.

### Is this an official Wild Apricot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Wild Apricot. The server calls the Wild Apricot API with your own Wild Apricot access, so it sees only the data that your account can see.

### How do I connect Wild Apricot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Wild Apricot by UsefulAPI** and the URL `https://wild-apricot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Wild Apricot API key**. Then turn on **Wild Apricot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wild-apricot https://wild-apricot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wild-apricot/#connect).

### How do I connect Wild Apricot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Wild Apricot by UsefulAPI** and the URL `https://wild-apricot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Wild Apricot API key**. Then install **Wild Apricot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Wild Apricot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Wild Apricot API key**. See [Before you connect](https://usefulapi.io/wild-apricot/#setup) for where to find it.

### Do I put my Wild Apricot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Wild Apricot API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Wild Apricot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Wild Apricot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Wild Apricot.

### Can the AI change my Wild Apricot data?

Yes, if you approve it. 4 of the 21 Wild Apricot tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wildapricot_usage_status` is free). They do not change the limits of the Wild Apricot API, which still apply. Each subscription covers this Wild Apricot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wildapricot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wildapricot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wildapricot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Wild Apricot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wildapricot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Wild Apricot MCP server page](https://usefulapi.io/wild-apricot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
