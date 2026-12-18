# Vchasno MCP server

> List incoming and outgoing document statuses in Vchasno. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vchasno).

- Server URL: https://vchasno.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vchasno/

## Connect Vchasno to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vchasno by UsefulAPI, URL https://vchasno.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vchasno%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvchasno.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vchasno https://vchasno.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vchasno@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vchasno by UsefulAPI' https://vchasno.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vchasno --url https://vchasno.usefulapi.io/mcp`, then `codex mcp login vchasno`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vchasno by UsefulAPI, URL https://vchasno.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vchasno by UsefulAPI, URL https://vchasno.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vchasno.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vchasno employee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Only a company administrator can generate an employee API token. Generate it in Vchasno under **Company settings → Employees**. Your company must have API access through the Integration plan or trial. Use a token for an employee with only the permissions you need. The token is sent to Vchasno in the Authorization header and is never shown to other users.

## Example requests

- Show me the outgoing documents waiting for a counterparty's signature.
- List incoming documents created this week.
- Find outgoing documents that are not marked processed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vchasno server only.

## Tools (6)

### Read only (2)

- `vchasno_list_documents`: List outgoing documents. List outgoing Vchasno EDO documents and their status. Supports the API's documented date, status, number, recipient, processed, and cursor filters. Pass next\_cursor from a complete response as cursor for the next page. If the hosted runtime says the result was cut, narrow the filters and restart instead of following that cursor. The has\_changed API filter is intentionally not exposed because reading it clears the changed flag.
- `vchasno_list_incoming_documents`: List incoming documents. List incoming Vchasno EDO documents and their status. Supports creation and sent-date filters, status, sender registration number, processed, and cursor filters. Pass next\_cursor from a complete response as cursor for the next page. If the hosted runtime says the result was cut, narrow the filters and restart instead of following that cursor.

### Your UsefulAPI plan (4)

- `vchasno_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vchasno_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vchasno tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vchasno_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vchasno (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vchasno_cancel_subscription`: Cancel the paid plan. Cancel every paid Vchasno subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vchasno\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vchasno in Claude or ChatGPT?

Review outgoing documents. Check incoming documents. Continue through document results. See [what you can do](https://usefulapi.io/vchasno/#uses) for the details.

### Is this an official Vchasno product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vchasno. The server calls the Vchasno API with your own Vchasno access, so it sees only the data that your account can see.

### How do I connect Vchasno to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vchasno by UsefulAPI** and the URL `https://vchasno.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vchasno employee API token**. Then turn on **Vchasno by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vchasno https://vchasno.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vchasno/#connect).

### How do I connect Vchasno to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vchasno by UsefulAPI** and the URL `https://vchasno.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vchasno employee API token**. Then install **Vchasno by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vchasno MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vchasno employee API token**. See [Before you connect](https://usefulapi.io/vchasno/#setup) for where to find it.

### Do I put my Vchasno key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vchasno employee API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vchasno credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vchasno API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vchasno.

### Can the AI change my Vchasno data?

All 2 Vchasno tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vchasno_usage_status` is free). They do not change the limits of the Vchasno API, which still apply. Each subscription covers this Vchasno server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vchasno_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vchasno_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vchasno_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vchasno tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vchasno_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vchasno MCP server page](https://usefulapi.io/vchasno/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
