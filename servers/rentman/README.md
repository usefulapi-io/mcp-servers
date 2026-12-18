# Rentman MCP server

> Read projects, equipment, crew and invoices, and create contacts and projects in Rentman. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rentman).

- Server URL: https://rentman.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rentman/

## Connect Rentman to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rentman by UsefulAPI, URL https://rentman.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rentman%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frentman.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rentman https://rentman.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rentman@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rentman by UsefulAPI' https://rentman.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rentman --url https://rentman.usefulapi.io/mcp`, then `codex mcp login rentman`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rentman by UsefulAPI, URL https://rentman.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rentman by UsefulAPI, URL https://rentman.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rentman.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentman API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Rentman → **Configuration → Integrations**. The token acts as the user who creates it, with that user's role permissions. Creating a new token makes the previous one stop working. Your token is used only to call the Rentman API on your behalf.

## Example requests

- Which projects start this week, and which equipment is still unassigned?
- Show the contacts in the Netherlands with an email address.
- List the open tasks linked to the Autumn Conference project.
- How many serial numbers do we have for our Yamaha mixers, and where are they?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rentman server only.

## Tools (31)

### Read only (25)

- `rentman_list_projects`: List projects. List projects (jobs with dates, status and totals). Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_contacts`: List contacts. List contacts (customers, suppliers and companies). Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_contact_persons`: List contact persons. List contact persons linked to contacts. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_crew`: List crew. List crew members (staff and freelancers). Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_equipment`: List equipment. List equipment items and their stock. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_serial_numbers`: List serial numbers. List serial numbers of tracked equipment. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_stock_movements`: List stock movements. List stock movements between locations. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_project_equipment`: List project equipment. List equipment planned on projects. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_project_crew`: List project crew. List crew planned on projects. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_appointments`: List appointments. List crew appointments and planning blocks. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_tasks`: List tasks. List tasks, optionally linked to projects, contacts or crew. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_time_registrations`: List time registrations. List registered crew hours. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_project_costs`: List project costs. List project cost lines. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_payments`: List payments. List payments received against invoices. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_invoices`: List invoices. List invoices. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_quotes`: List quotes. List quotations. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_project_requests`: List project requests. List incoming project requests. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_subrentals`: List subrentals. List equipment subrented from other companies. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_list_project_statuses`: List project statuses. List project status definitions. Paged: use limit, and pass next\_page\_url to fetch the next page.
- `rentman_get_project`: Get project. Get one project by id.
- `rentman_get_contact`: Get contact. Get one contact by id.
- `rentman_get_crew`: Get crew member. Get one crew member by id.
- `rentman_get_equipment`: Get equipment. Get one equipment item by id.
- `rentman_get_invoice`: Get invoice. Get one invoice by id.
- `rentman_get_task`: Get task. Get one task by id.

### Changes data (2)

- `rentman_create_contact`: Create contact. Create a contact (a private person or a company) in Rentman. Each call adds a new record, so search with rentman\_list\_contacts first.
- `rentman_create_project`: Create project. Create a project (a job) in Rentman. Each call adds a new project, so search with rentman\_list\_projects first.

### Your UsefulAPI plan (4)

- `rentman_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rentman_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rentman tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rentman_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rentman (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rentman_cancel_subscription`: Cancel the paid plan. Cancel every paid Rentman subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rentman\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rentman in Claude or ChatGPT?

See which projects start this week. Check stock and serial numbers of equipment. Review open tasks and incoming project requests. Check invoices and payments received. Add a new customer or project. See [what you can do](https://usefulapi.io/rentman/#uses) for the details.

### Is this an official Rentman product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rentman. The server calls the Rentman API with your own Rentman access, so it sees only the data that your account can see.

### How do I connect Rentman to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rentman by UsefulAPI** and the URL `https://rentman.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rentman API token**. Then turn on **Rentman by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rentman https://rentman.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rentman/#connect).

### How do I connect Rentman to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rentman by UsefulAPI** and the URL `https://rentman.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rentman API token**. Then install **Rentman by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rentman MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rentman API token**. See [Before you connect](https://usefulapi.io/rentman/#setup) for where to find it.

### Do I put my Rentman key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rentman API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rentman credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rentman API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rentman.

### Can the AI change my Rentman data?

Yes, if you approve it. 2 of the 27 Rentman tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rentman_usage_status` is free). They do not change the limits of the Rentman API, which still apply. Each subscription covers this Rentman server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rentman_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rentman_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rentman_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rentman tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rentman_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rentman MCP server page](https://usefulapi.io/rentman/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
