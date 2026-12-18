# Checkbox Ukraine MCP server

> Read cashier shifts, fiscal receipts, and reports in Checkbox Ukraine. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Checkbox Ukraine).

- Server URL: https://checkbox-ua.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/checkbox-ua/

## Connect Checkbox Ukraine to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Checkbox Ukraine by UsefulAPI, URL https://checkbox-ua.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Checkbox%20Ukraine%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcheckbox-ua.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http checkbox-ua https://checkbox-ua.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install checkbox-ua@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Checkbox Ukraine by UsefulAPI' https://checkbox-ua.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add checkbox-ua --url https://checkbox-ua.usefulapi.io/mcp`, then `codex mcp login checkbox-ua`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Checkbox Ukraine by UsefulAPI, URL https://checkbox-ua.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Checkbox Ukraine by UsefulAPI, URL https://checkbox-ua.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://checkbox-ua.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cash-register license key** and **Cashier PIN code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a cashier PIN code and the cash-register license key from your Checkbox account. The customer account must authorize UsefulAPI as an integration or representative. Checkbox allows at most three active tokens per cashier; when that limit is reached, a new connection can replace the oldest token and disrupt another integration. Do not use production credentials for testing.

## Example requests

- Show me the current cashier and shift status.
- List recent fiscal receipts available to my cashier.
- Show the Z reports from this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Checkbox Ukraine server only.

## Tools (10)

### Read only (6)

- `checkboxua_get_cashier_profile`: Get cashier profile. Return the currently authenticated cashier profile.
- `checkboxua_get_current_shift`: Get current shift. Return the authenticated cashier's active shift and cash register, if any.
- `checkboxua_list_cash_registers`: List cash registers. List the customer's cash registers, optionally filtered by use status or fiscal number.
- `checkboxua_list_shifts`: List shifts. List cashier shifts, optionally filtered by status and a date range.
- `checkboxua_list_receipts`: List fiscal receipts. List fiscal receipts visible to this cashier. Use fiscal\_code or serial to filter (they cannot be combined). Without an active shift, the Checkbox API may return receipts across the organization.
- `checkboxua_list_reports`: List fiscal reports. List Checkbox X and Z reports, optionally filtered by date, shift, serial, or report type. If you omit both date and shift filters, Checkbox defaults to the current shift. This calls the vendor's report endpoint without recomputing totals.

### Your UsefulAPI plan (4)

- `checkboxua_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `checkboxua_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Checkbox Ukraine tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `checkboxua_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Checkbox Ukraine (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `checkboxua_cancel_subscription`: Cancel the paid plan. Cancel every paid Checkbox Ukraine subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run checkboxua\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Checkbox Ukraine in Claude or ChatGPT?

Check the cashier and active shift. Review cash registers and shifts. Find fiscal receipts. Review fiscal reports. See [what you can do](https://usefulapi.io/checkbox-ua/#uses) for the details.

### Is this an official Checkbox Ukraine product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Checkbox Ukraine. The server calls the Checkbox Ukraine API with your own Checkbox Ukraine access, so it sees only the data that your account can see.

### How do I connect Checkbox Ukraine to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Checkbox Ukraine by UsefulAPI** and the URL `https://checkbox-ua.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Cash-register license key** and **Cashier PIN code**. Then turn on **Checkbox Ukraine by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http checkbox-ua https://checkbox-ua.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/checkbox-ua/#connect).

### How do I connect Checkbox Ukraine to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Checkbox Ukraine by UsefulAPI** and the URL `https://checkbox-ua.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Cash-register license key** and **Cashier PIN code**. Then install **Checkbox Ukraine by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Checkbox Ukraine MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Cash-register license key** and **Cashier PIN code**. See [Before you connect](https://usefulapi.io/checkbox-ua/#setup) for where to find them.

### Do I put my Checkbox Ukraine key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Cash-register license key** and **Cashier PIN code**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Checkbox Ukraine credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Checkbox Ukraine API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Checkbox Ukraine.

### Can the AI change my Checkbox Ukraine data?

All 6 Checkbox Ukraine tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`checkboxua_usage_status` is free). They do not change the limits of the Checkbox Ukraine API, which still apply. Each subscription covers this Checkbox Ukraine server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `checkboxua_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `checkboxua_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `checkboxua_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Checkbox Ukraine tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `checkboxua_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Checkbox Ukraine MCP server page](https://usefulapi.io/checkbox-ua/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
