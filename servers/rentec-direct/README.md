# Rentec Direct MCP server

> List properties, tenants, leases and work orders; create work orders in Rentec Direct. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rentec Direct).

- Server URL: https://rentec-direct.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rentec-direct/

## Connect Rentec Direct to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rentec Direct by UsefulAPI, URL https://rentec-direct.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rentec%20Direct%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frentec-direct.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rentec-direct https://rentec-direct.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rentec-direct@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rentec Direct by UsefulAPI' https://rentec-direct.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rentec-direct --url https://rentec-direct.usefulapi.io/mcp`, then `codex mcp login rentec-direct`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rentec Direct by UsefulAPI, URL https://rentec-direct.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rentec Direct by UsefulAPI, URL https://rentec-direct.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rentec-direct.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentec Direct API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Rentec Direct → **Settings → Utilities → API Keys**. Give it only the read or write permissions you need. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my properties are vacant right now?
- List the open work orders for 12 Elm Street and their status.
- Show the leases that end in the next 60 days.
- Create a work order for a leaking tap at property 42 with priority 2.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rentec Direct server only.

## Tools (21)

### Read only (16)

- `rentecdirect_ping`: Check connection. Check that the API key works. Returns the Rentec Direct user id and company the key belongs to.
- `rentecdirect_list_properties`: List properties. List properties with address, rent, deposit, owner and occupancy. Filter to occupied or vacant properties.
- `rentecdirect_get_property`: Get a property. Get one property by its integer id, including its renters and subunits.
- `rentecdirect_get_property_marketing`: Get property marketing info. Get the marketing (listing ad) information of one property: description, lease terms, bedrooms, bathrooms, square feet, year built, appliances, date available, contact line, amenity flags (pets, smokers, washer/dryer, garage, air conditioning, wheelchair access, 55+) and the list of marketing photos (file ids). Returns no tenant, owner, note or account data. not\_available\_from\_api lists what the Rentec Direct API does not provide. View a photo with rentecdirect\_get\_marketing\_photo.
- `rentecdirect_get_marketing_photo`: View a marketing photo. View one marketing photo of a property, so you can see the unit. Only files in the property's marketing photo list (rentecdirect\_get\_property\_marketing) are opened; other files of the account are refused. Returns a JPEG/PNG/GIF/WebP photo as image content (up to 3 MB; files up to 10 MB are read). Changes nothing. Rentec Direct API: GET /properties/{id}?marketing=true, then GET /files/{id}?download=true.
- `rentecdirect_list_tenants`: List tenants. List tenants with contact details and balance. Requires the read:tenants permission.
- `rentecdirect_get_tenant`: Get a tenant. Get one tenant by its id (renter\_id), including properties and balance.
- `rentecdirect_list_leases`: List leases. List leases with move-in and move-out dates, lease term, recurring rent and balances.
- `rentecdirect_get_lease`: Get a lease. Get one lease by its id (lease\_id).
- `rentecdirect_list_work_orders`: List work orders. List maintenance work orders with status, property, vendor, priority and cost. Status codes: OpenU (unassigned), OpenA (assigned), Parts, Work, Finalized, Closed.
- `rentecdirect_get_work_order`: Get a work order. Get one work order by its id (workorder\_id), with notes.
- `rentecdirect_list_transactions`: List transactions. List ledger transactions (payments, charges, expenses) with amount, category, property and date. Results are paged, 300 per page.
- `rentecdirect_list_owners`: List owners. List property owners with contact details and balance.
- `rentecdirect_get_owner`: Get an owner. Get one owner by its id (owner\_id).
- `rentecdirect_list_vendors`: List vendors. List vendors (contractors and service providers) with contact details and rate.
- `rentecdirect_get_vendor`: Get a vendor. Get one vendor by its id (vendor\_id).

### Changes data (1)

- `rentecdirect_create_work_order`: Create a work order. Create a maintenance work order for a property. This writes a new record to the account. Optional: tenant, vendor, status, priority 1-5, cost. Does not send e-mail.

### Your UsefulAPI plan (4)

- `rentecdirect_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rentecdirect_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rentec Direct tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rentecdirect_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rentec Direct (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rentecdirect_cancel_subscription`: Cancel the paid plan. Cancel every paid Rentec Direct subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rentecdirect\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rentec Direct in Claude or ChatGPT?

Find vacant properties and their rent. Review leases that end soon. Check open maintenance work orders. Log a maintenance request as a work order. Check tenant and owner balances. See [what you can do](https://usefulapi.io/rentec-direct/#uses) for the details.

### Is this an official Rentec Direct product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rentec Direct. The server calls the Rentec Direct API with your own Rentec Direct access, so it sees only the data that your account can see.

### How do I connect Rentec Direct to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rentec Direct by UsefulAPI** and the URL `https://rentec-direct.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rentec Direct API key**. Then turn on **Rentec Direct by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rentec-direct https://rentec-direct.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rentec-direct/#connect).

### How do I connect Rentec Direct to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rentec Direct by UsefulAPI** and the URL `https://rentec-direct.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rentec Direct API key**. Then install **Rentec Direct by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rentec Direct MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rentec Direct API key**. See [Before you connect](https://usefulapi.io/rentec-direct/#setup) for where to find it.

### Do I put my Rentec Direct key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentec Direct API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rentec Direct credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rentec Direct API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rentec Direct.

### Can the AI change my Rentec Direct data?

Yes, if you approve it. 1 of the 17 Rentec Direct tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rentecdirect_usage_status` is free). They do not change the limits of the Rentec Direct API, which still apply. Each subscription covers this Rentec Direct server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rentecdirect_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rentecdirect_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rentecdirect_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rentec Direct tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rentecdirect_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rentec Direct MCP server page](https://usefulapi.io/rentec-direct/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
