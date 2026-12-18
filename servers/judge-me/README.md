# Judge.me MCP server

> Read reviews, reviewers and settings; post public replies to reviews in Judge.me. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Judge.me).

- Server URL: https://judge-me.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/judge-me/

## Connect Judge.me to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Judge.me by UsefulAPI, URL https://judge-me.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Judge.me%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fjudge-me.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http judge-me https://judge-me.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install judge-me@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Judge.me by UsefulAPI' https://judge-me.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add judge-me --url https://judge-me.usefulapi.io/mcp`, then `codex mcp login judge-me`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Judge.me by UsefulAPI, URL https://judge-me.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Judge.me by UsefulAPI, URL https://judge-me.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://judge-me.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain (myshopify.com)** and **Judge.me private API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Judge.me admin, go to **Settings → Integrations → View API tokens**. Use the **Private** token, not the Public one (the Public token cannot read reviews). Your token is used only to call the Judge.me API for your store.

## Example requests

- How many reviews did our store get this month, and what is the average rating?
- Show me the 1-star reviews from the last week so I can reply to them.
- Who wrote the review with id 4521, and what is their email?
- Post a public reply thanking the customer for the review with id 4521.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Judge.me server only.

## Tools (12)

### Read only (7)

- `judgeme_list_reviews`: List reviews. List the store's product and store reviews, newest first, with rating, body, reviewer and product fields. Use page and per\_page to walk the list.
- `judgeme_count_reviews`: Count reviews. Count reviews for the store, one product, or one reviewer, optionally filtered by star rating.
- `judgeme_get_review`: Get review. Get one review by its Judge.me internal id, with its body, rating, reviewer and reply state.
- `judgeme_get_reviewer`: Get reviewer. Get a reviewer's name and contact details by Judge.me internal id, or by email. Use it to follow up with a reviewer.
- `judgeme_get_shop_info`: Get shop info. Get the store's basic Judge.me details: plan, owner name and email, and e-commerce platform. A good first call to check the connection.
- `judgeme_get_settings`: Get settings. Get selected Judge.me settings for the store, by key (for example admin\_email, autopublish, enable\_review\_pictures).
- `judgeme_list_webhooks`: List webhooks. List the webhooks this store has registered with Judge.me, with their URLs and topics.

### Changes data (1)

- `judgeme_reply_to_review`: Reply to review. Post a public store reply under one review on the Judge.me review widget. The reply is visible to shoppers. Each call creates a new reply.

### Your UsefulAPI plan (4)

- `judgeme_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `judgeme_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Judge.me tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `judgeme_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Judge.me (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `judgeme_cancel_subscription`: Cancel the paid plan. Cancel every paid Judge.me subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run judgeme\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Judge.me in Claude or ChatGPT?

Count reviews and read the newest ones. Reply to low-rated reviews. Follow up with a reviewer. Check the store plan and settings. Audit the registered webhooks. See [what you can do](https://usefulapi.io/judge-me/#uses) for the details.

### Is this an official Judge.me product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Judge.me. The server calls the Judge.me API with your own Judge.me access, so it sees only the data that your account can see.

### How do I connect Judge.me to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Judge.me by UsefulAPI** and the URL `https://judge-me.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store domain (myshopify.com)** and **Judge.me private API token**. Then turn on **Judge.me by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http judge-me https://judge-me.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/judge-me/#connect).

### How do I connect Judge.me to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Judge.me by UsefulAPI** and the URL `https://judge-me.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store domain (myshopify.com)** and **Judge.me private API token**. Then install **Judge.me by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Judge.me MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store domain (myshopify.com)** and **Judge.me private API token**. See [Before you connect](https://usefulapi.io/judge-me/#setup) for where to find them.

### Do I put my Judge.me key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store domain (myshopify.com)** and **Judge.me private API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Judge.me credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Judge.me API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Judge.me.

### Can the AI change my Judge.me data?

Yes, if you approve it. 1 of the 8 Judge.me tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`judgeme_usage_status` is free). They do not change the limits of the Judge.me API, which still apply. Each subscription covers this Judge.me server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `judgeme_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `judgeme_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `judgeme_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Judge.me tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `judgeme_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Judge.me MCP server page](https://usefulapi.io/judge-me/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
