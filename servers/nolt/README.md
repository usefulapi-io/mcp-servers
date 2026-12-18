# Nolt MCP server

> Read board posts, votes and comments; create posts, comments and votes in Nolt. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Nolt).

- Server URL: https://nolt.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nolt/

## Connect Nolt to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Nolt by UsefulAPI, URL https://nolt.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Nolt%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnolt.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nolt https://nolt.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nolt@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Nolt by UsefulAPI' https://nolt.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nolt --url https://nolt.usefulapi.io/mcp`, then `codex mcp login nolt`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Nolt by UsefulAPI, URL https://nolt.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Nolt by UsefulAPI, URL https://nolt.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nolt.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nolt board API key**, **Nolt region**, **SSO type** and **SSO ID of the acting user**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Nolt → your board → **Settings → APIs**. Use a write-enabled key to create posts, comments or votes. The SSO type and SSO ID name the board user the assistant acts as. The key is used only to call the Nolt API on your behalf.

## Example requests

- What are the top-voted open feature requests on our board?
- Show the newest posts and how many comments each has.
- Search the board for posts that mention 'export'.
- Post a new feature request titled 'Dark mode' with a short description.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Nolt server only.

## Tools (17)

### Read only (10)

- `nolt_get_board`: Get board. Get the feedback board that the API key belongs to: id, name, description, locale, roadmap flag and team members. Good first call. Nolt GraphQL query: board.
- `nolt_list_users`: List users. List all users of the board with name, SSO id, SSO type and whether the user is an API user. Email addresses are not returned. Nolt GraphQL query: users.
- `nolt_get_user`: Get user. Get one board user by SSO id: name, bio, SSO type and API-user flag. Email addresses are not returned. Nolt GraphQL query: user.
- `nolt_list_statuses`: List statuses. List the board's post statuses (custom and system) with id, name, colour and type. Use these to read post status. Nolt GraphQL query: listStatuses.
- `nolt_list_posts`: List posts. List feedback posts on the board, with optional sort (TRENDING, TOP, NEWEST, COMPLETED) and filters. Filter by status or custom field. Returns vote and comment counts. Nolt GraphQL query: posts.
- `nolt_get_post`: Get post. Get one post by id: title, excerpt, status, counts, board and a page of its comments. Use nolt\_list\_post\_votes for votes. Nolt GraphQL query: post.
- `nolt_search_posts`: Search posts. Search posts on the board by text, with ordering and paging. Returns matches with counts and the total hit count. Nolt GraphQL query: searchPosts.
- `nolt_list_post_votes`: List post votes. List the votes of one post (UP, DOWN or CANCEL) with paging. Returns no votes when the board keeps its voters private. Nolt GraphQL query: post.votes.
- `nolt_get_comment`: Get comment. Get one comment by id: text, author, like count and the post it belongs to. Nolt GraphQL query: comment.
- `nolt_list_changelogs`: List changelogs. List changelog entries of the board. Published entries return for any key; drafts need an owner, admin or moderator SSO identity. Nolt GraphQL query: changelogs.

### Changes data (3)

- `nolt_create_post`: Create post. Publish a new feedback post on the board as the acting SSO user. The post is public if the board is public. Needs a write-enabled API key. Nolt GraphQL mutation: createPost.
- `nolt_create_comment`: Create comment. Add a comment to a post as the acting SSO user. Needs a write-enabled API key. Nolt GraphQL mutation: createComment.
- `nolt_vote_post`: Vote on post. Set the acting SSO user's vote on a post: UP, DOWN, or CANCEL to remove it. Repeating the same call changes nothing. Needs a write-enabled API key. Nolt GraphQL mutation: votePost.

### Your UsefulAPI plan (4)

- `nolt_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nolt_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Nolt tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nolt_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Nolt (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nolt_cancel_subscription`: Cancel the paid plan. Cancel every paid Nolt subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nolt\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Nolt in Claude or ChatGPT?

Find the top-voted feature requests. Read a post with its comments and votes. Check post statuses and board users. Publish a new feature request. Comment on a post and vote for it. See [what you can do](https://usefulapi.io/nolt/#uses) for the details.

### Is this an official Nolt product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Nolt. The server calls the Nolt API with your own Nolt access, so it sees only the data that your account can see.

### How do I connect Nolt to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Nolt by UsefulAPI** and the URL `https://nolt.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Nolt board API key**, **Nolt region**, **SSO type** and **SSO ID of the acting user**. Then turn on **Nolt by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nolt https://nolt.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nolt/#connect).

### How do I connect Nolt to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Nolt by UsefulAPI** and the URL `https://nolt.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Nolt board API key**, **Nolt region**, **SSO type** and **SSO ID of the acting user**. Then install **Nolt by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Nolt MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Nolt board API key**, **Nolt region**, **SSO type** and **SSO ID of the acting user**. See [Before you connect](https://usefulapi.io/nolt/#setup) for where to find them.

### Do I put my Nolt key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Nolt board API key**, **Nolt region**, **SSO type** and **SSO ID of the acting user**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Nolt credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Nolt API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Nolt.

### Can the AI change my Nolt data?

Yes, if you approve it. 3 of the 13 Nolt tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nolt_usage_status` is free). They do not change the limits of the Nolt API, which still apply. Each subscription covers this Nolt server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nolt_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nolt_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nolt_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Nolt tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nolt_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Nolt MCP server page](https://usefulapi.io/nolt/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
