# ifthenpay MCP server

> List completed payments and summarize gross amounts in ifthenpay. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ifthenpay).

- Server URL: https://ifthenpay.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ifthenpay/

## Connect ifthenpay to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ifthenpay by UsefulAPI, URL https://ifthenpay.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ifthenpay%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fifthenpay.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ifthenpay https://ifthenpay.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ifthenpay@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ifthenpay by UsefulAPI' https://ifthenpay.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ifthenpay --url https://ifthenpay.usefulapi.io/mcp`, then `codex mcp login ifthenpay`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ifthenpay by UsefulAPI, URL https://ifthenpay.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ifthenpay by UsefulAPI, URL https://ifthenpay.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ifthenpay.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ifthenpay Backoffice Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the Backoffice Key in your ifthenpay merchant onboarding documents. The key is used only to read payment records from your account; it is not shown to other users.

## Example requests

- List my completed ifthenpay payments
- Summarize completed payment volume by month

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ifthenpay server only.

## Tools (6)

### Read only (2)

- `ifthenpay_list_payments`: List ifthenpay payments. List completed payments returned by ifthenpay, with optional date and payment filters. The vendor documents up to 1,000 recent rows for an unfiltered request; pagination is not documented. API: GET /ifmbws/ifmbws.asmx/getPaymentsJsonV2. This reads payment records only.
- `ifthenpay_payments_summary`: Summarize ifthenpay payments. Summarize completed ifthenpay payments in one currency (EUR), grouped by day or month, for up to 366 calendar dates inclusive (to may be at most 365 days after from). Totals use gross Valor in euro cents; fees and net settlement values are not included. Returns up to limit groups (default 100, maximum 500); rows\_left\_out counts omitted groups. Paid plans see every row returned up to that limit; Free receives the runtime's five-row preview. The API documents up to 1,000 recent rows for an unfiltered request and no pagination; complete is false if 1,000 rows are returned or any records cannot be included. Rows are sorted by largest amount first. API: GET /ifmbws/ifmbws.asmx/getPaymentsJsonV2. No payment or refund actions are performed. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `ifthenpay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ifthenpay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ifthenpay tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ifthenpay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ifthenpay (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ifthenpay_cancel_subscription`: Cancel the paid plan. Cancel every paid ifthenpay subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ifthenpay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ifthenpay in Claude or ChatGPT?

Review completed payment records. Summarize gross payment amounts by month. Summarize gross payment amounts by day. See [what you can do](https://usefulapi.io/ifthenpay/#uses) for the details.

### Is this an official ifthenpay product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ifthenpay. The server calls the ifthenpay API with your own ifthenpay access, so it sees only the data that your account can see.

### How do I connect ifthenpay to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ifthenpay by UsefulAPI** and the URL `https://ifthenpay.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ifthenpay Backoffice Key**. Then turn on **ifthenpay by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ifthenpay https://ifthenpay.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ifthenpay/#connect).

### How do I connect ifthenpay to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ifthenpay by UsefulAPI** and the URL `https://ifthenpay.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ifthenpay Backoffice Key**. Then install **ifthenpay by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ifthenpay MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ifthenpay Backoffice Key**. See [Before you connect](https://usefulapi.io/ifthenpay/#setup) for where to find it.

### Do I put my ifthenpay key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ifthenpay Backoffice Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ifthenpay credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ifthenpay API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ifthenpay.

### Can the AI change my ifthenpay data?

All 2 ifthenpay tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ifthenpay_usage_status` is free). They do not change the limits of the ifthenpay API, which still apply. Each subscription covers this ifthenpay server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ifthenpay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ifthenpay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ifthenpay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ifthenpay tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ifthenpay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ifthenpay MCP server page](https://usefulapi.io/ifthenpay/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
