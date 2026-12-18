# IDX Broker MCP server

> Read IDX Broker leads, agents, listings and MLS data; create and update leads and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by IDX Broker).

- Server URL: https://idx-broker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/idx-broker/

## Connect IDX Broker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name IDX Broker by UsefulAPI, URL https://idx-broker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=IDX%20Broker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fidx-broker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http idx-broker https://idx-broker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install idx-broker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'IDX Broker by UsefulAPI' https://idx-broker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add idx-broker --url https://idx-broker.usefulapi.io/mcp`, then `codex mcp login idx-broker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name IDX Broker by UsefulAPI, URL https://idx-broker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name IDX Broker by UsefulAPI, URL https://idx-broker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://idx-broker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **IDX Broker access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in IDX Broker under **Home → Access Control** (create a key if there is none). The key is 22 characters. Your account allows 300 (Lite) or 500 (Platinum) API accesses per key per hour, and every tool call uses at least one; a dedicated key keeps your other integrations from competing. Your key is used only to call the IDX Broker API on your behalf; it is never shown to anyone.

## Example requests

- Which new leads signed up in the last 24 hours?
- Show me everything lead 4512 viewed and searched for.
- Add a note to lead 4512: asked for a showing on Saturday.
- List my featured listings with their prices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this IDX Broker server only.

## Tools (31)

### Read only (24)

- `idx_get_account_info`: Get account info. The IDX Broker client account this access key belongs to: company and contact details and account settings (access keys and passwords are never returned). The reply also shows how many of the key's hourly API accesses are used.
- `idx_get_account_type`: Get account type. The IDX Broker plan of the account (Lite or Platinum). It sets the hourly API limit: 300 accesses per key on Lite, 500 on Platinum.
- `idx_list_agents`: List agents. Agents on a multi-user IDX Broker account (id, name, office, contact details, category, language, login dates). Filter by one field or by a time window.
- `idx_list_offices`: List offices. Offices on a multi-user IDX Broker account. Filter by one field or by a time window.
- `idx_list_leads`: List leads. List the account's leads (website registrants) with contact details, status, agent owner, and last viewed listings and searches. A reply holds up to 500 leads; pass offset to page on and look for pagination information in the reply. Filter by a time window on signup, edit, login or activity date. Uses one of the key's hourly API accesses.
- `idx_get_lead`: Get lead. One lead by id with its details, last 5 viewed listings and searches, and the total number of listings viewed.
- `idx_list_lead_notes`: List lead notes. Notes on a lead, or one note when note\_id is given.
- `idx_list_lead_searches`: List lead saved searches. Saved property searches of a lead (or one search when search\_id is given), with the results URL of each.
- `idx_list_lead_saved_properties`: List lead saved properties. Properties a lead saved (or one when property\_id is given).
- `idx_get_lead_traffic`: Get lead traffic. Website traffic history of one lead: date, page, referrer and IP of each visit (at most 5,000 rows per request; use interval/offset/limit to narrow it).
- `idx_list_featured_listings`: List featured listings. The account's featured (active) listings with address, price, status, photos and agent. Only the account's own listings are returned, never general MLS data.
- `idx_list_sold_pending_listings`: List sold and pending listings. The account's sold and pending listings, that is those removed from the MLS feed.
- `idx_list_off_market_listings`: List off-market listings. The account's off-market listings.
- `idx_list_supplemental_listings`: List supplemental listings. The account's supplemental (non-MLS) listings with a basic set of fields.
- `idx_list_saved_links`: List saved links. Saved links (pre-built property search pages) of the account with id, name and URL.
- `idx_get_saved_link_count`: Count properties of a saved link. The total number of properties a saved link currently matches.
- `idx_list_widgets`: List widgets. The JavaScript widgets on the account with id, name, URL and options.
- `idx_get_widget`: Get widget. One JavaScript widget with its settings.
- `idx_list_system_links`: List system links. The system pages of the account's site (search, featured, contact...) with name, id and URL, which can be linked to directly.
- `idx_list_approved_mls`: List approved MLSs. The MLSs approved for display on the account, with their IDX ids (such as a001) and names. Use the id in the other MLS tools.
- `idx_get_mls_age`: Get MLS data age. When an MLS feed was last downloaded and processed and when its images were last gathered (UTC).
- `idx_list_mls_property_types`: List MLS property types. Property types of an MLS with the IDX type id, the MLS name, the parent type and subtypes.
- `idx_list_mls_search_fields`: List MLS search fields. The fields of an MLS that can be searched under MLS rules: field name, display name and the property types they belong to.
- `idx_list_mls_locations`: List MLS cities, counties or postal codes. Cities, counties or postal codes present in an MLS's data, with ids and a count of occurrences. Filter fields: cities = cityID, cityName, stateAbrv, mlsPtID; counties = countyID, countyName, stateAbrv, mlsPtID; postalcodes = id, stateAbrv, mlsPtID.

### Changes data (3)

- `idx_create_lead`: Create lead. WRITE: creates a new lead in the IDX Broker account (and may trigger the account's own lead notifications). Needs a correctly formatted email with a valid MX record; IDX rejects bad addresses with a server error. Extra fields go in `fields` by their IDX name, as seen on a lead returned by idx\_get\_lead. Returns the new lead id.
- `idx_add_lead_note`: Add lead note. WRITE: adds a note to a lead (visible to the account's agents). Returns the new note id.
- `idx_update_lead`: Update lead. WRITE: changes fields of an existing lead; the given values replace the stored ones. Only pass what must change. Field names are the IDX lead field names as seen on a lead returned by idx\_get\_lead (for example firstName, lastName, email, phone, status).

### Your UsefulAPI plan (4)

- `idx_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `idx_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the IDX Broker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `idx_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for IDX Broker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `idx_cancel_subscription`: Cancel the paid plan. Cancel every paid IDX Broker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run idx\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with IDX Broker in Claude or ChatGPT?

Find new leads and see what they viewed. Review a lead's saved searches, properties and visits. List your featured, sold or off-market listings. Check your MLS feeds and searchable data. Add a lead or update an existing one. Add a note to a lead. See [what you can do](https://usefulapi.io/idx-broker/#uses) for the details.

### Is this an official IDX Broker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by IDX Broker. The server calls the IDX Broker API with your own IDX Broker access, so it sees only the data that your account can see.

### How do I connect IDX Broker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **IDX Broker by UsefulAPI** and the URL `https://idx-broker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **IDX Broker access key**. Then turn on **IDX Broker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http idx-broker https://idx-broker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/idx-broker/#connect).

### How do I connect IDX Broker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **IDX Broker by UsefulAPI** and the URL `https://idx-broker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **IDX Broker access key**. Then install **IDX Broker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted IDX Broker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **IDX Broker access key**. See [Before you connect](https://usefulapi.io/idx-broker/#setup) for where to find it.

### Do I put my IDX Broker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **IDX Broker access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my IDX Broker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the IDX Broker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in IDX Broker.

### Can the AI change my IDX Broker data?

Yes, if you approve it. 3 of the 27 IDX Broker tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`idx_usage_status` is free). They do not change the limits of the IDX Broker API, which still apply. Each subscription covers this IDX Broker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `idx_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `idx_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `idx_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a IDX Broker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `idx_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [IDX Broker MCP server page](https://usefulapi.io/idx-broker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
