# AlterEstate MCP server

> Search contacts, deals and listings, move deals through stages, and send leads in AlterEstate. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AlterEstate).

- Server URL: https://alterestate.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/alterestate/

## Connect AlterEstate to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AlterEstate by UsefulAPI, URL https://alterestate.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AlterEstate%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Falterestate.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http alterestate https://alterestate.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install alterestate@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AlterEstate by UsefulAPI' https://alterestate.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add alterestate --url https://alterestate.usefulapi.io/mcp`, then `codex mcp login alterestate`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AlterEstate by UsefulAPI, URL https://alterestate.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AlterEstate by UsefulAPI, URL https://alterestate.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://alterestate.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AlterEstate account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Account token: call POST https://secure.alterestate.com/api/v1/login/ with your username and password, then copy the **token** field from the response. Your password is never asked for here. Public token (optional, for listing and agent reads): AlterEstate → **Settings → Public API Token**, administrators only. Tokens are used only to call the AlterEstate API for you.

## Example requests

- Which deals are open in the sales pipeline, and what stage is each one in?
- Find the contacts who asked about apartments in Piantini and list their phone numbers.
- Show the available listings under 300,000 USD with three bedrooms.
- Move the deal for Ana Martinez to the Negotiation stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AlterEstate server only.

## Tools (23)

### Read only (14)

- `alterestate_list_contacts`: List contacts. List CRM contacts one page at a time, searchable by name, email or phone, filterable by agent, tag, type and creation date. Returns count, next and results.
- `alterestate_get_contact`: Get a contact. Get one contact with notes, custom fields, contact type and the full profile.
- `alterestate_list_deals`: List deals. List deals one page at a time, filterable by status, pipeline, stage, agent, contact, value and dates. Pass include\_fields to add data such as pipeline, agent\_read or linked\_properties.
- `alterestate_get_deal`: Get a deal. Get one deal with its contacts, properties, stage and custom fields.
- `alterestate_list_pipelines`: List pipelines. List the deal pipelines of the account. Read the uid to filter deals or stages.
- `alterestate_list_stages`: List stages. List the stages of a pipeline, in order. Read the uid before you move a deal to a stage.
- `alterestate_list_round_robins`: List round robins. List the round-robin lead distribution rules of the account.
- `alterestate_search_properties`: Search properties. Search the agency's published property listings, one page at a time, by city, sector, type, price, rooms and area. Needs the public token. AlterEstate: GET /api/v1/properties/filter/ (aetoken header).
- `alterestate_get_property`: Get a property. Get one listing's full detail: prices, areas, amenities, photos and agents. Long descriptions may contain HTML. Needs the public token.
- `alterestate_list_agents`: List agents. List the active agents shown on the public listings. Needs the public token. AlterEstate: GET /api/v1/agents/ (aetoken header).
- `alterestate_list_amenities`: List amenities. List the amenity ids used by listings and by the amenity filter.
- `alterestate_list_custom_fields`: List custom fields. List the custom-field schema of the account, for example for contacts, deals or leads.
- `alterestate_list_cities`: List cities. List the cities of a country, with ids for the property filters. No token needed.
- `alterestate_list_sectors`: List sectors. List the sectors (neighborhoods) of a city, with ids for the property filters. No token needed.

### Changes data (5)

- `alterestate_create_contact`: Create a contact. Create a CRM contact. full\_name is required; email and phone are optional. The token's user is assigned when related is omitted.
- `alterestate_update_contact`: Update a contact. Change fields on one contact. Send only the fields to change.
- `alterestate_update_deal`: Update a deal. Change fields on one deal, for example its stage, status, agent, budget or notes. A stage must belong to the deal's current pipeline (see alterestate\_list\_stages).
- `alterestate_send_lead`: Send a lead. Create a lead in the CRM from a form or a portal. full\_name, phone and email are required. Optional property\_uid links the listing.
- `alterestate_update_property`: Update a property. Change fields on one listing, for example its status (mark sold), prices or website visibility. Only the listing in the uid changes. amenities replaces the whole list.

### Your UsefulAPI plan (4)

- `alterestate_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `alterestate_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AlterEstate tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `alterestate_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AlterEstate (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `alterestate_cancel_subscription`: Cancel the paid plan. Cancel every paid AlterEstate subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run alterestate\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AlterEstate in Claude or ChatGPT?

Review the open deals in the sales pipeline. Move a deal to another stage. Find contacts by name, email or phone. Search published listings by area and price. Add a lead from a web form. Mark a listing as sold. See [what you can do](https://usefulapi.io/alterestate/#uses) for the details.

### Is this an official AlterEstate product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AlterEstate. The server calls the AlterEstate API with your own AlterEstate access, so it sees only the data that your account can see.

### How do I connect AlterEstate to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AlterEstate by UsefulAPI** and the URL `https://alterestate.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AlterEstate account token**. Then turn on **AlterEstate by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http alterestate https://alterestate.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/alterestate/#connect).

### How do I connect AlterEstate to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AlterEstate by UsefulAPI** and the URL `https://alterestate.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AlterEstate account token**. Then install **AlterEstate by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AlterEstate MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AlterEstate account token**. See [Before you connect](https://usefulapi.io/alterestate/#setup) for where to find it.

### Do I put my AlterEstate key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AlterEstate account token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AlterEstate credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AlterEstate API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AlterEstate.

### Can the AI change my AlterEstate data?

Yes, if you approve it. 5 of the 19 AlterEstate tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`alterestate_usage_status` is free). They do not change the limits of the AlterEstate API, which still apply. Each subscription covers this AlterEstate server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `alterestate_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `alterestate_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `alterestate_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AlterEstate tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `alterestate_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AlterEstate MCP server page](https://usefulapi.io/alterestate/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
