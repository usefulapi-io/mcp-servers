# Beekeeper MCP server

> Read streams, posts, users and groups, and publish posts and comments in Beekeeper. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Beekeeper).

- Server URL: https://beekeeper.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/beekeeper/

## Connect Beekeeper to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Beekeeper by UsefulAPI, URL https://beekeeper.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Beekeeper%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbeekeeper.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http beekeeper https://beekeeper.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install beekeeper@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Beekeeper by UsefulAPI' https://beekeeper.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add beekeeper --url https://beekeeper.usefulapi.io/mcp`, then `codex mcp login beekeeper`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Beekeeper by UsefulAPI, URL https://beekeeper.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Beekeeper by UsefulAPI, URL https://beekeeper.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://beekeeper.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beekeeper API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use an API access token from your Beekeeper admin dashboard. It is used only to call the Beekeeper API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Who joined our Beekeeper tenant this month, and which locations are they in?
- Show the latest posts in the Operations stream and how many comments each has.
- Post a reminder in the Safety stream that the shift briefing moves to 9:00.
- List the members of the Warehouse Team group who are group admins.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Beekeeper server only.

## Tools (21)

### Read only (15)

- `beekeeper_get_status`: Get my status. Get the authenticated account's status: unread chat messages, unread post notifications, and its settings. Good first call to check the connection.
- `beekeeper_list_users`: List users. List employees in the tenant. Search by name or email with q, or filter by group\_ids or org\_unit\_ids.
- `beekeeper_get_user`: Get a user. Get one user's details by user id, including custom fields.
- `beekeeper_find_user_by_email`: Find a user by email. Get the user with the given email address.
- `beekeeper_list_user_streams`: List a user's streams. List the streams (channels) a user can access.
- `beekeeper_list_streams`: List streams. List the streams (channels) in the tenant. Optionally only those under an org unit.
- `beekeeper_get_stream`: Get a stream. Get one stream by id.
- `beekeeper_list_stream_posts`: List posts in a stream. List posts in one stream, newest first by default. Filter by text (q) or labels, and page with before/after datetimes.
- `beekeeper_list_posts`: List posts. List posts from all streams the account can access, or fetch specific posts by id list. Page with before/after datetimes.
- `beekeeper_get_post`: Get a post. Get one post by id, with its latest comments (comment\_limit).
- `beekeeper_list_post_comments`: List post comments. List the comments on one post.
- `beekeeper_list_groups`: List groups. List groups (type GROUP) and teams (type TEAM) in the tenant. Search with q. Beekeeper API: GET /groups.
- `beekeeper_list_group_members`: List group members. List the members of one group, with admin flags.
- `beekeeper_list_org_units`: List org units. Get the root organizational unit (location tree) of the tenant. Set expand to true for the whole subtree.
- `beekeeper_list_org_unit_members`: List org unit members. List the users in one organizational unit (location). Search with q. Beekeeper API: GET /orgunits/{org\_unit\_id}/members.

### Changes data (2)

- `beekeeper_create_post`: Create a post. Publish a new post in a stream. Every stream member can see it at once. Use scheduled\_at (UTC, yyyy-mm-ddTHH:MM:SS) to publish later instead.
- `beekeeper_create_comment`: Comment on a post. Add a comment to a post, as the account. Every reader of the post can see it.

### Your UsefulAPI plan (4)

- `beekeeper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `beekeeper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Beekeeper tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `beekeeper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Beekeeper (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `beekeeper_cancel_subscription`: Cancel the paid plan. Cancel every paid Beekeeper subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run beekeeper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Beekeeper in Claude or ChatGPT?

Read the latest posts in a stream. Find a colleague and the streams they reach. See which members of a group are admins. Check the users of one location. Publish a shift reminder to a stream. See [what you can do](https://usefulapi.io/beekeeper/#uses) for the details.

### Is this an official Beekeeper product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Beekeeper. The server calls the Beekeeper API with your own Beekeeper access, so it sees only the data that your account can see.

### How do I connect Beekeeper to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Beekeeper by UsefulAPI** and the URL `https://beekeeper.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Beekeeper API access token**. Then turn on **Beekeeper by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http beekeeper https://beekeeper.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/beekeeper/#connect).

### How do I connect Beekeeper to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Beekeeper by UsefulAPI** and the URL `https://beekeeper.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Beekeeper API access token**. Then install **Beekeeper by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Beekeeper MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Beekeeper API access token**. See [Before you connect](https://usefulapi.io/beekeeper/#setup) for where to find it.

### Do I put my Beekeeper key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beekeeper API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Beekeeper credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Beekeeper API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Beekeeper.

### Can the AI change my Beekeeper data?

Yes, if you approve it. 2 of the 17 Beekeeper tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`beekeeper_usage_status` is free). They do not change the limits of the Beekeeper API, which still apply. Each subscription covers this Beekeeper server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `beekeeper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `beekeeper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `beekeeper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Beekeeper tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `beekeeper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Beekeeper MCP server page](https://usefulapi.io/beekeeper/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
