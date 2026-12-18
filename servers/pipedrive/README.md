# Pipedrive MCP server

> Read deals, persons, organizations, activities and pipelines; create and update CRM records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pipedrive).

- Server URL: https://pipedrive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pipedrive/

## Connect Pipedrive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pipedrive by UsefulAPI, URL https://pipedrive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pipedrive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpipedrive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pipedrive https://pipedrive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pipedrive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pipedrive by UsefulAPI' https://pipedrive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pipedrive --url https://pipedrive.usefulapi.io/mcp`, then `codex mcp login pipedrive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pipedrive by UsefulAPI, URL https://pipedrive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pipedrive by UsefulAPI, URL https://pipedrive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pipedrive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pipedrive API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Pipedrive → **Personal preferences → API**. The company domain is optional and only routes you to the right API host. Your credentials are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which open deals are in the negotiation stage, and what are they worth?
- Show everything we have on Acme Ltd: contacts, deals and notes.
- Show our unfinished sales activities and their due dates.
- Add a note to the Acme Ltd deal saying they asked for a revised quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Pipedrive server only.

## Tools (23)

### Read only (15)

- `pipedrive_list_deals`: List deals. List deals, optionally filtered by filter/owner/person/org/pipeline/stage/status and sorted.
- `pipedrive_get_deal`: Get deal. Get a single deal by its id.
- `pipedrive_search_deals`: Search deals. Search deals by term across selected fields.
- `pipedrive_list_persons`: List persons. List persons (contacts), optionally filtered by filter/owner/org and sorted.
- `pipedrive_get_person`: Get person. Get a single person (contact) by its id.
- `pipedrive_search_persons`: Search persons. Search persons (contacts) by term across selected fields.
- `pipedrive_list_organizations`: List organizations. List organizations, optionally filtered by filter/owner and sorted.
- `pipedrive_get_organization`: Get organization. Get a single organization by its id.
- `pipedrive_search_organizations`: Search organizations. Search organizations by term across selected fields.
- `pipedrive_list_activities`: List activities. List activities (tasks/events), optionally filtered by filter/owner/deal/person/org/done/updated\_since.
- `pipedrive_list_pipelines`: List pipelines. List all pipelines.
- `pipedrive_list_stages`: List stages. List stages, optionally restricted to a single pipeline.
- `pipedrive_search_items`: Search items. Global search across multiple item types (deals, persons, organizations, products, leads, files, etc.).
- `pipedrive_get_current_user`: Get current user. Get the authenticated user's profile (name, email, company, locale, timezone).
- `pipedrive_list_notes`: List notes. List notes, optionally filtered by user/deal/person/org/lead. Uses v1 (v2 has no notes endpoint) with start+limit pagination.

### Changes data (4)

- `pipedrive_create_deal`: Create deal. Create a new deal. `title` is required; link it to a person/org/pipeline/stage/owner as needed.
- `pipedrive_create_person`: Create person. Create a new person (contact). `name` is required; `email`/`phone` are convenience strings mapped to Pipedrive's structured emails/phones arrays.
- `pipedrive_create_activity`: Create activity. Create a new activity (task/event). `subject` is required; link it to a deal/person/org and set type/date/time as needed.
- `pipedrive_add_note`: Add note. Add a note, linked to at least one of a deal/person/organization/lead. `content` is required (HTML or plain text). Uses v1 (v2 has no notes endpoint).

### Your UsefulAPI plan (4)

- `pipedrive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pipedrive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pipedrive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pipedrive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pipedrive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pipedrive_cancel_subscription`: Cancel the paid plan. Cancel every paid Pipedrive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pipedrive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pipedrive in Claude or ChatGPT?

Review open deals by pipeline stage. Get the full picture of a customer. Find unfinished activities and due dates. Add a new deal or contact. Log a note or schedule an activity. Search across deals, people and more. See [what you can do](https://usefulapi.io/pipedrive/#uses) for the details.

### Is this an official Pipedrive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pipedrive. The server calls the Pipedrive API with your own Pipedrive access, so it sees only the data that your account can see.

### How do I connect Pipedrive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pipedrive by UsefulAPI** and the URL `https://pipedrive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pipedrive API token**. Then turn on **Pipedrive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pipedrive https://pipedrive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pipedrive/#connect).

### How do I connect Pipedrive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pipedrive by UsefulAPI** and the URL `https://pipedrive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pipedrive API token**. Then install **Pipedrive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pipedrive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pipedrive API token**. See [Before you connect](https://usefulapi.io/pipedrive/#setup) for where to find it.

### Do I put my Pipedrive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pipedrive API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pipedrive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pipedrive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pipedrive.

### Can the AI change my Pipedrive data?

Yes, if you approve it. 4 of the 19 Pipedrive tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pipedrive_usage_status` is free). They do not change the limits of the Pipedrive API, which still apply. Each subscription covers this Pipedrive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pipedrive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pipedrive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pipedrive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pipedrive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pipedrive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pipedrive MCP server page](https://usefulapi.io/pipedrive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
