# Coassemble MCP server

> Read courses, learner progress and usage; create course view links for learners in Coassemble. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Coassemble).

- Server URL: https://coassemble.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/coassemble/

## Connect Coassemble to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Coassemble by UsefulAPI, URL https://coassemble.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Coassemble%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcoassemble.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http coassemble https://coassemble.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install coassemble@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Coassemble by UsefulAPI' https://coassemble.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add coassemble --url https://coassemble.usefulapi.io/mcp`, then `codex mcp login coassemble`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Coassemble by UsefulAPI, URL https://coassemble.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Coassemble by UsefulAPI, URL https://coassemble.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://coassemble.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coassemble workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Coassemble → **Developer → API keys**. It looks like `COASSEMBLE:<workspaceId>:<secret>`. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which courses in our workspace are published, and when were they last changed?
- How many learners completed the onboarding course this month, and what is their average progress?
- Create a 3-hour view link for learner anna-42 to the safety course.
- How much of our AI and narration allowance have we used this period?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Coassemble server only.

## Tools (21)

### Read only (16)

- `coassemble_list_courses`: List courses. List the courses owned by the workspace (id, title, status, language, timestamps). Good first call.
- `coassemble_get_course`: Get course. Get one course with its ordered outline mapped to screen event ids. Pass language to read a translation's outline.
- `coassemble_list_collections`: List collections. List collections, which group courses into learning paths.
- `coassemble_get_collection`: Get collection. Get one collection with its courses.
- `coassemble_list_clients`: List clients. List headless clients in the workspace with their user counts. A client groups the users of one of your customers.
- `coassemble_get_client`: Get client. Get one headless client by your client identifier.
- `coassemble_list_users`: List users. List headless users in the workspace (learners and creators), optionally for one client.
- `coassemble_get_user`: Get user. Get one headless user by your user identifier.
- `coassemble_list_trackings`: List course tracking. List learner tracking records (progress, time, completion) for one course. Summaries only: use coassemble\_get\_tracking for attempts.
- `coassemble_get_tracking`: Get tracking record. Get one tracking record with its attempts and course.
- `coassemble_get_user_trackings`: Get learner activity. Summarise one learner's tracking activity: totals (viewed, completed, average progress) and their course trackings.
- `coassemble_list_translations`: List translations. List a course's translations, with missing-screen counts per language.
- `coassemble_list_themes`: List themes. List brand themes (fonts, colours, logo) available to embeds.
- `coassemble_list_webhooks`: List webhooks. List webhook endpoints (URL, events, enabled state) and the events you can subscribe to.
- `coassemble_get_usage_allowances`: Get usage allowances. Get the workspace's allowances and measured usage for the current period (courses, AI tokens, narration, images, seats).
- `coassemble_get_setup_status`: Get setup status. Read the integration setup steps, the key mode, the last failure and the workspace allowance.

### Changes data (1)

- `coassemble_create_course_view_link`: Create course view link. Sign a short-lived link that lets one learner view a course in an embed. Changes no course content. The learner's progress is tracked against your identifier. POST /v1/headless/embed/course with action view.

### Your UsefulAPI plan (4)

- `coassemble_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `coassemble_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Coassemble tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `coassemble_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Coassemble (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `coassemble_cancel_subscription`: Cancel the paid plan. Cancel every paid Coassemble subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run coassemble\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Coassemble in Claude or ChatGPT?

Check which courses are published. Review learner progress in one course. Summarize one learner's activity. Review learning paths and client groups. Check allowances and integration setup. Create a course view link for one learner. See [what you can do](https://usefulapi.io/coassemble/#uses) for the details.

### Is this an official Coassemble product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Coassemble. The server calls the Coassemble API with your own Coassemble access, so it sees only the data that your account can see.

### How do I connect Coassemble to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Coassemble by UsefulAPI** and the URL `https://coassemble.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Coassemble workspace API key**. Then turn on **Coassemble by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http coassemble https://coassemble.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/coassemble/#connect).

### How do I connect Coassemble to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Coassemble by UsefulAPI** and the URL `https://coassemble.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Coassemble workspace API key**. Then install **Coassemble by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Coassemble MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Coassemble workspace API key**. See [Before you connect](https://usefulapi.io/coassemble/#setup) for where to find it.

### Do I put my Coassemble key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coassemble workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Coassemble credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Coassemble API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Coassemble.

### Can the AI change my Coassemble data?

Yes, if you approve it. 1 of the 17 Coassemble tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`coassemble_usage_status` is free). They do not change the limits of the Coassemble API, which still apply. Each subscription covers this Coassemble server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `coassemble_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `coassemble_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `coassemble_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Coassemble tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `coassemble_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Coassemble MCP server page](https://usefulapi.io/coassemble/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
