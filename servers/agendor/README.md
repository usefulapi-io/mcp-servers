# Agendor MCP server

> Read people, organizations, deals and tasks; create records and move or close deals in Agendor. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Agendor).

- Server URL: https://agendor.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agendor/

## Connect Agendor to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Agendor by UsefulAPI, URL https://agendor.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Agendor%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagendor.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agendor https://agendor.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agendor@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Agendor by UsefulAPI' https://agendor.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agendor --url https://agendor.usefulapi.io/mcp`, then `codex mcp login agendor`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Agendor by UsefulAPI, URL https://agendor.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Agendor by UsefulAPI, URL https://agendor.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agendor.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agendor API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Agendor → **Menu → Integrações**. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which deals are still open in my main sales funnel, and what stage is each one in?
- Find the person named Ana Souza and show her organization and open tasks.
- Move the deal 'Website redesign' to the proposal stage.
- Mark deal 4521 as lost with the reason 'chose a competitor'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Agendor server only.

## Tools (23)

### Read only (13)

- `agendor_get_current_user`: Get the connected user. Return the Agendor user that owns the API token (name, email, role, active flag). Good first call to check the connection.
- `agendor_list_funnels`: List sales funnels. List the sales funnels (pipelines) in the account. Use the funnel id with the stage tools.
- `agendor_list_deal_stages`: List deal stages. List the stages of a sales funnel, with their sequence numbers. Use the sequence number as dealStage in the stage tools (it is not the stage id).
- `agendor_list_loss_reasons`: List loss reasons. List the reasons that can close a deal as lost. Use the id with agendor\_set\_deal\_status.
- `agendor_list_products`: List products. List the products in the catalogue, paginated.
- `agendor_list_people`: List people. Search and list people (contacts) with filters by name, email, organization, owner or last update date. Paginated.
- `agendor_get_person`: Get a person. Get one person by id, with contact details and organization.
- `agendor_list_organizations`: List organizations. Search and list organizations (companies) by name, CNPJ, email, owner or last update date. Paginated.
- `agendor_get_organization`: Get an organization. Get one organization by id, with contact details and address.
- `agendor_list_deals`: List deals. Search and list deals (sales opportunities) by title, status, stage, owner, linked person or organization, or update date. Paginated.
- `agendor_get_deal`: Get a deal. Get one deal by id: title, value, status, stage, owner and linked people or organization.
- `agendor_list_tasks`: List tasks. List tasks (follow-ups, calls, meetings) with filters by linked entity, completion and dates. Paginated. Without entityType + entityId, pass at least one lower bound (dueDateGt, finishedDateGt, updatedDateGt or createdDateGt); each window is at most 31 days (Agendor rule).
- `agendor_list_users`: List users. List the users of the account (id, name, email, active flag). Use the id as an owner filter in the list tools.

### Changes data (6)

- `agendor_create_person`: Create a person. Create a person (contact). Only name is required. Creates a record that stays in the account.
- `agendor_update_person`: Update a person. Update fields of one person. Send only the fields to change. Repeating the same update gives the same result.
- `agendor_create_organization`: Create an organization. Create an organization (company). Only name is required. Creates a record that stays in the account.
- `agendor_create_deal_for_person`: Create a deal for a person. Create a deal linked to one person. Only title and the person id are required. Creates a record that stays in the account.
- `agendor_move_deal_stage`: Move a deal to another stage. Move one deal to a stage of its funnel. dealStage is the stage sequence number from agendor\_list\_deal\_stages. Repeating the same move gives the same result.
- `agendor_set_deal_status`: Set a deal status. Set one deal to ongoing, won or lost. For lost, pass lossReason with an id from agendor\_list\_loss\_reasons. Repeating the same status gives the same result.

### Your UsefulAPI plan (4)

- `agendor_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agendor_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Agendor tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agendor_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Agendor (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agendor_cancel_subscription`: Cancel the paid plan. Cancel every paid Agendor subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agendor\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Agendor in Claude or ChatGPT?

Review the open deals of a funnel. Find a person and the deals linked to them. Review an organization and its tasks. Add a new person and organization. Open a deal and move it through the funnel. Close a deal as won or lost. See [what you can do](https://usefulapi.io/agendor/#uses) for the details.

### Is this an official Agendor product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Agendor. The server calls the Agendor API with your own Agendor access, so it sees only the data that your account can see.

### How do I connect Agendor to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Agendor by UsefulAPI** and the URL `https://agendor.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Agendor API token**. Then turn on **Agendor by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agendor https://agendor.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agendor/#connect).

### How do I connect Agendor to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Agendor by UsefulAPI** and the URL `https://agendor.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Agendor API token**. Then install **Agendor by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Agendor MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Agendor API token**. See [Before you connect](https://usefulapi.io/agendor/#setup) for where to find it.

### Do I put my Agendor key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agendor API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Agendor credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Agendor API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Agendor.

### Can the AI change my Agendor data?

Yes, if you approve it. 6 of the 19 Agendor tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agendor_usage_status` is free). They do not change the limits of the Agendor API, which still apply. Each subscription covers this Agendor server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agendor_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agendor_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agendor_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Agendor tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agendor_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Agendor MCP server page](https://usefulapi.io/agendor/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
