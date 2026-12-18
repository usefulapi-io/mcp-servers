# Intruder MCP server

> Read targets, scans, issues and fixed occurrences; add targets, start or cancel scans in Intruder. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Intruder).

- Server URL: https://intruder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/intruder/

## Connect Intruder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Intruder by UsefulAPI, URL https://intruder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Intruder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fintruder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http intruder https://intruder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install intruder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Intruder by UsefulAPI' https://intruder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add intruder --url https://intruder.usefulapi.io/mcp`, then `codex mcp login intruder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Intruder by UsefulAPI, URL https://intruder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Intruder by UsefulAPI, URL https://intruder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://intruder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Intruder API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Intruder → **Profile → API access tokens**. Only account admins can create one, and the plan must include API access. Your token is used only to call the Intruder API on your behalf; it is never shown to anyone.

## Example requests

- Which critical issues are open across our targets right now?
- Show me the occurrences of the latest TLS issue and which hosts they are on.
- Start a scan on our production tag and tell me when it finishes.
- What did we fix this month, grouped by severity?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Intruder server only.

## Tools (21)

### Read only (13)

- `intruder_list_targets`: List targets. List the targets (domains, IPs, cloud accounts) in the Intruder account, with scan status, tags and last scan time.
- `intruder_list_scans`: List scans. List current and past scans with status, type, target count and timestamps.
- `intruder_get_scan`: Get a scan. Get one scan by id, including its status, targets and timestamps.
- `intruder_list_scan_schedules`: List scan schedules. List the recurring scan schedules on the account. This list is not paginated.
- `intruder_list_issues`: List issues. List the current security issues across the account, with severity, category and affected counts. Filter by severity, target or tag.
- `intruder_list_issue_occurrences`: List issue occurrences. List where one issue was found: each occurrence is one affected target, port or path.
- `intruder_get_occurrence_scanner_output`: Get occurrence scanner output. Get the raw scanner output that proves one occurrence of an issue.
- `intruder_list_occurrence_comments`: List occurrence comments. List the comments on one occurrence of an issue, newest first.
- `intruder_list_issue_targets`: List targets for an issue. List the targets affected by one issue.
- `intruder_list_fixed_occurrences`: List fixed occurrences. List occurrences that were fixed (remediated), with the remediation date. Use it to report progress.
- `intruder_list_attack_surface_services`: List exposed services. List the network services (open ports) found on external targets, by address, port and protocol. Limited to the ports in the plan.
- `intruder_list_licenses`: List licences. List the infrastructure and application licences in use, to check plan capacity.
- `intruder_list_tags`: List tags. List the tags on the account. Tags group targets for scans and filters.

### Changes data (4)

- `intruder_add_target`: Add a target. Add one target (a domain, hostname or IP address) to the Intruder account, with optional tags. It adds the target to scope and does not start a scan.
- `intruder_start_scan`: Start a scan. Start a vulnerability scan on chosen targets or tags. Set all\_targets to true to scan every target (the API default). Starting a scan uses plan scan capacity.
- `intruder_cancel_scan`: Cancel a scan. Cancel a scan that is in progress.
- `intruder_add_occurrence_comment`: Add an occurrence comment. Add a plain-text comment to one occurrence of an issue, for example a triage note.

### Your UsefulAPI plan (4)

- `intruder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `intruder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Intruder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `intruder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Intruder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `intruder_cancel_subscription`: Cancel the paid plan. Cancel every paid Intruder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run intruder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Intruder in Claude or ChatGPT?

Review open issues by severity. Trace an issue to the hosts it affects. Report progress on fixed occurrences. Check exposed services and plan capacity. Add a target and start a scan. Add a triage note to an occurrence. See [what you can do](https://usefulapi.io/intruder/#uses) for the details.

### Is this an official Intruder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Intruder. The server calls the Intruder API with your own Intruder access, so it sees only the data that your account can see.

### How do I connect Intruder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Intruder by UsefulAPI** and the URL `https://intruder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Intruder API access token**. Then turn on **Intruder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http intruder https://intruder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/intruder/#connect).

### How do I connect Intruder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Intruder by UsefulAPI** and the URL `https://intruder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Intruder API access token**. Then install **Intruder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Intruder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Intruder API access token**. See [Before you connect](https://usefulapi.io/intruder/#setup) for where to find it.

### Do I put my Intruder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Intruder API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Intruder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Intruder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Intruder.

### Can the AI change my Intruder data?

Yes, if you approve it. 4 of the 17 Intruder tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`intruder_usage_status` is free). They do not change the limits of the Intruder API, which still apply. Each subscription covers this Intruder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `intruder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `intruder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `intruder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Intruder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `intruder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Intruder MCP server page](https://usefulapi.io/intruder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
