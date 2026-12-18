# GatherUp MCP server

> Read locations, online reviews and feedback; reply to reviews in GatherUp. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GatherUp).

- Server URL: https://gatherup.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gatherup/

## Connect GatherUp to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GatherUp by UsefulAPI, URL https://gatherup.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GatherUp%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgatherup.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gatherup https://gatherup.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gatherup@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GatherUp by UsefulAPI' https://gatherup.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gatherup --url https://gatherup.usefulapi.io/mcp`, then `codex mcp login gatherup`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GatherUp by UsefulAPI, URL https://gatherup.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GatherUp by UsefulAPI, URL https://gatherup.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gatherup.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GatherUp clientId** and **GatherUp Bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in GatherUp → **Account Owner Details**. For an agency account, the optional **agent** number selects one client. Your credentials are used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which of our locations got the most new online reviews this month?
- Show me the 1-star and 2-star reviews from the last 30 days, with their dates.
- What is our overall rating across all locations?
- Reply to the newest Google review for the downtown branch.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GatherUp server only.

## Tools (20)

### Read only (15)

- `gatherup_list_businesses`: List businesses. List the business locations on the account, with names, addresses and ids. Start here to find a businessId.
- `gatherup_get_business`: Get a business. Get the details of one business location: name, address, phone, time zone and type.
- `gatherup_search_businesses`: Search businesses. Find a business by one of its own fields, such as the custom extra field your team set.
- `gatherup_list_agency_clients`: List agency clients. For an agency account: list the client accounts (the agent numbers) and optionally their businesses.
- `gatherup_get_review_links`: Get review links. List the online review links (Google, Facebook and others) configured for one business.
- `gatherup_list_reviews`: List online reviews. List the online reviews one business received on the review sites, with rating, text and date. Use page to read more.
- `gatherup_get_review_sources`: Get review sources. Count the online reviews per review site (Google, Facebook, and so on) for one business.
- `gatherup_get_monthly_review_counts`: Get monthly review counts. Count the online reviews per month for one business, to see the trend over time.
- `gatherup_get_overall_rating`: Get overall rating. Get the overall online rating (average and count). Pass businessId for one location: accounts that cannot read the account-wide rating get 'cannot manage selected business' without it.
- `gatherup_get_smart_insight`: Get smart insight. Get the latest AI-written insight GatherUp produced from one business's reviews. Read only: it does not start a new analysis.
- `gatherup_list_customers`: List customers. List the customers of one business: names, contact details, job and custom ids, rating and review status. Contains personal data.
- `gatherup_get_customer`: Get a customer. Get one customer's details and review status. Contains personal data.
- `gatherup_get_customer_feedback`: Get a customer's feedback. List the private feedback one customer sent after a feedback request (rating, recommend score, date).
- `gatherup_get_feedback_request_count`: Count feedback requests. Count the feedback requests one business sent in a date range, by delivery channel (email, SMS, both). Dates are inclusive, in the business time zone.
- `gatherup_get_survey_results`: Get survey results. Get the average survey answers for one business in a date range.

### Changes data (1)

- `gatherup_reply_to_review`: Reply to an online review. Post a public reply to one online review. The reply is visible to everyone who reads the review. Not idempotent: each call posts a new reply.

### Your UsefulAPI plan (4)

- `gatherup_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gatherup_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GatherUp tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gatherup_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GatherUp (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gatherup_cancel_subscription`: Cancel the paid plan. Cancel every paid GatherUp subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gatherup\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GatherUp in Claude or ChatGPT?

Compare review volume across locations. Count reviews per site and list them. Check the overall rating and latest insight. Review feedback requests and survey answers. Reply to a new review. See [what you can do](https://usefulapi.io/gatherup/#uses) for the details.

### Is this an official GatherUp product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GatherUp. The server calls the GatherUp API with your own GatherUp access, so it sees only the data that your account can see.

### How do I connect GatherUp to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GatherUp by UsefulAPI** and the URL `https://gatherup.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GatherUp clientId** and **GatherUp Bearer token**. Then turn on **GatherUp by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gatherup https://gatherup.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gatherup/#connect).

### How do I connect GatherUp to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GatherUp by UsefulAPI** and the URL `https://gatherup.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GatherUp clientId** and **GatherUp Bearer token**. Then install **GatherUp by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GatherUp MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GatherUp clientId** and **GatherUp Bearer token**. See [Before you connect](https://usefulapi.io/gatherup/#setup) for where to find them.

### Do I put my GatherUp key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GatherUp clientId** and **GatherUp Bearer token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GatherUp credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GatherUp API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GatherUp.

### Can the AI change my GatherUp data?

Yes, if you approve it. 1 of the 16 GatherUp tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gatherup_usage_status` is free). They do not change the limits of the GatherUp API, which still apply. Each subscription covers this GatherUp server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gatherup_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gatherup_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gatherup_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GatherUp tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gatherup_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GatherUp MCP server page](https://usefulapi.io/gatherup/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
