# Nuclino MCP server

> Read teams, workspaces and items, and create, update or trash items in Nuclino. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nuclino).

- Server URL: https://nuclino.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nuclino/

## Connect Nuclino to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nuclino by UsefulAPI, URL https://nuclino.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nuclino%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnuclino.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nuclino https://nuclino.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nuclino@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nuclino by UsefulAPI' https://nuclino.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nuclino --url https://nuclino.usefulapi.io/mcp`, then `codex mcp login nuclino`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nuclino by UsefulAPI, URL https://nuclino.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nuclino by UsefulAPI, URL https://nuclino.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nuclino.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nuclino API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Nuclino → **profile settings → API keys**. The key has the same access as your Nuclino user. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the workspaces in my Nuclino team.
- Find the onboarding collection in our General workspace and show its child pages.
- Read the current content of our deployment runbook item.
- Create a new item called Sprint 12 retro in the Product workspace.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nuclino server only.

## Tools (16)

### Read only (8)

- `nuclino_list_teams`: List teams. List the Nuclino teams the API key's user belongs to. Start here to find a team\_id.
- `nuclino_get_team`: Get a team. Get one Nuclino team by id.
- `nuclino_list_workspaces`: List workspaces. List Nuclino workspaces, optionally only those in one team. Each workspace has its top-level childIds.
- `nuclino_get_workspace`: Get a workspace. Get one Nuclino workspace by id, including its custom fields and top-level childIds.
- `nuclino_list_workspace_items`: List items in a workspace. List the items and collections of one workspace. The list has no content: call nuclino\_get\_item for the Markdown.
- `nuclino_list_team_items`: List items in a team. List the items and collections of one team, across its workspaces. The list has no content: call nuclino\_get\_item for the Markdown.
- `nuclino_get_item`: Get an item. Get one item or collection by id, including its Markdown content, fields, contentVersion and child ids.
- `nuclino_list_item_versions`: List item versions. List the saved versions of an item, newest first. The list has no content; it shows each version's title, number and authors.

### Changes data (4)

- `nuclino_create_item_in_workspace`: Create an item in a workspace. Create an item or collection at the top level of a workspace. Content is Markdown (max 100 KB per request). Nuclino API: POST /v0/items with workspaceId.
- `nuclino_create_item_in_collection`: Create an item in a collection. Create an item or collection inside an existing collection. Content is Markdown (max 100 KB per request). Nuclino API: POST /v0/items with parentId.
- `nuclino_update_item`: Update an item. Change an item's title, content or fields. Pass at least one of title, content or fields. content REPLACES the whole Markdown: read it first with nuclino\_get\_item.
- `nuclino_delete_item`: Move an item to trash. Move an item or collection to the workspace trash (recoverable in Nuclino). Collections take their children with them.

### Your UsefulAPI plan (4)

- `nuclino_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nuclino_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nuclino tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nuclino_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nuclino (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nuclino_cancel_subscription`: Cancel the paid plan. Cancel every paid Nuclino subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nuclino\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nuclino in Claude or ChatGPT?

Find a page in a workspace and read it. Check an item's history before you change it. Create a new item or collection. Update an item's content, title or fields. Move outdated items to the trash. See [what you can do](https://usefulapi.io/nuclino/#uses) for the details.

### Is this an official Nuclino product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nuclino. The server calls the Nuclino API with your own Nuclino access, so it sees only the data that your account can see.

### How do I connect Nuclino to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nuclino by UsefulAPI** and the URL `https://nuclino.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nuclino API key**. Then turn on **Nuclino by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nuclino https://nuclino.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nuclino/#connect).

### How do I connect Nuclino to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nuclino by UsefulAPI** and the URL `https://nuclino.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nuclino API key**. Then install **Nuclino by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nuclino MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nuclino API key**. See [Before you connect](https://usefulapi.io/nuclino/#setup) for where to find it.

### Do I put my Nuclino key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nuclino API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nuclino credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nuclino API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nuclino.

### Can the AI change my Nuclino data?

Yes, if you approve it. 4 of the 12 Nuclino tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nuclino_usage_status` is free). They do not change the limits of the Nuclino API, which still apply. Each subscription covers this Nuclino server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nuclino_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nuclino_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nuclino_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nuclino tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nuclino_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nuclino MCP server page](https://usefulapi.io/nuclino/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
