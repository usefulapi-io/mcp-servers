# Canny MCP server

> List posts, votes and customers, and create posts, comments and status changes in Canny. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Canny).

- Server URL: https://canny.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/canny/

## Connect Canny to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Canny by UsefulAPI, URL https://canny.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Canny%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcanny.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http canny https://canny.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install canny@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Canny by UsefulAPI' https://canny.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add canny --url https://canny.usefulapi.io/mcp`, then `codex mcp login canny`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Canny by UsefulAPI, URL https://canny.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Canny by UsefulAPI, URL https://canny.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://canny.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Canny secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Canny company settings (the secret API key). It is sent only to Canny's API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which feature requests have the most votes this month?
- Show every post on the Feature Requests board that is still open.
- Move the post about SSO to planned and tell the voters.
- Which companies asked for the export feature, and what is their MRR?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Canny server only.

## Tools (21)

### Read only (14)

- `canny_list_boards`: List boards. List every feedback board in the Canny workspace (for example Feature Requests). Start here to get board ids for other tools.
- `canny_retrieve_board`: Get a board. Get one board: name, post count, privacy and URL.
- `canny_list_categories`: List categories. List categories, optionally for one board.
- `canny_list_tags`: List tags. List tags, optionally for one board.
- `canny_list_groups`: List groups. List customer groups (segments of companies or users). Cursor-paged.
- `canny_list_posts`: List posts. List feedback posts (feature requests) with status, score and comment count. Filter by board, author, company, tags, status or search text. Canny API: POST /api/v1/posts/list (skip pagination).
- `canny_retrieve_post`: Get a post. Get one feedback post with its details, status, score, tags, ETA and roadmaps.
- `canny_list_comments`: List comments. List portal comments, optionally for one post, board, author or company. Cursor-paged.
- `canny_list_votes`: List votes. List votes, newest first. Filter by post, board, user or company. Cursor-paged.
- `canny_list_status_changes`: List status changes. List post status changes (for example open to planned), newest first. Cursor-paged.
- `canny_list_users`: List users. List end-users in the workspace. Cursor-paged.
- `canny_retrieve_user`: Get a user. Get one end-user by Canny id, your own user id, or email. Give exactly one.
- `canny_list_companies`: List companies. List companies (customer accounts) with name, domain, MRR and custom fields. Search by name or segment. Cursor-paged.
- `canny_list_changelog_entries`: List changelog entries. List changelog entries (release notes): draft, scheduled or published, with type new, improved or fixed.

### Changes data (3)

- `canny_create_post`: Create a post. Create a new feedback post on a board, as a user (author\_id). It is visible to other users of the portal.
- `canny_change_post_status`: Change a post's status. Set a post's status, for example 'planned' or 'complete'. Logged under the admin who changes it (changer\_id). Setting the same status again changes nothing.
- `canny_create_comment`: Add a comment to a post. Add a portal comment to a post, as a user (author\_id). Set internal=true for an admin-only comment.

### Your UsefulAPI plan (4)

- `canny_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `canny_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Canny tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `canny_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Canny (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `canny_cancel_subscription`: Cancel the paid plan. Cancel every paid Canny subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run canny\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Canny in Claude or ChatGPT?

Rank the most-voted feature requests. Trace the status history of a post. Review the companies behind a request. Post a feature request for a user. Move a post to planned. Comment on a post or add an internal note. See [what you can do](https://usefulapi.io/canny/#uses) for the details.

### Is this an official Canny product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Canny. The server calls the Canny API with your own Canny access, so it sees only the data that your account can see.

### How do I connect Canny to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Canny by UsefulAPI** and the URL `https://canny.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Canny secret API key**. Then turn on **Canny by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http canny https://canny.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/canny/#connect).

### How do I connect Canny to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Canny by UsefulAPI** and the URL `https://canny.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Canny secret API key**. Then install **Canny by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Canny MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Canny secret API key**. See [Before you connect](https://usefulapi.io/canny/#setup) for where to find it.

### Do I put my Canny key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Canny secret API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Canny credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Canny API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Canny.

### Can the AI change my Canny data?

Yes, if you approve it. 3 of the 17 Canny tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`canny_usage_status` is free). They do not change the limits of the Canny API, which still apply. Each subscription covers this Canny server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `canny_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `canny_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `canny_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Canny tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `canny_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Canny MCP server page](https://usefulapi.io/canny/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
