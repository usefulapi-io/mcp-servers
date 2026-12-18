# Good Grants MCP server

> Read applications, rounds, funds and leaderboards; tag applications in Good Grants. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Good Grants).

- Server URL: https://good-grants.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/good-grants/

## Connect Good Grants to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Good Grants by UsefulAPI, URL https://good-grants.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Good%20Grants%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgood-grants.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http good-grants https://good-grants.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install good-grants@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Good Grants by UsefulAPI' https://good-grants.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add good-grants --url https://good-grants.usefulapi.io/mcp`, then `codex mcp login good-grants`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Good Grants by UsefulAPI, URL https://good-grants.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Good Grants by UsefulAPI, URL https://good-grants.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://good-grants.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Good Grants API key** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Good Grants → **Settings → Integrations → API Keys**. Use **Read only** for reporting, or **Read / Write** if you want the tag tools. The API needs a **Premium or Enterprise** plan. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which applications are waiting for review in our current round?
- Show the top 10 applications on the leaderboard for our main score set.
- How much budget is still available in our main fund?
- Tag the application as shortlisted.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Good Grants server only.

## Tools (24)

### Read only (18)

- `goodgrants_get_account`: Get account. Get the Good Grants account for the API key: name, region, default language and identifiers.
- `goodgrants_list_seasons`: List seasons. List grant seasons (funding cycles) in the account.
- `goodgrants_list_chapters`: List chapters. List chapters (programme sections of a season). Filter by status or season.
- `goodgrants_list_forms`: List forms. List application and report forms. Filter by form type or season.
- `goodgrants_get_form`: Get form. Get one form by slug.
- `goodgrants_list_rounds`: List rounds. List rounds (application, reviewer or feedback periods) with their open and close dates.
- `goodgrants_get_round`: Get round. Get one round by slug.
- `goodgrants_list_categories`: List categories. List categories (grant streams). Filter by status, chapter, form or season.
- `goodgrants_list_applications`: List applications. List grant applications. Filter by status, moderation, payment, category, chapter, form, season or title.
- `goodgrants_get_application`: Get application. Get one grant application by slug, with its field values and status.
- `goodgrants_list_assignments`: List assignments. List reviewer assignments. Filter by status, reviewer, category, chapter, score set or season.
- `goodgrants_list_score_sets`: List score sets. List score sets (scoring, voting, top pick and other review modes).
- `goodgrants_list_leaderboard`: List leaderboard results. List leaderboard results (ranked scores) for one score set. The score set slug is required.
- `goodgrants_list_funds`: List funds. List funds (budgets) with their allocated and available amounts.
- `goodgrants_get_fund`: Get fund. Get one fund by slug.
- `goodgrants_list_allocations`: List allocations. List grant allocations (awarded amounts). Filter by slug.
- `goodgrants_list_allocation_payments`: List allocation payments. List payments made against grant allocations, with due and paid dates.
- `goodgrants_list_users`: List users. List users (applicants, reviewers and admins) with their role and confirmation status.

### Changes data (2)

- `goodgrants_tag_application`: Tag application. Add tags to a grant application. Needs a Read / Write API key; a Read only key is refused with HTTP 403. Adding a tag twice is safe.
- `goodgrants_untag_application`: Untag application. Remove tags from a grant application. Needs a Read / Write API key; a Read only key is refused with HTTP 403. Tags not on the application are ignored.

### Your UsefulAPI plan (4)

- `goodgrants_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `goodgrants_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Good Grants tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `goodgrants_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Good Grants (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `goodgrants_cancel_subscription`: Cancel the paid plan. Cancel every paid Good Grants subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run goodgrants\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Good Grants in Claude or ChatGPT?

Track applications in review. Read the leaderboard for a score set. Check fund budgets and allocation payments. Review reviewer assignments and rounds. Tag shortlisted applications. See [what you can do](https://usefulapi.io/good-grants/#uses) for the details.

### Is this an official Good Grants product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Good Grants. The server calls the Good Grants API with your own Good Grants access, so it sees only the data that your account can see.

### How do I connect Good Grants to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Good Grants by UsefulAPI** and the URL `https://good-grants.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Good Grants API key** and **Account region**. Then turn on **Good Grants by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http good-grants https://good-grants.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/good-grants/#connect).

### How do I connect Good Grants to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Good Grants by UsefulAPI** and the URL `https://good-grants.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Good Grants API key** and **Account region**. Then install **Good Grants by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Good Grants MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Good Grants API key** and **Account region**. See [Before you connect](https://usefulapi.io/good-grants/#setup) for where to find them.

### Do I put my Good Grants key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Good Grants API key** and **Account region**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Good Grants credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Good Grants API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Good Grants.

### Can the AI change my Good Grants data?

Yes, if you approve it. 2 of the 20 Good Grants tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`goodgrants_usage_status` is free). They do not change the limits of the Good Grants API, which still apply. Each subscription covers this Good Grants server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `goodgrants_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `goodgrants_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `goodgrants_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Good Grants tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `goodgrants_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Good Grants MCP server page](https://usefulapi.io/good-grants/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
