# Bill4Time MCP server

> Read Bill4Time clients, projects, time entries, expenses, invoices, payments, users and contacts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bill4Time).

- Server URL: https://bill4time.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bill4time/

## Connect Bill4Time to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bill4Time by UsefulAPI, URL https://bill4time.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bill4Time%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbill4time.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bill4time https://bill4time.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bill4time@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bill4Time by UsefulAPI' https://bill4time.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bill4time --url https://bill4time.usefulapi.io/mcp`, then `codex mcp login bill4time`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bill4Time by UsefulAPI, URL https://bill4time.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bill4Time by UsefulAPI, URL https://bill4time.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bill4time.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bill4Time API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Bill4Time under **Settings → API** tab. Use a v1 key. The key gives read access to your firm's billing data; this server only reads, and returns no private notes unless you ask. Your key is used only to call the Bill4Time API on your behalf; it is never shown to anyone. Delete the key in Bill4Time to disconnect.

## Example requests

- How many billable hours did we log last month, by person?
- Which invoices are still unpaid, and for which clients?
- Show the time entries for Acme Ltd from this week.
- What expenses did we record last month, and for which clients?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Bill4Time server only.

## Tools (12)

### Read only (8)

- `bill4time_list_clients`: List clients. List clients (id, name, billing name, email, phone, city, account manager, status, billing rate type, currency). Filter by status, exact client name, id or creation date. Street addresses and tax ids are not returned.
- `bill4time_list_projects`: List projects (matters). List projects (matters): id, name, client, status, billing method, rate overrides, assigned user, created/closed/due dates. Filter by status, billing method, client, id or creation date.
- `bill4time_list_time_entries`: List time entries. List time entries: client, project, user, entry date, billable and labor time, billable amount, rate, activity, ABA litigation code, billing status, invoice id, public description. Filter by client, project, user, invoice, entry date range or billing status. Private notes and contractor pay rates are not returned unless include\_private\_notes is set.
- `bill4time_list_expenses`: List expenses. List expenses: client, project, user, expense date, cost and sell price, quantity, type, billing status, invoice id, public description. Filter by client, project, user, invoice, expense date range, billing status or exact expense type. Private notes are not returned unless include\_private\_notes is set.
- `bill4time_list_invoices`: List invoices. List invoices: client, project, invoice date, status (prebill or finalized), paid status, totals (invoice, labor, expense, late fee), terms and notes. Filter by status, paid status, client, project, id or invoice date range.
- `bill4time_list_payments`: List payments. List payments: client, project, amount, date, type, method, public note. Filter by client, project, id or payment date range. Check numbers are not returned; the private note only with include\_private\_notes.
- `bill4time_list_users`: List users (timekeepers). List the firm's users: name, email, user type, status, department, position, billing and overtime rate. Birth dates, addresses, phone numbers and contractor pay rates are not returned. Filter by status or id.
- `bill4time_list_contacts`: List contacts. List contacts: name, email, work and mobile phone, city, status, creation date. Filter by status, id or creation date. Street addresses, home phone and notes are not returned.

### Your UsefulAPI plan (4)

- `bill4time_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bill4time_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bill4Time tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bill4time_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bill4Time (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bill4time_cancel_subscription`: Cancel the paid plan. Cancel every paid Bill4Time subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bill4time\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bill4Time in Claude or ChatGPT?

Total the billable hours by person for a period. Find unpaid invoices and the clients behind them. Review time entries for a client or matter. Review expenses by client and billing status. Check the payments you received. Look up clients, matters and contacts. See [what you can do](https://usefulapi.io/bill4time/#uses) for the details.

### Is this an official Bill4Time product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bill4Time. The server calls the Bill4Time API with your own Bill4Time access, so it sees only the data that your account can see.

### How do I connect Bill4Time to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bill4Time by UsefulAPI** and the URL `https://bill4time.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bill4Time API key**. Then turn on **Bill4Time by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bill4time https://bill4time.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bill4time/#connect).

### How do I connect Bill4Time to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bill4Time by UsefulAPI** and the URL `https://bill4time.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bill4Time API key**. Then install **Bill4Time by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bill4Time MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bill4Time API key**. See [Before you connect](https://usefulapi.io/bill4time/#setup) for where to find it.

### Do I put my Bill4Time key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bill4Time API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bill4Time credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bill4Time API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bill4Time.

### Can the AI change my Bill4Time data?

All 8 Bill4Time tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bill4time_usage_status` is free). They do not change the limits of the Bill4Time API, which still apply. Each subscription covers this Bill4Time server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bill4time_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bill4time_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bill4time_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bill4Time tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bill4time_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bill4Time MCP server page](https://usefulapi.io/bill4time/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
