# Combo MCP server

> Read shifts, contracts, absences and revenue; set revenue and employee ID mappings in Combo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Combo).

- Server URL: https://combo-rota.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/combo-rota/

## Connect Combo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Combo by UsefulAPI, URL https://combo-rota.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Combo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcombo-rota.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http combo-rota https://combo-rota.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install combo-rota@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Combo by UsefulAPI' https://combo-rota.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add combo-rota --url https://combo-rota.usefulapi.io/mcp`, then `codex mcp login combo-rota`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Combo by UsefulAPI, URL https://combo-rota.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Combo by UsefulAPI, URL https://combo-rota.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://combo-rota.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Combo Partner API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Combo → **Configuration → Intégration → Accès API** (owner, admin or HR role). The token is used only to call the Combo API for you and to derive a private account id; it is never shown to anyone. Not affiliated with or endorsed by Combo.

## Example requests

- How many shifts were planned at our main location last week, and how many were worked?
- Which employees have a contract ending in the next 30 days?
- Show the absences booked for next month at each location.
- Set today's actual revenue for the London location to 4,200.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Combo server only.

## Tools (17)

### Read only (11)

- `combo_list_locations`: List locations. List the locations this token can access, with their teams. Call this first: location ids are needed by most other tools.
- `combo_list_contracts`: List contracts. List the employee contracts active at one location on one day (default today). Personal identifiers are removed; salary fields stay.
- `combo_get_contract_history`: Get contract history. Get one original contract with all its amendments in date order. Use the original contract id, not an amendment id. Returns null when not found.
- `combo_list_ended_contracts`: List ended contracts. List contracts that ended in a date range at one location (by contract end date), 50 per page, oldest first. Use meta.has\_next\_page to read on.
- `combo_list_plannings`: List shifts. List planned and actual shifts in a date range, optionally for one location or team. Includes planned and real start and end times, breaks, notes and labels.
- `combo_get_shift`: Get shift. Get one shift by id, with its planned and real times, break, notes and label.
- `combo_list_absences`: List absences. List absences and time off (paid leave, sick leave and others) at one location in a date range.
- `combo_list_revenues`: List revenues. List estimated and actual revenue per location and day for the whole week that contains the given date.
- `combo_list_client_partners`: List client partners. List the client partners (outside systems such as a payroll provider) that can be linked to employees by their own identification codes.
- `combo_list_employee_id_mappings`: List employee ID mappings. List the employee codes that one client partner uses for Combo employees. Optionally filter by one code.
- `combo_get_employee_id_mapping`: Get employee ID mapping. Get one employee code mapping of a client partner.

### Changes data (2)

- `combo_upsert_revenue`: Set revenue for a day. WRITE: create or replace the revenue of one location on one day. Give amount (actual), estimated\_amount (forecast) or both. Replaces the stored value for that day.
- `combo_upsert_employee_id_mapping`: Set employee ID mapping. WRITE: link one employee to a client partner's own code. If a mapping already exists for the membership of that contract and this client partner, its code is replaced. Use the original contract id, not an amendment id.

### Your UsefulAPI plan (4)

- `combo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `combo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Combo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `combo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Combo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `combo_cancel_subscription`: Cancel the paid plan. Cancel every paid Combo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run combo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Combo in Claude or ChatGPT?

Compare planned and worked shifts per location. Plan renewals for ending and ended contracts. Check absences before planning a rota. Record the revenue of one day. Link employees to a payroll provider's codes. See [what you can do](https://usefulapi.io/combo-rota/#uses) for the details.

### Is this an official Combo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Combo. The server calls the Combo API with your own Combo access, so it sees only the data that your account can see.

### How do I connect Combo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Combo by UsefulAPI** and the URL `https://combo-rota.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Combo Partner API token**. Then turn on **Combo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http combo-rota https://combo-rota.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/combo-rota/#connect).

### How do I connect Combo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Combo by UsefulAPI** and the URL `https://combo-rota.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Combo Partner API token**. Then install **Combo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Combo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Combo Partner API token**. See [Before you connect](https://usefulapi.io/combo-rota/#setup) for where to find it.

### Do I put my Combo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Combo Partner API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Combo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Combo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Combo.

### Can the AI change my Combo data?

Yes, if you approve it. 2 of the 13 Combo tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`combo_usage_status` is free). They do not change the limits of the Combo API, which still apply. Each subscription covers this Combo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `combo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `combo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `combo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Combo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `combo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Combo MCP server page](https://usefulapi.io/combo-rota/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
