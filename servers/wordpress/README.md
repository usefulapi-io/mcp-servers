# WordPress MCP server

> Read posts, pages and comments; create drafts, update posts and moderate comments in WordPress. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WordPress).

- Server URL: https://wordpress.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/wordpress/

## Connect WordPress to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WordPress by UsefulAPI, URL https://wordpress.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WordPress%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwordpress.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http wordpress https://wordpress.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install wordpress@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WordPress by UsefulAPI' https://wordpress.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add wordpress --url https://wordpress.usefulapi.io/mcp`, then `codex mcp login wordpress`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WordPress by UsefulAPI, URL https://wordpress.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WordPress by UsefulAPI, URL https://wordpress.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://wordpress.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site address**, **WordPress user name** and **Application Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Site address:** your site, for example `https://blog.example.com` (https only; if WordPress sits in a folder, include it, for example `https://example.com/blog`). The REST API must be on and the permalinks must not be Plain. **Application Password:** in wp-admin go to Users → Profile → Application Passwords, enter a name, click Add New Application Password and paste the password here (the spaces are optional). Use a user with the role you need: Editor for posts and comments, Administrator for users. Your Application Password is used only to call your site and is never shown or returned. You can revoke it on the same page at any time.

## Example requests

- Which of my posts are still drafts, and when were they last edited?
- Create a draft post titled 'Q4 release notes' with a short summary, and leave it unpublished.
- Show the comments waiting for approval on the pricing page and mark the spam ones as spam.
- List the categories with the most posts this year.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WordPress server only.

## Tools (18)

### Read only (11)

- `wordpress_get_site`: Get site information. Get the site name, description, URL, time zone and the REST namespaces the site offers. Good first call to check the connection.
- `wordpress_get_current_user`: Get the logged-in user. Get the WordPress user that the Application Password belongs to, with its roles.
- `wordpress_list_posts`: List posts. List posts with their status, dates, author, categories and tags. Use status 'draft' or 'pending' for unpublished work (needs edit rights).
- `wordpress_get_post`: Get a post. Get one post with its full content, excerpt, categories and tags. Use context 'edit' to read the raw content before an update.
- `wordpress_list_pages`: List pages. List pages with their status, parent, menu order and link.
- `wordpress_get_page`: Get a page. Get one page with its full content and parent. Use context 'edit' to read the raw content.
- `wordpress_list_comments`: List comments. List comments, optionally for one post and by moderation status (approve, hold = waiting, spam, trash).
- `wordpress_list_users`: List users. List site users (name, slug, roles where the login may see them). Needs the list\_users capability.
- `wordpress_list_categories`: List categories. List post categories with their id, slug, parent and post count.
- `wordpress_list_tags`: List tags. List post tags with their id, slug and post count.
- `wordpress_list_media`: List media. List media library items (images, files) with their URL, MIME type and alt text.

### Changes data (3)

- `wordpress_create_draft_post`: Create a draft post. Create a new post saved as a DRAFT (never published). Writes to the site. WordPress API: POST /wp/v2/posts with status draft.
- `wordpress_update_post`: Update a post. Change the fields you pass on an existing post, overwriting them. If the post is already published, the new content goes live at once. The status may be draft, pending or private only; publishing a draft stays in wp-admin.
- `wordpress_set_comment_status`: Moderate a comment. Set a comment's moderation status: approve, hold (wait for review) or spam. Comments are never trashed or deleted by this tool.

### Your UsefulAPI plan (4)

- `wordpress_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `wordpress_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WordPress tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `wordpress_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WordPress (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `wordpress_cancel_subscription`: Cancel the paid plan. Cancel every paid WordPress subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run wordpress\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WordPress in Claude or ChatGPT?

Find drafts and pending posts. Review pages, categories and tags. Check comments waiting for review. Write a draft post. Update a post's fields. Approve or mark comments as spam. See [what you can do](https://usefulapi.io/wordpress/#uses) for the details.

### Is this an official WordPress product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WordPress. The server calls the WordPress API with your own WordPress access, so it sees only the data that your account can see.

### How do I connect WordPress to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WordPress by UsefulAPI** and the URL `https://wordpress.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Site address**, **WordPress user name** and **Application Password**. Then turn on **WordPress by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http wordpress https://wordpress.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/wordpress/#connect).

### How do I connect WordPress to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WordPress by UsefulAPI** and the URL `https://wordpress.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Site address**, **WordPress user name** and **Application Password**. Then install **WordPress by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WordPress MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Site address**, **WordPress user name** and **Application Password**. See [Before you connect](https://usefulapi.io/wordpress/#setup) for where to find them.

### Do I put my WordPress key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Site address**, **WordPress user name** and **Application Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WordPress credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WordPress API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WordPress.

### Can the AI change my WordPress data?

Yes, if you approve it. 3 of the 14 WordPress tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`wordpress_usage_status` is free). They do not change the limits of the WordPress API, which still apply. Each subscription covers this WordPress server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `wordpress_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `wordpress_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `wordpress_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WordPress tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `wordpress_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WordPress MCP server page](https://usefulapi.io/wordpress/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
