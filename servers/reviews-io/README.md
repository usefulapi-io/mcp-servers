# REVIEWS.io MCP server

> Read REVIEWS.io product and company reviews, ratings, UGC, surveys; tag reviews; invite one buyer. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by REVIEWS.io).

- Server URL: https://reviews-io.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/reviews-io/

## Connect REVIEWS.io to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name REVIEWS.io by UsefulAPI, URL https://reviews-io.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=REVIEWS.io%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freviews-io.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http reviews-io https://reviews-io.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install reviews-io@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'REVIEWS.io by UsefulAPI' https://reviews-io.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add reviews-io --url https://reviews-io.usefulapi.io/mcp`, then `codex mcp login reviews-io`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name REVIEWS.io by UsefulAPI, URL https://reviews-io.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name REVIEWS.io by UsefulAPI, URL https://reviews-io.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://reviews-io.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store id** and **REVIEWS.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are in the REVIEWS.io dashboard ([dash.reviews.io](https://dash.reviews.io)) under **Integrations \> API**. The API is available on the **Plus** package. Your key is used only to call the REVIEWS.io API on your behalf; it is never shown to anyone.

## Example requests

- What is our average store rating and how many reviews do we have?
- Show our newest product reviews with the star rating for each.
- What is the average rating of the product with SKU TSHIRT-01?
- Which customer photos have we collected recently?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per store, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per store, 100,000 tool calls / month
- Max: $95/mo · $950/yr per store, 1,000,000 tool calls / month

Each paid plan covers this REVIEWS.io server only.

## Tools (20)

### Read only (12)

- `reviewsio_list_reviews`: List reviews and questions. The recommended way to read reviews: company (store) reviews, product reviews, third-party reviews and product questions in one filterable timeline, with the account's private data (reviewer e-mail, order). Filter by type, SKU/MPN/GTIN, tag, branch, keyword, date range, minimum rating, photos/videos; sort newest-first by default. Pages are 1-based; next\_page is set when more results remain.
- `reviewsio_list_company_reviews`: List company reviews. Company (store) reviews with private data (order number, reviewer details, tags) and optionally the replies. Filter by rating range, dates, order number, branch, invitation id; order by date or rating. Pages are 0-based; next\_page is set when more remain.
- `reviewsio_get_review_stats`: Get review statistics. Basic review statistics: average rating and review count for product reviews, company reviews and third-party reviews.
- `reviewsio_get_product_ratings`: Get product ratings. Average rating and review count for one or more products by SKU (batch).
- `reviewsio_get_review_nuggets`: Get review nuggets. Short, highlight-worthy review snippets (nuggets) of company and/or product reviews, for marketing. Filter by SKU, tags, branch, minimum rating.
- `reviewsio_list_ugc`: List user generated content. Customer photos/videos (UGC) collected through REVIEWS.io, filterable by SKU, tag, category or videos only.
- `reviewsio_list_surveys`: List surveys. The store's surveys (campaigns) with their ids; use an id with reviewsio\_list\_survey\_responses.
- `reviewsio_list_survey_responses`: List survey responses. The responses submitted to one survey. Get the survey id from reviewsio\_list\_surveys.
- `reviewsio_list_product_invitations`: List product invitations. Product review invitations that are queued or sent (customer, order, send date, status); filter by SKU, order id or sent state, and page through with page/limit.
- `reviewsio_list_company_invitations`: List company invitations. Company review invitations that are queued or sent (customer, order, send date, status); filter by order id or sent state, and page through with page/limit.
- `reviewsio_list_unsubscribed_users`: List unsubscribed users. E-mail addresses that unsubscribed from (or were unsubscribed from) REVIEWS.io invitation e-mails.
- `reviewsio_list_webhooks`: List webhooks. The review-submitted webhooks registered for the store (read-only; this server never adds or removes webhooks).

### Changes data (4)

- `reviewsio_tag_company_review`: Tag a company review. WRITE: adds a tag to one company review (visible in your REVIEWS.io dashboard and usable as a filter). Adding the same tag twice changes nothing. Nothing is sent to the customer.
- `reviewsio_tag_product_review`: Tag a product review. WRITE: adds a tag to one product review (visible in your REVIEWS.io dashboard and usable as a filter). Adding the same tag twice changes nothing. Nothing is sent to the customer.
- `reviewsio_unsubscribe_user`: Unsubscribe a user from invitation e-mails. WRITE: stops REVIEWS.io sending review invitation e-mails to one e-mail address. Use it for a customer who asked not to be contacted. This server has no tool to re-subscribe an address; it can only be undone in the REVIEWS.io dashboard. Nothing is sent to the customer.
- `reviewsio_queue_company_invitation`: Queue one company review invitation (e-mails a customer). WRITE - SENDS A MESSAGE TO A REAL CUSTOMER: queues ONE company review invitation e-mail to the given customer address; REVIEWS.io then e-mails that person (when and with which template follows your Flow Sequence / template\_id, usually within hours or days). It cannot be recalled from this server. Only call it when the user has explicitly asked to invite this exact customer, and pass confirm\_send\_email: true. There is no bulk or SMS invitation tool.

### Your UsefulAPI plan (4)

- `reviewsio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `reviewsio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the REVIEWS.io tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `reviewsio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for REVIEWS.io (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `reviewsio_cancel_subscription`: Cancel the paid plan. Cancel every paid REVIEWS.io subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run reviewsio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with REVIEWS.io in Claude or ChatGPT?

Read the newest reviews and product questions. Check average ratings of the store and of products. Collect good review quotes and customer photos. Check survey answers and invitations. Tag reviews or stop invitation emails for a customer. See [what you can do](https://usefulapi.io/reviews-io/#uses) for the details.

### Is this an official REVIEWS.io product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by REVIEWS.io. The server calls the REVIEWS.io API with your own REVIEWS.io access, so it sees only the data that your account can see.

### How do I connect REVIEWS.io to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **REVIEWS.io by UsefulAPI** and the URL `https://reviews-io.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store id** and **REVIEWS.io API key**. Then turn on **REVIEWS.io by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http reviews-io https://reviews-io.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/reviews-io/#connect).

### How do I connect REVIEWS.io to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **REVIEWS.io by UsefulAPI** and the URL `https://reviews-io.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store id** and **REVIEWS.io API key**. Then install **REVIEWS.io by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted REVIEWS.io MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store id** and **REVIEWS.io API key**. See [Before you connect](https://usefulapi.io/reviews-io/#setup) for where to find them.

### Do I put my REVIEWS.io key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store id** and **REVIEWS.io API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my REVIEWS.io credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the REVIEWS.io API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in REVIEWS.io.

### Can the AI change my REVIEWS.io data?

Yes, if you approve it. 4 of the 16 REVIEWS.io tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`reviewsio_usage_status` is free). They do not change the limits of the REVIEWS.io API, which still apply. Each subscription covers this REVIEWS.io server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `reviewsio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `reviewsio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `reviewsio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a REVIEWS.io tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `reviewsio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [REVIEWS.io MCP server page](https://usefulapi.io/reviews-io/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
