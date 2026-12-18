# Amiqus MCP server

> Read clients, verification records, cases and steps, and get case status summaries in Amiqus. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Amiqus).

- Server URL: https://amiqus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/amiqus/

## Connect Amiqus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Amiqus by UsefulAPI, URL https://amiqus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Amiqus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Famiqus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http amiqus https://amiqus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install amiqus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Amiqus by UsefulAPI' https://amiqus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add amiqus --url https://amiqus.usefulapi.io/mcp`, then `codex mcp login amiqus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Amiqus by UsefulAPI, URL https://amiqus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Amiqus by UsefulAPI, URL https://amiqus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://amiqus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amiqus personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Amiqus → Developer Settings → Personal access tokens. Tokens are scoped to the active team, expire after one year, and can be revoked in Amiqus. Use a token for the team whose records you want to access.

## Example requests

- Which clients have open verification records?
- Show me the steps and status for this client's latest record.
- Summarize case counts by status for this month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Amiqus server only.

## Tools (18)

### Read only (14)

- `amiqus_get_account`: Get connected account. Get the current Amiqus user identity and account fields. Use amiqus\_get\_current\_team to inspect the team selected for the token.
- `amiqus_get_current_team`: Get current team. Get the Amiqus team selected when this token was created, including the team identifier and account settings.
- `amiqus_list_clients`: List clients. List clients (people) in the current Amiqus team. Supports documented search, status, visibility, assignee, reference, deletion date, sorting, and pagination filters.
- `amiqus_get_client`: Get client. Get one client (person), including its available identity and contact fields.
- `amiqus_list_client_records`: List client records. List onboarding and verification records belonging to one client. Use this to see the client's request history and status.
- `amiqus_list_records`: List records. List client verification records in the current team, with documented status, visibility, creator, assignee, and pagination filters.
- `amiqus_get_record`: Get record. Get one client verification record by ID, including current status and any requested expanded fields.
- `amiqus_list_record_steps`: List record steps. List checks, document requests, forms, and other steps attached to a client record.
- `amiqus_list_cases`: List cases. List cases in the current team, with documented status, visibility, assignee, client, reference, search, sorting, and pagination filters. Date sorting uses Amiqus fields such as created\_at and updated\_at.
- `amiqus_get_case`: Get case. Get one case, including case status, client reference, and requested expanded fields.
- `amiqus_list_case_items`: List case items. List records and other items associated with a case.
- `amiqus_list_case_reviews`: List case reviews. List reviews for a case with optional pagination and expanded fields.
- `amiqus_list_available_steps`: List available steps. List the verification checks and document steps enabled for the current team. This is catalog data; it does not start a check.
- `amiqus_case_status_summary`: Get case status summary. Get Amiqus's own aggregate case-status counts, optionally filtered by assignee, the time case statuses were updated, and visibility. Date-time filters accept ISO 8601 timestamps with a timezone offset. This is the vendor-provided aggregate endpoint.

### Your UsefulAPI plan (4)

- `amiqus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `amiqus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Amiqus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `amiqus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Amiqus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `amiqus_cancel_subscription`: Cancel the paid plan. Cancel every paid Amiqus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run amiqus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Amiqus in Claude or ChatGPT?

Check where one client's verification stands. Review open cases and their reviews. Summarize case counts by status. Confirm which checks the team can run. See [what you can do](https://usefulapi.io/amiqus/#uses) for the details.

### Is this an official Amiqus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Amiqus. The server calls the Amiqus API with your own Amiqus access, so it sees only the data that your account can see.

### How do I connect Amiqus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Amiqus by UsefulAPI** and the URL `https://amiqus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Amiqus personal access token**. Then turn on **Amiqus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http amiqus https://amiqus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/amiqus/#connect).

### How do I connect Amiqus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Amiqus by UsefulAPI** and the URL `https://amiqus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Amiqus personal access token**. Then install **Amiqus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Amiqus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Amiqus personal access token**. See [Before you connect](https://usefulapi.io/amiqus/#setup) for where to find it.

### Do I put my Amiqus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Amiqus personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Amiqus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Amiqus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Amiqus.

### Can the AI change my Amiqus data?

All 14 Amiqus tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`amiqus_usage_status` is free). They do not change the limits of the Amiqus API, which still apply. Each subscription covers this Amiqus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `amiqus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `amiqus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `amiqus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Amiqus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `amiqus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Amiqus MCP server page](https://usefulapi.io/amiqus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
