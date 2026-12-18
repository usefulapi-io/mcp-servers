# 15Five MCP server

> Read people, check-ins, objectives, high fives and review cycles in 15Five. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by 15Five).

- Server URL: https://15five.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/15five/

## Connect 15Five to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name 15Five by UsefulAPI, URL https://15five.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=15Five%20by%20UsefulAPI&connectorUrl=https%3A%2F%2F15five.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http 15five https://15five.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install 15five@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web '15Five by UsefulAPI' https://15five.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add 15five --url https://15five.usefulapi.io/mcp`, then `codex mcp login 15five`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name 15Five by UsefulAPI, URL https://15five.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name 15Five by UsefulAPI, URL https://15five.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://15five.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **15Five Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An Account Admin creates it in 15Five → **Settings → Integrations → Public API** (Enable), then **Company API keys → Create new key**. Leave the account field empty unless your account has its own subdomain (acme.15five.com). Your key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which people in the Sales group have a check-in due this week?
- List the objectives that are at risk this quarter and who owns them.
- Show the high fives one team member received in the last 30 days.
- Which review cycle participants have not completed their review?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this 15Five server only.

## Tools (22)

### Read only (18)

- `15five_check_connection`: Check 15Five connection. Check that the 15Five API token works and report the API response. Use it first when other calls fail with an auth error.
- `15five_list_users`: List users. List 15Five users (people) with their name, email, employee id, location, active status and admin flags. Filter by email, employee\_id, name, or is\_active.
- `15five_get_user`: Get a user. Get one 15Five user by id: contact details, title, reporting flags and last login.
- `15five_list_departments`: List departments. List company departments, optionally filtered by name.
- `15five_list_groups`: List groups. List 15Five groups, optionally filtered by name.
- `15five_list_objectives`: List objectives. List objectives (goals). Objectives are returned regardless of privacy settings.
- `15five_get_objective`: Get an objective. Get one objective (goal) by id, with its key results and progress.
- `15five_list_checkins`: List check-ins. List check-ins (weekly reports). Filter by user and due date.
- `15five_get_checkin`: Get a check-in. Get one check-in (report) by id.
- `15five_list_pulse`: List pulse scores. List Check-in Pulse scores. Engagement survey results are not in this API (use the CSV export in the 15Five app).
- `15five_list_high_fives`: List high fives. List high fives (peer recognition messages). Filter by receiver or source check-in.
- `15five_list_priorities`: List priorities. List weekly priorities that people set in their check-ins. Filter by user, manager or group.
- `15five_list_one_on_ones`: List 1-on-1s. List 1-on-1 meetings between a manager and a report, with their scheduled and ended dates.
- `15five_list_vacations`: List vacations. List vacation and time-off records for users.
- `15five_list_review_cycles`: List review cycles. List performance review cycles. The API key creator needs company admin, review admin and cycle administrator access, or the list is empty.
- `15five_get_review_cycle`: Get a review cycle. Get one review cycle by id. Needs the review permissions described in 15five\_list\_review\_cycles.
- `15five_list_cycle_participants`: List review cycle participants. List who takes part in one review cycle, with their manager and group.
- `15five_list_cycle_reviews`: List review cycle reviews. List the reviews in one review cycle, with their answers and completion state. Needs the review permissions described in 15five\_list\_review\_cycles.

### Your UsefulAPI plan (4)

- `15five_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `15five_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the 15Five tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `15five_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for 15Five (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `15five_cancel_subscription`: Cancel the paid plan. Cancel every paid 15Five subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run 15five\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with 15Five in Claude or ChatGPT?

See which check-ins are due. Review company objectives and their progress. Find peer recognition and weekly priorities. Track review cycle completion. Plan the week around 1-on-1s and vacations. See [what you can do](https://usefulapi.io/15five/#uses) for the details.

### Is this an official 15Five product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by 15Five. The server calls the 15Five API with your own 15Five access, so it sees only the data that your account can see.

### How do I connect 15Five to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **15Five by UsefulAPI** and the URL `https://15five.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **15Five Public API key**. Then turn on **15Five by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http 15five https://15five.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/15five/#connect).

### How do I connect 15Five to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **15Five by UsefulAPI** and the URL `https://15five.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **15Five Public API key**. Then install **15Five by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted 15Five MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **15Five Public API key**. See [Before you connect](https://usefulapi.io/15five/#setup) for where to find it.

### Do I put my 15Five key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **15Five Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my 15Five credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the 15Five API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in 15Five.

### Can the AI change my 15Five data?

All 18 15Five tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`15five_usage_status` is free). They do not change the limits of the 15Five API, which still apply. Each subscription covers this 15Five server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `15five_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `15five_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `15five_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a 15Five tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `15five_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [15Five MCP server page](https://usefulapi.io/15five/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
