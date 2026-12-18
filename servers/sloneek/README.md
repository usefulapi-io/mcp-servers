# Sloneek MCP server

> Read users, attendance summaries, absence options, countries, projects and documents in Sloneek. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sloneek).

- Server URL: https://sloneek.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sloneek/

## Connect Sloneek to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sloneek by UsefulAPI, URL https://sloneek.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sloneek%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsloneek.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sloneek https://sloneek.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sloneek@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sloneek by UsefulAPI' https://sloneek.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sloneek --url https://sloneek.usefulapi.io/mcp`, then `codex mcp login sloneek`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sloneek by UsefulAPI, URL https://sloneek.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sloneek by UsefulAPI, URL https://sloneek.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sloneek.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sloneek personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Sloneek under your profile → **Personal API tokens**. Sloneek shows the token once. It is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the monthly attendance summary for me in March.
- Which absence events can I use for my leave requests?
- List the countries our company may use.
- List the active HR documents I can see.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sloneek server only.

## Tools (10)

### Read only (6)

- `sloneek_list_users`: List company users. List company users with name, e-mail, teams, roles and enabled state. Filter by text, e-mail, name or enabled state. Only the account owner and administrators can use it; other roles get an authorization error.
- `sloneek_get_monthly_attendance_summary`: Get monthly attendance summary. Get the attendance summary of one user for one month: worked hours and balances. Omit user\_uuid to use the token's own user.
- `sloneek_list_absence_options`: List absence options. List the absence options for the token's user (or a given user): the users and their absence events, with their uuids. Any role may call it. Country options come from sloneek\_list\_countries.
- `sloneek_list_countries`: List allowed countries. List the countries that the company may use, with their uuids.
- `sloneek_list_client_projects`: List client projects. List client projects (the clients and their projects used for planning and time tracking) as a paginated list. Only the account owner and administrators can use it; other roles get an authorization error.
- `sloneek_list_documents`: List documents. List HR documents the token's user may see, with their type, approval status and archive state. Only administrators, document managers and users with permission on a document folder can use it; others get an authorization error.

### Your UsefulAPI plan (4)

- `sloneek_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sloneek_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sloneek tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sloneek_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sloneek (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sloneek_cancel_subscription`: Cancel the paid plan. Cancel every paid Sloneek subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sloneek\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sloneek in Claude or ChatGPT?

Read one user's monthly attendance. Find the absence options for a leave request. List company users and client projects. Find the HR documents you may see. See [what you can do](https://usefulapi.io/sloneek/#uses) for the details.

### Is this an official Sloneek product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sloneek. The server calls the Sloneek API with your own Sloneek access, so it sees only the data that your account can see.

### How do I connect Sloneek to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sloneek by UsefulAPI** and the URL `https://sloneek.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sloneek personal API token**. Then turn on **Sloneek by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sloneek https://sloneek.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sloneek/#connect).

### How do I connect Sloneek to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sloneek by UsefulAPI** and the URL `https://sloneek.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sloneek personal API token**. Then install **Sloneek by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sloneek MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sloneek personal API token**. See [Before you connect](https://usefulapi.io/sloneek/#setup) for where to find it.

### Do I put my Sloneek key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sloneek personal API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sloneek credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sloneek API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sloneek.

### Can the AI change my Sloneek data?

All 6 Sloneek tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sloneek_usage_status` is free). They do not change the limits of the Sloneek API, which still apply. Each subscription covers this Sloneek server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sloneek_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sloneek_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sloneek_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sloneek tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sloneek_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sloneek MCP server page](https://usefulapi.io/sloneek/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
