# Planable MCP server

> Read posts, pages and metrics; create post drafts, comments and media in Planable. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Planable).

- Server URL: https://planable.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/planable/

## Connect Planable to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Planable by UsefulAPI, URL https://planable.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Planable%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplanable.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http planable https://planable.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install planable@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Planable by UsefulAPI' https://planable.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add planable --url https://planable.usefulapi.io/mcp`, then `codex mcp login planable`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Planable by UsefulAPI, URL https://planable.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Planable by UsefulAPI, URL https://planable.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://planable.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Planable Public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A company Owner or Admin creates it in Planable → **Company settings → API tokens** (Pro or Enterprise plan). Choose Read or Write scope and the workspaces it may use. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which posts are scheduled for next week on our Instagram page?
- Create a draft post for tomorrow with this text and send it to approval.
- What are the metrics for our LinkedIn page over the last 30 days?
- List the campaigns that are still planned in our workspace.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Planable server only.

## Tools (23)

### Read only (13)

- `planable_list_workspaces`: List workspaces. List the workspaces this token can access, with their timezone, approval settings and labels. Start here to get a workspaceId.
- `planable_list_pages`: List connected pages. List the social pages (accounts) connected to a workspace, with their network and id. Use the page ids in planable\_list\_posts and planable\_create\_post.
- `planable_get_page_metrics`: Get page metrics. Get follower and engagement metrics for one connected page over a date range (up to 90 results per call).
- `planable_list_members`: List workspace members. List the members of a workspace (name, role and id). Use a member id as an approver in planable\_request\_post\_approval.
- `planable_list_posts`: List posts. List posts in a workspace, optionally filtered by page, campaign, scheduled or created date range. Returns status, approval state, scheduled time and text.
- `planable_get_post`: Get a post. Get one post with its text, media, labels, scheduled time, status and approval details.
- `planable_get_post_metrics`: Get post metrics. Get the engagement metrics of one published post.
- `planable_list_post_comments`: List post comments. List the internal comments on one post (team discussion, not public comments).
- `planable_list_campaigns`: List campaigns. List the campaigns of a workspace, optionally by status.
- `planable_get_campaign`: Get a campaign. Get one campaign with its dates, status, description and links.
- `planable_list_labels`: List labels. List the labels of a workspace. Use label names in planable\_create\_post.
- `planable_list_media`: List media. List the media uploads in a workspace library (images and videos, with their ids and URLs).
- `planable_get_media`: Get a media upload. Get one media upload by id, with its status and URL.

### Changes data (6)

- `planable_create_post`: Create a post draft. Create a post draft in a workspace. The post follows the workspace approval settings: it is not published by this call. Give pageIds or pageId to choose the connected pages.
- `planable_update_post`: Update a post. Change the text, schedule, labels, media, first comment or campaign of an existing post. Approval fields cannot be set here.
- `planable_request_post_approval`: Request post approval. Send a post to approvers in its workspace approval flow. This does not approve the post.
- `planable_add_post_comment`: Add a post comment. Add an internal comment to a post, or reply to one comment. Clients see it only when the post is not team-only.
- `planable_create_label`: Create a label. Create a coloured label in a workspace.
- `planable_upload_media`: Upload media from URLs. Upload 1 to 20 public image or video URLs into a workspace media library. Each file is limited to about 100 MB.

### Your UsefulAPI plan (4)

- `planable_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `planable_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Planable tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `planable_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Planable (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `planable_cancel_subscription`: Cancel the paid plan. Cancel every paid Planable subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run planable\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Planable in Claude or ChatGPT?

Review the scheduled posts of a page. Check the metrics of a page. Draft a post and send it to approvers. Upload media and create a label. Discuss a draft with the team. See [what you can do](https://usefulapi.io/planable/#uses) for the details.

### Is this an official Planable product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Planable. The server calls the Planable API with your own Planable access, so it sees only the data that your account can see.

### How do I connect Planable to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Planable by UsefulAPI** and the URL `https://planable.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Planable Public API token**. Then turn on **Planable by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http planable https://planable.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/planable/#connect).

### How do I connect Planable to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Planable by UsefulAPI** and the URL `https://planable.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Planable Public API token**. Then install **Planable by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Planable MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Planable Public API token**. See [Before you connect](https://usefulapi.io/planable/#setup) for where to find it.

### Do I put my Planable key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Planable Public API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Planable credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Planable API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Planable.

### Can the AI change my Planable data?

Yes, if you approve it. 6 of the 19 Planable tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`planable_usage_status` is free). They do not change the limits of the Planable API, which still apply. Each subscription covers this Planable server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `planable_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `planable_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `planable_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Planable tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `planable_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Planable MCP server page](https://usefulapi.io/planable/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
