# Ghost MCP server

> Read posts, members and tiers; create draft posts and edit post text in Ghost. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ghost).

- Server URL: https://ghost.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ghost/

## Connect Ghost to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ghost by UsefulAPI, URL https://ghost.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ghost%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fghost.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ghost https://ghost.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ghost@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ghost by UsefulAPI' https://ghost.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ghost --url https://ghost.usefulapi.io/mcp`, then `codex mcp login ghost`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ghost by UsefulAPI, URL https://ghost.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ghost by UsefulAPI, URL https://ghost.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ghost.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ghost site domain** and **Ghost Admin API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your site domain is the address of your Ghost site, for example **myblog.ghost.io** or **blog.yourdomain.com** (no https:// and no path). Create the key in Ghost Admin under **Settings → Integrations → Add custom integration**, then copy the **Admin API key** (it has the form id:secret). The key is used only to call the Admin API for your site.

## Example requests

- Which posts are drafts, and when did I last edit each one?
- Show my paid members who joined in the last 30 days.
- Create a draft post titled 'Q4 release notes' from this outline, with the tags Product and Release.
- List my membership tiers with their monthly and yearly prices.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ghost server only.

## Tools (18)

### Read only (12)

- `ghost_get_site`: Get site details. Get the site title, URL, Ghost version and settings. Use it first to confirm which site is connected.
- `ghost_list_posts`: List posts. List posts with their status, title, slug, authors and tags. Filter by status with filter, for example "status:draft" or "status:published".
- `ghost_get_post`: Get a post. Get one post by id, including its body and updated\_at. Keep updated\_at: ghost\_update\_post needs it.
- `ghost_list_pages`: List pages. List static pages with their status, title and slug.
- `ghost_list_tags`: List tags. List post tags with their name, slug and post count.
- `ghost_list_members`: List members. List members (subscribers). Filter with NQL, for example "status:free" (free), "status:-free" (paid), or "subscribed:true". Search by name or email with search.
- `ghost_get_member`: Get a member. Get one member by id: status, email, labels, subscriptions and the last seen time.
- `ghost_list_tiers`: List membership tiers. List paid membership tiers with their name, status, and optional prices and benefits. Set include to monthly\_price,yearly\_price,benefits for prices.
- `ghost_list_newsletters`: List newsletters. List newsletters with their name, status and sender settings.
- `ghost_list_offers`: List offers. List member offers (discounts or trials for paid tiers) with their code, status and redemption type.
- `ghost_list_labels`: List member labels. List member labels, the segments you use to group members.
- `ghost_list_users`: List staff users. List staff users (authors and admins) with their role, slug and status.

### Changes data (2)

- `ghost_create_draft_post`: Create a draft post. Create a new post as a DRAFT from HTML. It never publishes and never sends email; publish it in Ghost Admin.
- `ghost_update_post`: Update a post. Change a post's title, HTML, excerpt or tags. Pass updated\_at from ghost\_get\_post (Ghost rejects a stale update). It does not change the status and never sends email. An already published post shows the new text at once.

### Your UsefulAPI plan (4)

- `ghost_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ghost_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ghost tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ghost_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ghost (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ghost_cancel_subscription`: Cancel the paid plan. Cancel every paid Ghost subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ghost\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ghost in Claude or ChatGPT?

Review drafts and published posts. Draft a new post from an outline. Edit the text of a post. Check paid members and tiers. List newsletters, offers and labels. See [what you can do](https://usefulapi.io/ghost/#uses) for the details.

### Is this an official Ghost product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ghost. The server calls the Ghost API with your own Ghost access, so it sees only the data that your account can see.

### How do I connect Ghost to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ghost by UsefulAPI** and the URL `https://ghost.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ghost site domain** and **Ghost Admin API key**. Then turn on **Ghost by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ghost https://ghost.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ghost/#connect).

### How do I connect Ghost to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ghost by UsefulAPI** and the URL `https://ghost.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ghost site domain** and **Ghost Admin API key**. Then install **Ghost by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ghost MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ghost site domain** and **Ghost Admin API key**. See [Before you connect](https://usefulapi.io/ghost/#setup) for where to find them.

### Do I put my Ghost key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ghost site domain** and **Ghost Admin API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ghost credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ghost API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ghost.

### Can the AI change my Ghost data?

Yes, if you approve it. 2 of the 14 Ghost tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ghost_usage_status` is free). They do not change the limits of the Ghost API, which still apply. Each subscription covers this Ghost server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ghost_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ghost_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ghost_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ghost tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ghost_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ghost MCP server page](https://usefulapi.io/ghost/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
