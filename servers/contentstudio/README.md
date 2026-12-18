# ContentStudio MCP server

> Read posts, accounts and media; create, review and delete social media posts in ContentStudio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ContentStudio).

- Server URL: https://contentstudio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/contentstudio/

## Connect ContentStudio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ContentStudio by UsefulAPI, URL https://contentstudio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ContentStudio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcontentstudio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http contentstudio https://contentstudio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install contentstudio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ContentStudio by UsefulAPI' https://contentstudio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add contentstudio --url https://contentstudio.usefulapi.io/mcp`, then `codex mcp login contentstudio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ContentStudio by UsefulAPI, URL https://contentstudio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ContentStudio by UsefulAPI, URL https://contentstudio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://contentstudio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ContentStudio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ContentStudio → **Settings → API Keys**. Only one API key is active per account at a time. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which posts are scheduled for next week across our workspace?
- Show the posts that failed to publish this month and why.
- Create a draft LinkedIn post about our new feature and keep it unpublished.
- Which of our posts are waiting for approval, and who should review them?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ContentStudio server only.

## Tools (18)

### Read only (11)

- `contentstudio_me`: Get the API key owner. Get the ContentStudio user that owns the API key (name, email, username, time zone format). Good first call to confirm the key works.
- `contentstudio_list_workspaces`: List workspaces. List the workspaces the API key can reach. Each workspace id is needed by every other tool.
- `contentstudio_list_accounts`: List social accounts. List the social media accounts connected to a workspace, with platform and account id. Account ids are needed to create a post.
- `contentstudio_get_limits`: Get plan limits and usage. Get the plan of a workspace with each metered limit, what is used and what the plan allows. Use it before creating many posts.
- `contentstudio_list_team_members`: List team members. List the members of a workspace with their role. Use the names to pick an approver for a post.
- `contentstudio_list_posts`: List posts. List the social media posts of a workspace, filtered by status and date. Use it to see what is scheduled, published, failed or waiting for approval.
- `contentstudio_get_post`: Get a post. Get one post by id, with its status, text, media, accounts, schedule and approval state.
- `contentstudio_list_campaigns`: List campaigns. List the campaigns (folders that group posts) of a workspace. Their ids label posts in a list.
- `contentstudio_list_labels`: List labels. List the labels of a workspace.
- `contentstudio_list_content_categories`: List content categories. List the content categories of a workspace, with their connected accounts and posting slot counts.
- `contentstudio_list_media`: List media library. List the images and videos in the media library of a workspace, with their public URLs. Pass a URL as image\_urls or video\_url to contentstudio\_create\_post.

### Changes data (3)

- `contentstudio_create_post`: Create a post. Create a post on ONE social account. publish\_type draft saves it without publishing. scheduled publishes at scheduled\_at. queued adds it to the next free slot of the workspace queue. A scheduled or queued post goes live on the social platform. Give either image\_urls or video\_url, not both.
- `contentstudio_review_post`: Approve or reject a post. Approve or reject a post that is under review, with an optional comment. Approving a scheduled post can publish it.
- `contentstudio_delete_post`: Delete a post. Delete one post from ContentStudio. With delete\_from\_social true, it also tries to delete the post from the social platforms, which cannot be undone.

### Your UsefulAPI plan (4)

- `contentstudio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `contentstudio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ContentStudio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `contentstudio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ContentStudio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `contentstudio_cancel_subscription`: Cancel the paid plan. Cancel every paid ContentStudio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run contentstudio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ContentStudio in Claude or ChatGPT?

Check what is scheduled and published. Find posts waiting for approval. Save a draft post for one account. Schedule posts or add them to the queue. Approve or reject a post under review. See [what you can do](https://usefulapi.io/contentstudio/#uses) for the details.

### Is this an official ContentStudio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ContentStudio. The server calls the ContentStudio API with your own ContentStudio access, so it sees only the data that your account can see.

### How do I connect ContentStudio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ContentStudio by UsefulAPI** and the URL `https://contentstudio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ContentStudio API key**. Then turn on **ContentStudio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http contentstudio https://contentstudio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/contentstudio/#connect).

### How do I connect ContentStudio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ContentStudio by UsefulAPI** and the URL `https://contentstudio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ContentStudio API key**. Then install **ContentStudio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ContentStudio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ContentStudio API key**. See [Before you connect](https://usefulapi.io/contentstudio/#setup) for where to find it.

### Do I put my ContentStudio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ContentStudio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ContentStudio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ContentStudio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ContentStudio.

### Can the AI change my ContentStudio data?

Yes, if you approve it. 3 of the 14 ContentStudio tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`contentstudio_usage_status` is free). They do not change the limits of the ContentStudio API, which still apply. Each subscription covers this ContentStudio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `contentstudio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `contentstudio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `contentstudio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ContentStudio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `contentstudio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ContentStudio MCP server page](https://usefulapi.io/contentstudio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
