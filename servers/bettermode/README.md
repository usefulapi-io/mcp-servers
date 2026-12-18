# Bettermode MCP server

> Read Bettermode community spaces, members and posts; full-text search across your community. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bettermode).

- Server URL: https://bettermode.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bettermode/

## Connect Bettermode to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bettermode by UsefulAPI, URL https://bettermode.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bettermode%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbettermode.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bettermode https://bettermode.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bettermode@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bettermode by UsefulAPI' https://bettermode.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bettermode --url https://bettermode.usefulapi.io/mcp`, then `codex mcp login bettermode`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bettermode by UsefulAPI, URL https://bettermode.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bettermode by UsefulAPI, URL https://bettermode.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bettermode.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bettermode access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Generate an app / admin access token from your Bettermode community admin (**Settings → Apps / API**). Note Bettermode access tokens expire (~30 days by default). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many members does our community have, and who joined most recently?
- What are the newest posts in our community?
- Search the community for posts that mention 'refund'.
- List all our spaces with their names and what each one is for.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Bettermode server only.

## Tools (12)

### Read only (8)

- `bettermode_get_network`: Get network. Get top-level info about the Bettermode community ("network") this token belongs to — id, name, primary domain/subdomain, status, creation date, and total member count. No arguments. Bettermode GraphQL query: network.
- `bettermode_list_spaces`: List spaces. List spaces (the containers for posts — e.g. discussions, Q&A, articles) in the community, with pagination. Optionally filter by name (`query`), order (`orderBy`, a SpaceListOrderByEnum value), and reverse the order. Returns edges\[\].node plus pageInfo and totalCount. Bettermode GraphQL query: spaces.
- `bettermode_get_space`: Get space. Get a single space by its `id` OR its `slug` (provide exactly one). Returns the space's name, slug, description, type, creation date, and member/post counts. Bettermode GraphQL query: space.
- `bettermode_list_members`: List members. List members of the community, with pagination. Optionally filter by a search term (`query`, matches name/username/email), by role (`roleIds`), order (`orderBy`), and reverse. Returns edges\[\].node (with role) plus pageInfo and totalCount. Bettermode GraphQL query: members.
- `bettermode_get_member`: Get member. Get a single community member by their `id`. Returns name, username, email, status, creation date, role, and tagline. Bettermode GraphQL query: member.
- `bettermode_list_posts`: List posts. List posts across the community, with pagination. Optionally scope to one or more spaces (`spaceIds`), order (`orderBy`, passed through as a plain string), and reverse. Returns edges\[\].node (title, shortContent, space, owner) plus pageInfo and totalCount. Bettermode GraphQL query: posts.
- `bettermode_get_post`: Get post. Get a single post by its `id`. Returns title, shortContent, creation date, space, owner (member), and reaction/reply counts. Bettermode GraphQL query: post.
- `bettermode_search`: Search. Full-text search across the community (members, spaces, posts, …). Provide a `query` term; results come back grouped by entity type, each hit with id, title, subtitle, content, url, and entityId. Bettermode GraphQL query: search.

### Your UsefulAPI plan (4)

- `bettermode_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bettermode_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bettermode tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bettermode_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bettermode (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bettermode_cancel_subscription`: Cancel the paid plan. Cancel every paid Bettermode subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bettermode\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bettermode in Claude or ChatGPT?

Check community size and basic details. Find a member by name, username or email. Review the newest posts in the spaces. Search the community for a topic. List the spaces and what each one holds. See [what you can do](https://usefulapi.io/bettermode/#uses) for the details.

### Is this an official Bettermode product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bettermode. The server calls the Bettermode API with your own Bettermode access, so it sees only the data that your account can see.

### How do I connect Bettermode to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bettermode by UsefulAPI** and the URL `https://bettermode.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bettermode access token**. Then turn on **Bettermode by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bettermode https://bettermode.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bettermode/#connect).

### How do I connect Bettermode to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bettermode by UsefulAPI** and the URL `https://bettermode.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bettermode access token**. Then install **Bettermode by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bettermode MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bettermode access token**. See [Before you connect](https://usefulapi.io/bettermode/#setup) for where to find it.

### Do I put my Bettermode key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bettermode access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bettermode credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bettermode API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bettermode.

### Can the AI change my Bettermode data?

All 8 Bettermode tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bettermode_usage_status` is free). They do not change the limits of the Bettermode API, which still apply. Each subscription covers this Bettermode server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bettermode_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bettermode_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bettermode_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bettermode tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bettermode_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bettermode MCP server page](https://usefulapi.io/bettermode/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
