# Ayrshare MCP server

> Publish and schedule posts, read history and analytics, and delete posts or comments in Ayrshare. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ayrshare).

- Server URL: https://ayrshare.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ayrshare/

## Connect Ayrshare to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ayrshare by UsefulAPI, URL https://ayrshare.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ayrshare%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fayrshare.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ayrshare https://ayrshare.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ayrshare@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ayrshare by UsefulAPI' https://ayrshare.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ayrshare --url https://ayrshare.usefulapi.io/mcp`, then `codex mcp login ayrshare`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ayrshare by UsefulAPI, URL https://ayrshare.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ayrshare by UsefulAPI, URL https://ayrshare.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ayrshare.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ayrshare API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in the Ayrshare dashboard, on the **API Key** page (Primary Profile). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone. Profile key and X keys are optional.

## Example requests

- Publish this announcement to LinkedIn and Facebook at 9:00 UTC tomorrow.
- Which of our posts from last week got the most impressions on Instagram?
- Show the comments on our latest YouTube video post.
- How many posts have we used this month, and what is our quota?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ayrshare server only.

## Tools (17)

### Read only (9)

- `ayrshare_get_user`: Get profile details. Get the profile this connection uses: linked social accounts, title, and the monthly post count and quota (monthlyPostCount, monthlyPostQuota).
- `ayrshare_list_profiles`: List User Profiles. List the User Profiles of the account (Business plan). Use a profile's profileKey as the Profile key to act for it.
- `ayrshare_get_post`: Get post. Get one post sent through Ayrshare by its Ayrshare Post ID, with per-network status.
- `ayrshare_list_history`: List post history. List posts sent through Ayrshare, newest first. Filter by date range, networks (OR logic), or status. Use lastDays for a quick window.
- `ayrshare_get_history_post`: Get post history by ID. Get the history of one post by its Ayrshare Post ID. Set searchAllPosts to also match posts made outside Ayrshare.
- `ayrshare_list_platform_history`: List history for one network. List posts on one social network, including posts made outside Ayrshare. Page with the next cursor from the last reply.
- `ayrshare_get_post_analytics`: Get post analytics. Get real-time likes, impressions, views, and reactions for one Ayrshare post, per network.
- `ayrshare_get_social_analytics`: Get social account analytics. Get follower and engagement analytics for the linked social accounts on the chosen networks.
- `ayrshare_list_comments`: List comments on a post. List comments on a post by Ayrshare Post ID (or the network's post ID with searchPlatformId true).

### Changes data (4)

- `ayrshare_create_post`: Publish or schedule a post. PUBLISHES to the chosen social accounts now, or schedules it when scheduleDate is set (UTC). Not undoable from here: use ayrshare\_delete\_post to remove it. Pass idempotencyKey so a repeated call is rejected as a duplicate instead of posting twice.
- `ayrshare_delete_post`: Delete a post. DELETES a post sent through Ayrshare from its social networks by Ayrshare Post ID. Deleted posts cannot be restored.
- `ayrshare_post_comment`: Comment on a post. Adds a PUBLIC comment on a post on the chosen networks, as the linked account.
- `ayrshare_delete_comment`: Delete a comment. DELETES one comment by its Ayrshare Comment ID (or the network's comment ID with searchPlatformId true).

### Your UsefulAPI plan (4)

- `ayrshare_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ayrshare_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ayrshare tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ayrshare_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ayrshare (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ayrshare_cancel_subscription`: Cancel the paid plan. Cancel every paid Ayrshare subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ayrshare\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ayrshare in Claude or ChatGPT?

Check the results of recent posts. Check the monthly post count and quota. Review follower and engagement analytics. Read the comments on a post. Publish or schedule a post. Remove a post or a comment. See [what you can do](https://usefulapi.io/ayrshare/#uses) for the details.

### Is this an official Ayrshare product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ayrshare. The server calls the Ayrshare API with your own Ayrshare access, so it sees only the data that your account can see.

### How do I connect Ayrshare to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ayrshare by UsefulAPI** and the URL `https://ayrshare.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ayrshare API key**. Then turn on **Ayrshare by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ayrshare https://ayrshare.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ayrshare/#connect).

### How do I connect Ayrshare to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ayrshare by UsefulAPI** and the URL `https://ayrshare.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ayrshare API key**. Then install **Ayrshare by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ayrshare MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ayrshare API key**. See [Before you connect](https://usefulapi.io/ayrshare/#setup) for where to find it.

### Do I put my Ayrshare key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ayrshare API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ayrshare credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ayrshare API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ayrshare.

### Can the AI change my Ayrshare data?

Yes, if you approve it. 4 of the 13 Ayrshare tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ayrshare_usage_status` is free). They do not change the limits of the Ayrshare API, which still apply. Each subscription covers this Ayrshare server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ayrshare_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ayrshare_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ayrshare_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ayrshare tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ayrshare_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ayrshare MCP server page](https://usefulapi.io/ayrshare/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
