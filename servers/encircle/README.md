# Encircle MCP server

> Read property claims, rooms, moisture readings and photos, and add notes in Encircle. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Encircle).

- Server URL: https://encircle.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/encircle/

## Connect Encircle to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Encircle by UsefulAPI, URL https://encircle.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Encircle%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fencircle.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http encircle https://encircle.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install encircle@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Encircle by UsefulAPI' https://encircle.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add encircle --url https://encircle.usefulapi.io/mcp`, then `codex mcp login encircle`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Encircle by UsefulAPI, URL https://encircle.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Encircle by UsefulAPI, URL https://encircle.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://encircle.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Encircle API bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Encircle under your account's **API** settings. Your token is used only to call the Encircle API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which property claims were opened this month, and who is the policyholder on each?
- Show the moisture readings for the kitchen in claim 12345 and whether they reached the dry standard.
- List the dehumidifier readings for claim 12345 from the last visit.
- Add a note to claim 12345 summarising today's site visit.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Encircle server only.

## Tools (17)

### Read only (12)

- `encircle_list_organizations`: List organizations. List the Encircle organizations this API key can see. Run this first to confirm the connection and to see the organization ids.
- `encircle_list_property_claims`: List property claims. List property claims (insurance losses) visible to this key, newest first by default. Filter by the assignment, contractor or insurer identifier, or by policyholder name. Returns a page and a cursor.after value for the next page.
- `encircle_get_property_claim`: Get a property claim. Get one property claim: policyholder, address, date and type of loss, insurer, policy number, estimates and the permalink to the Encircle web page.
- `encircle_list_structures`: List structures. List the structures (buildings or areas) of a property claim. Use the structure ids with encircle\_list\_rooms.
- `encircle_list_rooms`: List rooms. List the rooms of one structure in a property claim. Use the room ids to filter the moisture and dehumidifier readings.
- `encircle_list_media`: List claim media. List the photos, videos and other files attached to a property claim, with download URIs, labels, creator and capture time.
- `encircle_list_material_readings`: List moisture readings. List the material (moisture) readings of a property claim: moisture content, dry standard, temperature, meter and the room.
- `encircle_list_dehumidifier_readings`: List dehumidifier readings. List the dehumidifier readings of a property claim: temperature, relative and specific humidity, the equipment and the room.
- `encircle_list_claim_notes`: List claim notes. List the notes on a property claim, with title, Markdown text, creator and creation time.
- `encircle_list_equipment`: List equipment. List the drying equipment of the organization and its child organizations (air movers, dehumidifiers, air scrubbers, dryers, heaters): type, spec id, manufacturer, model, serial number, asset tag, rental and retired flags, and where it is placed now (claim, structure and room ids). Pass organization\_id to count only one organization. Filter also by type, retired state or the claim it is placed in. Returns a page and a cursor.after value for the next page.
- `encircle_list_equipment_specs`: List equipment specifications. List equipment specifications (models): type, manufacturer, model, Xactimate charge code, voltage, amperage, CFM, HEPA and carbon filter counts, AHAM pints per day. Match them to equipment by equipment\_spec\_id. Returns a page and a cursor.after value for the next page.
- `encircle_list_equipment_placements`: List claim equipment placements. List the equipment placements of a property claim: equipment id, structure and room ids, time added and time removed (empty while it is still placed), disposable equipment details and the creator. Returns a page and a cursor.after value for the next page.

### Changes data (1)

- `encircle_create_claim_note`: Create a claim note. Create a new note on a property claim. Adds a note; it does not edit or delete existing notes. Give a title, Markdown text, or both.

### Your UsefulAPI plan (4)

- `encircle_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `encircle_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Encircle tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `encircle_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Encircle (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `encircle_cancel_subscription`: Cancel the paid plan. Cancel every paid Encircle subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run encircle\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Encircle in Claude or ChatGPT?

Find a property claim and read its details. Review moisture and dehumidifier readings by room. Find the photos and files of a claim. Add a site visit note to a claim. See [what you can do](https://usefulapi.io/encircle/#uses) for the details.

### Is this an official Encircle product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Encircle. The server calls the Encircle API with your own Encircle access, so it sees only the data that your account can see.

### How do I connect Encircle to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Encircle by UsefulAPI** and the URL `https://encircle.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Encircle API bearer token**. Then turn on **Encircle by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http encircle https://encircle.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/encircle/#connect).

### How do I connect Encircle to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Encircle by UsefulAPI** and the URL `https://encircle.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Encircle API bearer token**. Then install **Encircle by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Encircle MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Encircle API bearer token**. See [Before you connect](https://usefulapi.io/encircle/#setup) for where to find it.

### Do I put my Encircle key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Encircle API bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Encircle credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Encircle API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Encircle.

### Can the AI change my Encircle data?

Yes, if you approve it. 1 of the 13 Encircle tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`encircle_usage_status` is free). They do not change the limits of the Encircle API, which still apply. Each subscription covers this Encircle server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `encircle_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `encircle_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `encircle_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Encircle tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `encircle_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Encircle MCP server page](https://usefulapi.io/encircle/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
