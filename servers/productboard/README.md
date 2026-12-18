# Productboard MCP server

> Read features, notes, teams and members; create notes and update entities in Productboard. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Productboard).

- Server URL: https://productboard.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/productboard/

## Connect Productboard to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Productboard by UsefulAPI, URL https://productboard.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Productboard%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fproductboard.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http productboard https://productboard.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install productboard@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Productboard by UsefulAPI' https://productboard.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add productboard --url https://productboard.usefulapi.io/mcp`, then `codex mcp login productboard`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Productboard by UsefulAPI, URL https://productboard.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Productboard by UsefulAPI, URL https://productboard.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://productboard.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Productboard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Productboard → **Settings → Integrations → Public APIs → Access Token** (API tokens need the Pro plan or higher). The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. Not affiliated with or endorsed by Productboard.

## Example requests

- How many features do we have in each status, and which status holds the most?
- Which features have the status Planned? Show the first page only.
- What feedback notes came in during the last two weeks?
- Create a text note titled "Ticket 42" with this support email as its content.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Productboard server only.

## Tools (18)

### Read only (12)

- `productboard_list_entities`: List entities. List product-management entities (products, components, features, subfeatures, initiatives, objectives, key results, releases, release groups) with filters. Paginated: pass page\_cursor from the reply to get the next page.
- `productboard_get_entity`: Get an entity. Get one entity with its fields and relationships.
- `productboard_get_entity_configuration`: Get entity filters and fields. Get the fields and filter parameters that one entity type supports (use it before filtering by a field that may not exist for that type).
- `productboard_list_entity_relationships`: List an entity's relationships. List the relationships of one entity, e.g. its parent, its children or the notes linked to it. Paginated.
- `productboard_list_notes`: List notes. List customer feedback notes (text notes and conversation notes) with filters and paging. Use page\_cursor from the reply for the next page.
- `productboard_get_note`: Get a note. Get one note with its content, tags and links.
- `productboard_list_members`: List members. List workspace members (people who own or work on entities). Paginated.
- `productboard_get_member`: Get a member. Get one workspace member.
- `productboard_list_teams`: List teams. List teams in the workspace. Paginated.
- `productboard_list_team_members`: List a team's members. List the members of one team. Paginated.
- `productboard_get_team`: Get a team. Get one team: its name and links. Its member list is a separate call (productboard\_list\_team\_members).
- `productboard_feature_status_report`: Feature status report. Count all features per status or per owner in ONE call, computed here: total features, the count and share of each status or owner, most features first. The share is a percent of the features that have a status (or owner); features without one are left out of the share and counted in left\_out. Reads every feature page (complete: false if the workspace is larger than the read cap). Productboard API: GET /v2/entities?type\[\]=feature. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (2)

- `productboard_create_note`: Create a text note. Create ONE text note (customer feedback) with a name and optional plain-text content. Creates a record; this server cannot delete it. Conversation notes are not created here (they need message parts).
- `productboard_update_entity`: Update an entity. Update the fields of ONE entity (simple values, e.g. {"name": "New name"}). Changes the record in Productboard.

### Your UsefulAPI plan (4)

- `productboard_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `productboard_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Productboard tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `productboard_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Productboard (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `productboard_cancel_subscription`: Cancel the paid plan. Cancel every paid Productboard subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run productboard\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Productboard in Claude or ChatGPT?

Count features by status or by owner. Find features with a given status. Review recent customer feedback. Add a text note from a support message. Rename or update a feature. See who belongs to which team. See [what you can do](https://usefulapi.io/productboard/#uses) for the details.

### Is this an official Productboard product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Productboard. The server calls the Productboard API with your own Productboard access, so it sees only the data that your account can see.

### How do I connect Productboard to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Productboard by UsefulAPI** and the URL `https://productboard.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Productboard API token**. Then turn on **Productboard by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http productboard https://productboard.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/productboard/#connect).

### How do I connect Productboard to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Productboard by UsefulAPI** and the URL `https://productboard.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Productboard API token**. Then install **Productboard by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Productboard MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Productboard API token**. See [Before you connect](https://usefulapi.io/productboard/#setup) for where to find it.

### Do I put my Productboard key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Productboard API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Productboard credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Productboard API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Productboard.

### Can the AI change my Productboard data?

Yes, if you approve it. 2 of the 14 Productboard tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`productboard_usage_status` is free). They do not change the limits of the Productboard API, which still apply. Each subscription covers this Productboard server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `productboard_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `productboard_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `productboard_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Productboard tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `productboard_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Productboard MCP server page](https://usefulapi.io/productboard/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
