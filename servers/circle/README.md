# Circle MCP server

> Read spaces, posts, members and events; create posts and comments in Circle. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Circle).

- Server URL: https://circle.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/circle/

## Connect Circle to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Circle by UsefulAPI, URL https://circle.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Circle%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcircle.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http circle https://circle.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install circle@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Circle by UsefulAPI' https://circle.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add circle --url https://circle.usefulapi.io/mcp`, then `codex mcp login circle`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Circle by UsefulAPI, URL https://circle.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Circle by UsefulAPI, URL https://circle.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://circle.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Circle Admin API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Circle → **Settings → Developers → API tokens**, type **Admin V1 or V2**. The community must be on the Business plan or above. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which posts did we publish in the Announcements space this week?
- Show me the member with the email address jane@example.com and their member tags.
- List the events in our community starting in the next 14 days.
- Draft a welcome post in the Introductions space and keep it as a draft.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Circle server only.

## Tools (25)

### Read only (19)

- `circle_get_community`: Get community. Get the community that the API token belongs to: name, slug, access settings and feature toggles.
- `circle_list_spaces`: List spaces. List the community's spaces (channels). Filter by space group or space type.
- `circle_get_space`: Get space. Get one space by id.
- `circle_list_space_members`: List space members. List the members of one space, optionally by status.
- `circle_list_space_groups`: List space groups. List the community's space groups (folders of spaces).
- `circle_list_posts`: List posts. List posts, optionally in one space or space group, filtered by status or text. Use status 'published' for live posts.
- `circle_get_post`: Get post. Get one post by id, with its body and counts.
- `circle_list_comments`: List comments. List comments, optionally on one post or in one space.
- `circle_get_comment`: Get comment. Get one comment by id.
- `circle_list_members`: List members. List community members, optionally by status.
- `circle_get_member`: Get member. Get one community member by id.
- `circle_search_member`: Search member by email. Find one community member by exact email address.
- `circle_list_member_tags`: List member tags. List member tags (labels on members).
- `circle_list_access_groups`: List access groups. List access groups (member sets that unlock content).
- `circle_list_events`: List events. List events, optionally in one space or in a date range.
- `circle_get_event`: Get event. Get one event by id.
- `circle_list_topics`: List topics. List topics (tags for posts).
- `circle_list_workflows`: List workflows. List the community's automation workflows and their status.
- `circle_list_course_lessons`: List course lessons. List course lessons, optionally in one course space or section.

### Changes data (2)

- `circle_create_post`: Create post. Create a basic post in a basic-type space. Each paragraph becomes one Tiptap paragraph. The status defaults to 'draft'. Pass 'published' to publish now, or 'scheduled' with published\_at.
- `circle_create_comment`: Create comment. Add a comment to a post, or a reply when parent\_comment\_id is given. The comment is written as the token's user. The body is HTML text.

### Your UsefulAPI plan (4)

- `circle_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `circle_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Circle tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `circle_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Circle (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `circle_cancel_subscription`: Cancel the paid plan. Cancel every paid Circle subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run circle\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Circle in Claude or ChatGPT?

Review the published posts in a space. Find a member by e-mail and check tags. List upcoming events. Create a post as a draft or publish it. Reply to a post or comment. Check access groups and workflows. See [what you can do](https://usefulapi.io/circle/#uses) for the details.

### Is this an official Circle product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Circle. The server calls the Circle API with your own Circle access, so it sees only the data that your account can see.

### How do I connect Circle to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Circle by UsefulAPI** and the URL `https://circle.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Circle Admin API token**. Then turn on **Circle by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http circle https://circle.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/circle/#connect).

### How do I connect Circle to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Circle by UsefulAPI** and the URL `https://circle.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Circle Admin API token**. Then install **Circle by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Circle MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Circle Admin API token**. See [Before you connect](https://usefulapi.io/circle/#setup) for where to find it.

### Do I put my Circle key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Circle Admin API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Circle credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Circle API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Circle.

### Can the AI change my Circle data?

Yes, if you approve it. 2 of the 21 Circle tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`circle_usage_status` is free). They do not change the limits of the Circle API, which still apply. Each subscription covers this Circle server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `circle_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `circle_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `circle_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Circle tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `circle_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Circle MCP server page](https://usefulapi.io/circle/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
