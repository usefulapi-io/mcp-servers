# Publer MCP server

> Read posts, accounts, media and analytics; schedule posts or save drafts in Publer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Publer).

- Server URL: https://publer.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/publer/

## Connect Publer to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Publer by UsefulAPI, URL https://publer.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Publer%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpubler.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http publer https://publer.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install publer@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Publer by UsefulAPI' https://publer.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add publer --url https://publer.usefulapi.io/mcp`, then `codex mcp login publer`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Publer by UsefulAPI, URL https://publer.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Publer by UsefulAPI, URL https://publer.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://publer.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Publer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Publer → **Settings → API & Webhooks → API Key** (Business or Enterprise plan). Give it the scopes you need: workspaces, accounts, posts, media and analytics. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which posts are scheduled for next week, and on which accounts?
- Show the best times to post on our Instagram account for the last 90 days.
- Schedule a draft for LinkedIn tomorrow at 9:00 UTC, but do not publish it yet.
- Which post got the most engagement last month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Publer server only.

## Tools (24)

### Read only (19)

- `publer_get_current_user`: Get the current user. Get the Publer user that owns the API key: name, email and first name. Good first call to confirm the key works.
- `publer_list_workspaces`: List workspaces. List the Publer workspaces this API key can access: id, name, plan and members. Use a workspace id here as the workspace for every other call.
- `publer_get_workspace`: Get a workspace. Get one workspace by id: name, plan, owner and members.
- `publer_list_accounts`: List social accounts. List the social accounts connected to the workspace: id, provider (facebook, instagram, linkedin, ...), name and type. Account ids are needed for posts and analytics.
- `publer_get_account`: Get a social account. Get one connected social account by id, with its privacy settings.
- `publer_list_posts`: List posts. List posts in the workspace, filtered by state, date range, account, post type or text. Returns posts with their networks, accounts, schedule and state, plus paging totals.
- `publer_get_post`: Get a post. Get one post by id: content, networks, accounts, schedule, state and, if asked, its analytics.
- `publer_get_job_status`: Get a job status. Check an asynchronous job: a scheduled post batch (job\_id from publer\_schedule\_posts) or a media upload. Returns the job status and its payload. The status alone does not prove the posts went live: read the payload for results or errors.
- `publer_list_labels`: List labels. List the workspace labels (tags used to group posts), or only the labels of one type.
- `publer_list_media`: List media. List media in the workspace library: photos, videos and GIFs with id, name, path (URL) and thumbnails. Media ids are used when scheduling photo and video posts.
- `publer_get_media`: Get a media item. Get one media item by id: type, name, caption, path (URL) and thumbnails.
- `publer_list_media_folders`: List media folders. List the media folders at the top level, or inside one parent folder.
- `publer_list_analytics_charts`: List analytics charts. List the analytics charts Publer offers for an account type, with the chart ids that publer\_get\_analytics\_chart\_data takes.
- `publer_get_analytics_chart_data`: Get analytics chart data. Get the data of one or more analytics charts for an account over a date range. Chart ids come from publer\_list\_analytics\_charts.
- `publer_get_post_insights`: Get post insights. Get the insights (engagement and reach) of an account's posts in a date range, with sorting and paging.
- `publer_get_best_times`: Get best times to post. Get the best times to post for an account, from its past engagement in a date range.
- `publer_get_hashtag_insights`: Get hashtag insights. Get the performance of hashtags used on an account in a date range, with sorting and paging.
- `publer_get_member_analytics`: Get team member analytics. Get publishing activity per workspace member in a date range, optionally for one account.
- `publer_list_competitors`: List competitors. List the competitor accounts tracked for an account, with their ids for the competitor filters.

### Changes data (1)

- `publer_schedule_posts`: Schedule posts. Schedule one or more posts on the chosen social accounts. Use state 'draft' to save without publishing. A scheduled post goes live on its networks at scheduled\_at: confirm the content, accounts and time first. Returns a job\_id: poll publer\_get\_job\_status until it is completed.

### Your UsefulAPI plan (4)

- `publer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `publer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Publer tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `publer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Publer (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `publer_cancel_subscription`: Cancel the paid plan. Cancel every paid Publer subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run publer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Publer in Claude or ChatGPT?

Check what is scheduled and on which accounts. Find the best times to post on an account. Compare engagement and reach of an account's posts. Check hashtag results and team publishing activity. Save a draft post with a library photo. See [what you can do](https://usefulapi.io/publer/#uses) for the details.

### Is this an official Publer product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Publer. The server calls the Publer API with your own Publer access, so it sees only the data that your account can see.

### How do I connect Publer to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Publer by UsefulAPI** and the URL `https://publer.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Publer API key**. Then turn on **Publer by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http publer https://publer.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/publer/#connect).

### How do I connect Publer to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Publer by UsefulAPI** and the URL `https://publer.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Publer API key**. Then install **Publer by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Publer MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Publer API key**. See [Before you connect](https://usefulapi.io/publer/#setup) for where to find it.

### Do I put my Publer key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Publer API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Publer credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Publer API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Publer.

### Can the AI change my Publer data?

Yes, if you approve it. 1 of the 20 Publer tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`publer_usage_status` is free). They do not change the limits of the Publer API, which still apply. Each subscription covers this Publer server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `publer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `publer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `publer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Publer tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `publer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Publer MCP server page](https://usefulapi.io/publer/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
