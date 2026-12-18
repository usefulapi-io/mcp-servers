# Sleekplan MCP server

> Read feedback posts, votes and changelog; create posts, comments, votes and drafts in Sleekplan. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sleekplan).

- Server URL: https://sleekplan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sleekplan/

## Connect Sleekplan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sleekplan by UsefulAPI, URL https://sleekplan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sleekplan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsleekplan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sleekplan https://sleekplan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sleekplan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sleekplan by UsefulAPI' https://sleekplan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sleekplan --url https://sleekplan.usefulapi.io/mcp`, then `codex mcp login sleekplan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sleekplan by UsefulAPI, URL https://sleekplan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sleekplan by UsefulAPI, URL https://sleekplan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sleekplan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sleekplan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Sleekplan → **Settings → Developer**. The key carries the permissions of the workspace member who owns it. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What are the top 10 feedback posts by votes this month?
- Post a comment on the 'dark mode' request saying it is planned for Q1.
- Create a changelog draft announcing the new CSV export.
- Which end-users have unread notifications?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sleekplan server only.

## Tools (22)

### Read only (13)

- `sleekplan_list_posts`: List feedback posts. List feedback posts in the workspace, with filters for category, status, owner, segment, tags and search. Sorted by trend by default.
- `sleekplan_get_post`: Get a feedback post. Retrieve one feedback post by id, with its status, category, votes and description.
- `sleekplan_list_post_comments`: List comments on a post. List comments on one feedback post, oldest or newest first.
- `sleekplan_list_post_votes`: List votes on a post. List the votes on one feedback post.
- `sleekplan_get_post_meta`: Get post metadata. Get the custom metadata key-value pairs stored on one feedback post.
- `sleekplan_list_users`: List end-users. List the end-users (customers) of the workspace, with search and segment filters.
- `sleekplan_get_user`: Get an end-user. Retrieve one end-user (customer) by id.
- `sleekplan_get_user_notifications_count`: Get unread notification count. Get the number of unread notifications for one end-user.
- `sleekplan_list_updates`: List changelog updates. List changelog updates, filterable by category, status (published, scheduled, draft) and search.
- `sleekplan_get_update`: Get a changelog update. Retrieve one changelog update by id.
- `sleekplan_list_update_satisfaction`: List satisfaction responses for an update. List the satisfaction (reaction) responses recorded for one changelog update.
- `sleekplan_list_satisfaction`: List satisfaction responses. List workspace-wide satisfaction responses, filterable by group key, segment and date range.
- `sleekplan_list_nps_responses`: List NPS responses. List Net Promoter Score (NPS) responses, filterable by segment and date range.

### Changes data (5)

- `sleekplan_create_post`: Create a feedback post. Create a feedback post in a category. Visible to customers once created. Optionally create it on behalf of an end-user (user).
- `sleekplan_update_post`: Update a feedback post. Change fields of one feedback post: title, description, category, status, effort, owner, visibility (is\_active) or merge target. Each given field overwrites the current value; is\_active=false hides the post and merge\_id merges it into another.
- `sleekplan_create_comment`: Comment on a feedback post. Add a comment to one feedback post. public=false makes it visible only to team members. Optionally comment as an end-user (user\_id).
- `sleekplan_set_vote`: Set a vote on a feedback post. Upvote (1), downvote (-1) or remove the vote (0) on one feedback post, for the team or for an end-user (user\_id).
- `sleekplan_create_update`: Create a changelog update. Create a changelog update. Saved as a draft unless draft=false. Never emails subscribers and never shows an in-app announcement.

### Your UsefulAPI plan (4)

- `sleekplan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sleekplan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sleekplan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sleekplan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sleekplan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sleekplan_cancel_subscription`: Cancel the paid plan. Cancel every paid Sleekplan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sleekplan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sleekplan in Claude or ChatGPT?

Find feedback posts by category, status or tag. Read the votes and comments on a request. Reply to a feedback post. Create a feedback post or change its status. Draft a changelog update. See [what you can do](https://usefulapi.io/sleekplan/#uses) for the details.

### Is this an official Sleekplan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sleekplan. The server calls the Sleekplan API with your own Sleekplan access, so it sees only the data that your account can see.

### How do I connect Sleekplan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sleekplan by UsefulAPI** and the URL `https://sleekplan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sleekplan API key**. Then turn on **Sleekplan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sleekplan https://sleekplan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sleekplan/#connect).

### How do I connect Sleekplan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sleekplan by UsefulAPI** and the URL `https://sleekplan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sleekplan API key**. Then install **Sleekplan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sleekplan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sleekplan API key**. See [Before you connect](https://usefulapi.io/sleekplan/#setup) for where to find it.

### Do I put my Sleekplan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sleekplan API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sleekplan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sleekplan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sleekplan.

### Can the AI change my Sleekplan data?

Yes, if you approve it. 5 of the 18 Sleekplan tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sleekplan_usage_status` is free). They do not change the limits of the Sleekplan API, which still apply. Each subscription covers this Sleekplan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sleekplan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sleekplan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sleekplan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sleekplan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sleekplan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sleekplan MCP server page](https://usefulapi.io/sleekplan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
