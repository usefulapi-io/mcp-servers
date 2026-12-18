# Tripleseat MCP server

> Search events, bookings, leads, accounts and contacts; create leads and add notes in Tripleseat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tripleseat).

- Server URL: https://tripleseat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tripleseat/

## Connect Tripleseat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tripleseat by UsefulAPI, URL https://tripleseat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tripleseat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftripleseat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tripleseat https://tripleseat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tripleseat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tripleseat by UsefulAPI' https://tripleseat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tripleseat --url https://tripleseat.usefulapi.io/mcp`, then `codex mcp login tripleseat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tripleseat by UsefulAPI, URL https://tripleseat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tripleseat by UsefulAPI, URL https://tripleseat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tripleseat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Tripleseat app's client ID and secret, then sign in with your Tripleseat account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A Tripleseat customer admin creates the app under **Settings \> API \> API Applications \> New Application**. Enter the redirect URI **https://tripleseat.usefulapi.io/callback** and select the **read** permissions for Sites, Events, Bookings, Leads, Accounts, Contacts, Rooms, Users and Notes (Sites is required: it identifies your account) (standard read permissions work at once). For writes, also select write for Leads and Notes; Tripleseat must approve them first (**Request Expanded Access**, name UsefulAPI as the vendor). Then enter the app's UID and Secret here and choose the permissions you selected. The secret is stored encrypted and is used only to sign you in and refresh your Tripleseat access.

This server reads your sites, events, bookings, leads, accounts, contacts, rooms, users and notes. With write permissions it can also create leads and add notes when you ask it to; it never edits or deletes records and never manages webhooks. A customer admin can revoke the access in Tripleseat at any time.

## Example requests

- Which events are booked at our downtown location next weekend, and how many guests?
- Show the leads that came in this week and who has not been contacted yet.
- Find the account for Acme Corp and list their contacts and upcoming events.
- Add a note to event 48213: the client asked for a vegetarian menu option.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tripleseat server only.

## Tools (20)

### Read only (14)

- `tripleseat_list_sites`: List sites. List the Tripleseat sites (venues / business units) the connected application can act on, with their ids, names and lead sources. Use a site id as site\_id on the other tools when the customer has more than one site.
- `tripleseat_search_events`: Search events. Search events (parties, meetings, catering orders) with their status, date, guest count, room, location and contacts. Filter by name, status, event date, overlap with a date range, location, creation/update date. Financial data is only included with show\_financial.
- `tripleseat_get_event`: Get event. One event by id, with its full details (rooms, setup times, guest count, contacts, booking).
- `tripleseat_search_bookings`: Search bookings. Search bookings (the parent record of one or more events) by text, status, date, location and creation/update date.
- `tripleseat_get_booking`: Get booking. One booking by id, with its events and details.
- `tripleseat_search_leads`: Search leads. Search leads (event inquiries) by name, status, email opt-in and creation date, newest first by default.
- `tripleseat_get_lead`: Get lead. One lead by id: contact details, requested event date/time, guest count, notes from the inquiry and source.
- `tripleseat_search_accounts`: Search accounts. Search accounts (companies / organisations that book events) by name and creation/update date.
- `tripleseat_get_account`: Get account. One account by id, with its details and contacts.
- `tripleseat_search_contacts`: Search contacts. Search contacts (people who book events) by name, account, email opt-in and creation/update date.
- `tripleseat_get_contact`: Get contact. One contact by id: name, email, phones, account and addresses.
- `tripleseat_list_rooms`: List rooms. List rooms (event spaces) with capacity, location and parent/child room relationships.
- `tripleseat_list_users`: List users. List the Tripleseat users of the account (name, email, role) so events and leads can be matched to their owners.
- `tripleseat_list_notes`: List notes. List the notes on an account, booking, contact, event or lead.

### Changes data (2)

- `tripleseat_create_lead`: Create lead. WRITE: create a new lead (event inquiry) in Tripleseat. It is added as a new record each time (repeating the call creates a duplicate); it cannot be undone from here. Set validate\_only to check the fields without saving.
- `tripleseat_add_note`: Add note. WRITE: add a note to an account, booking, contact, event or lead. Each call adds a new note (repeating it duplicates the note); existing notes are never changed.

### Your UsefulAPI plan (4)

- `tripleseat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tripleseat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tripleseat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tripleseat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tripleseat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tripleseat_cancel_subscription`: Cancel the paid plan. Cancel every paid Tripleseat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tripleseat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tripleseat in Claude or ChatGPT?

Check the events booked at a venue. Review the newest leads by status. Look up an account and its contacts. Check room capacity and bookings. Create a lead after checking for duplicates. Add a note to an event after a client call. See [what you can do](https://usefulapi.io/tripleseat/#uses) for the details.

### Is this an official Tripleseat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tripleseat. The server calls the Tripleseat API with your own Tripleseat access, so it sees only the data that your account can see.

### How do I connect Tripleseat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tripleseat by UsefulAPI** and the URL `https://tripleseat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Tripleseat** app's client ID and secret, then sign in and approve the access. Then turn on **Tripleseat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tripleseat https://tripleseat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tripleseat/#connect).

### How do I connect Tripleseat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tripleseat by UsefulAPI** and the URL `https://tripleseat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Tripleseat** app's client ID and secret, then sign in and approve the access. Then install **Tripleseat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tripleseat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Tripleseat API app (see [Before you connect](https://usefulapi.io/tripleseat/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Tripleseat account with API access and your own Tripleseat API app (its client ID and secret). See [Before you connect](https://usefulapi.io/tripleseat/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Tripleseat app's client ID and secret, then sign in with your Tripleseat account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tripleseat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tripleseat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Tripleseat at any time.

### Can the AI change my Tripleseat data?

Yes, if you approve it. 2 of the 16 Tripleseat tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tripleseat_usage_status` is free). They do not change the limits of the Tripleseat API, which still apply. Each subscription covers this Tripleseat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tripleseat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tripleseat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tripleseat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tripleseat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tripleseat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tripleseat MCP server page](https://usefulapi.io/tripleseat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
