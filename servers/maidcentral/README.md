# MaidCentral MCP server

> Read services, prices and open dates; create leads, quotes, bookings and notes in MaidCentral. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MaidCentral).

- Server URL: https://maidcentral.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/maidcentral/

## Connect MaidCentral to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MaidCentral by UsefulAPI, URL https://maidcentral.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MaidCentral%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmaidcentral.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http maidcentral https://maidcentral.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install maidcentral@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MaidCentral by UsefulAPI' https://maidcentral.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add maidcentral --url https://maidcentral.usefulapi.io/mcp`, then `codex mcp login maidcentral`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MaidCentral by UsefulAPI, URL https://maidcentral.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MaidCentral by UsefulAPI, URL https://maidcentral.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://maidcentral.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user username** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In MaidCentral, sign in as an Administrator and open **Company → Settings → General → Integrations**. Create an API user there. If you do not see the API User section, ask MaidCentral Support to enable it. Your credentials are used only to call the API for you and to derive a private account id.

## Example requests

- List the service types and frequencies we offer, then price a weekly standard clean for a 3-bedroom home.
- Create a lead for Jane Smith, 555-0100, postal code 29405, from the Google source.
- Which dates are open next week for a 3-hour deep clean?
- Add a note to the customer with email jane@example.com: prefers the side door.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MaidCentral server only.

## Tools (24)

### Read only (15)

- `maidcentral_list_scope_groups`: List scope groups. List service categories (scope groups) with their scopes of work and frequency ids. Start here: the ids feed quotes, pricing and bookings.
- `maidcentral_list_scopes`: List scopes of a scope group. List the scopes of work (and frequencies) of one scope group.
- `maidcentral_list_scope_frequencies`: List frequencies of a scope. List the frequency options (one-time, weekly, ...) of one scope.
- `maidcentral_list_questions`: List pricing questions for scopes. List the questions (home size, bedrooms, ...) and answer options for one or more scopes. Required questions must be answered in quotes and pricing.
- `maidcentral_list_rate_modifications`: List rate modifications. List the extras, discounts and other rate modifications available for a scope group.
- `maidcentral_list_available_dates`: List available job dates. List dates on which a quoted job of a given length or price can be booked for a scope group. Give hours or amount.
- `maidcentral_list_postal_codes`: List serviceable postal codes. List the postal codes the company serves, with their home zone.
- `maidcentral_list_customer_sources`: List customer sources. List customer (lead) sources.
- `maidcentral_list_billing_terms`: List billing terms. List billing terms usable when booking.
- `maidcentral_list_teams`: List teams. List teams that jobs can be scheduled to.
- `maidcentral_list_tags`: List tags. List tags with their category ids (lead tags = category 8, service set tags = 5, first job tags = 6).
- `maidcentral_list_note_types`: List note types. List note types (Email = 1, Note = 2, PhoneCall = 3, TextMessage = 4).
- `maidcentral_get_lead`: Get a lead. Get a lead by id: contact details, status, source, scope group and addresses.
- `maidcentral_get_quote`: Get a quote. Get a quote by id: status, addresses, and per-scope and per-frequency prices, hours and booked state.
- `maidcentral_calculate_price`: Calculate price. Calculate a price for scopes, frequencies, extras and question answers without creating a lead or quote. Stores nothing.

### Changes data (5)

- `maidcentral_create_or_update_lead`: Create or update a lead. WRITE: create a lead, or update one when lead\_id is given. The postal code must be in a home zone. By default MaidCentral may send the lead email, add the lead to campaigns and trigger webhooks: set send\_lead\_email, add\_to\_campaigns and trigger\_webhook to false to avoid that. Without allow\_duplicates, a matching contact links to the existing lead.
- `maidcentral_create_or_update_quote`: Create or update a quote. WRITE: create a quote for a lead (or update one when quote\_id is given) with service address, scopes, frequencies and question answers. Optionally emails the quote 5 minutes later (send\_quote\_email, default false).
- `maidcentral_book_quote`: Book a quote. WRITE: convert a quote into a customer and schedule the first job on first\_job\_date. Check dates with maidcentral\_list\_available\_dates first. Booking emails default to the vendor setting: set send\_booked\_email and send\_customer\_portal\_invite to false to stay silent.
- `maidcentral_create_note`: Create a note. WRITE: add a note (or logged email, call, text) to a quote, customer or employee. Give entity\_id with entity\_type\_id, or entity\_contact\_info (email or phone).
- `maidcentral_add_utm_data`: Add UTM data to a lead. WRITE: attach UTM campaign data to a lead or quote. Give lead\_id, email or phone.

### Your UsefulAPI plan (4)

- `maidcentral_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `maidcentral_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MaidCentral tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `maidcentral_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MaidCentral (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `maidcentral_cancel_subscription`: Cancel the paid plan. Cancel every paid MaidCentral subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run maidcentral\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MaidCentral in Claude or ChatGPT?

Price a clean for a new home. Check open dates for a job. Review a lead and its quote. Create a lead from a phone call. Quote a lead and book the first job. Log a note on a customer. See [what you can do](https://usefulapi.io/maidcentral/#uses) for the details.

### Is this an official MaidCentral product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MaidCentral. The server calls the MaidCentral API with your own MaidCentral access, so it sees only the data that your account can see.

### How do I connect MaidCentral to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MaidCentral by UsefulAPI** and the URL `https://maidcentral.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API user username** and **API user password**. Then turn on **MaidCentral by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http maidcentral https://maidcentral.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/maidcentral/#connect).

### How do I connect MaidCentral to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MaidCentral by UsefulAPI** and the URL `https://maidcentral.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API user username** and **API user password**. Then install **MaidCentral by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MaidCentral MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API user username** and **API user password**. See [Before you connect](https://usefulapi.io/maidcentral/#setup) for where to find them.

### Do I put my MaidCentral key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API user username** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MaidCentral credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MaidCentral API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MaidCentral.

### Can the AI change my MaidCentral data?

Yes, if you approve it. 5 of the 20 MaidCentral tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`maidcentral_usage_status` is free). They do not change the limits of the MaidCentral API, which still apply. Each subscription covers this MaidCentral server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `maidcentral_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `maidcentral_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `maidcentral_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MaidCentral tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `maidcentral_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MaidCentral MCP server page](https://usefulapi.io/maidcentral/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
