# Aurora Solar MCP server

> Read projects, designs, pricing and financings; update projects and notes in Aurora Solar. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Aurora Solar).

- Server URL: https://aurora-solar.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aurora-solar/

## Connect Aurora Solar to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Aurora Solar by UsefulAPI, URL https://aurora-solar.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Aurora%20Solar%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faurora-solar.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aurora-solar https://aurora-solar.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aurora-solar@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Aurora Solar by UsefulAPI' https://aurora-solar.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aurora-solar --url https://aurora-solar.usefulapi.io/mcp`, then `codex mcp login aurora-solar`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Aurora Solar by UsefulAPI, URL https://aurora-solar.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Aurora Solar by UsefulAPI, URL https://aurora-solar.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aurora-solar.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aurora API key** and **Aurora tenant id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An Admin creates the key in Aurora → **Settings → API Tokens**. A restricted key is the safest choice: allow only the actions you need. The tenant id is shown on the same page. Your key is used only to call the Aurora API on your behalf and to derive a private account id.

## Example requests

- List my newest Aurora projects and their status.
- Show the system size, price per watt and financing options of the latest design on the Miller project.
- Which design requests are still waiting for an answer?
- Change the status of the Smith project to Sold and add a note about the signed agreement.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Aurora Solar server only.

## Tools (32)

### Read only (26)

- `aurora_get_tenant`: Get the tenant. Get metadata about your Aurora tenant: name, status, address, currency, units and the list of project statuses. Good first call.
- `aurora_list_users`: List users. List users of the tenant. Optional filters by email, external provider id or partner id.
- `aurora_list_teams`: List teams. List teams of the tenant, sorted by name (Grow and Scale plans only).
- `aurora_list_projects`: List projects. List projects, newest first: id, name, created\_at, property\_address and tags.
- `aurora_get_project`: Get a project. Get one project by id: customer details, address, status, owner and team.
- `aurora_get_project_note`: Get the project note. Get the free-text note of a project.
- `aurora_get_consumption_profile`: Get the consumption profile. Get the energy consumption profile of a project: utility, rate, monthly energy and bills.
- `aurora_get_project_bill_summary`: Get the project bill summary. Get the estimated year-1 utility bill summary of a project before solar.
- `aurora_list_agreements`: List agreements. List the sales agreements of a project, newest first.
- `aurora_get_ahj`: Get an AHJ. Get an Authority Having Jurisdiction (permit office) with its general and structural requirements.
- `aurora_list_designs`: List designs of a project. List the designs of one project.
- `aurora_get_design`: Get a design. Get one design: name, project, milestone, imagery and lidar source.
- `aurora_get_design_summary`: Get a design summary. Get the design summary: system sizes, bill of materials, arrays, inverters, batteries and energy production.
- `aurora_get_roof_summary`: Get a roof summary. Get the summary of all roofs of a design.
- `aurora_get_design_pricing`: Get design pricing. Get the pricing of a design: method, price per watt, adders, incentives and breakdown.
- `aurora_get_design_bill_summary`: Get the design bill summary. Get the estimated year-1 utility bill summary of a design with solar.
- `aurora_list_financings`: List financings. List the financing options of a design (cash, loan, lease, PPA).
- `aurora_list_design_assets`: List design assets. List the files of a design (screenshots, DXF, racking documents) with download links.
- `aurora_get_web_proposal`: Get the web proposal link. Get the customer-facing Web Proposal URL of a design and whether it expired.
- `aurora_list_orders`: List orders. List leads (orders) of the tenant, newest first.
- `aurora_get_order`: Get an order. Get one order: customer contact, address, phase, seller and notes.
- `aurora_list_design_requests`: List design requests. List design requests, newest first, optionally by status.
- `aurora_list_modules`: List solar modules. List the solar modules enabled for the tenant.
- `aurora_list_inverters`: List inverters. List the inverters enabled for the tenant.
- `aurora_list_proposal_templates`: List proposal templates. List proposal templates, optionally only enabled or default ones.
- `aurora_list_webhooks`: List webhooks. List the webhooks of the tenant.

### Changes data (2)

- `aurora_update_project`: Update a project. WRITE: change fields of an existing project (name, status, customer contact, mailing address). Only the fields you pass change. Use aurora\_get\_tenant to see valid statuses.
- `aurora_update_project_note`: Update the project note. WRITE: replace the content of a project's note with the given text (the old text is overwritten; read it first with aurora\_get\_project\_note).

### Your UsefulAPI plan (4)

- `aurora_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aurora_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Aurora Solar tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aurora_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Aurora Solar (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aurora_cancel_subscription`: Cancel the paid plan. Cancel every paid Aurora Solar subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aurora\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Aurora Solar in Claude or ChatGPT?

List the newest projects and their status. Compare the design of a project with its price. Check the financing options for a design. Find the design requests that wait for an answer. Compare utility bills before and after solar. Update the status and note of a project. See [what you can do](https://usefulapi.io/aurora-solar/#uses) for the details.

### Is this an official Aurora Solar product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Aurora Solar. The server calls the Aurora Solar API with your own Aurora Solar access, so it sees only the data that your account can see.

### How do I connect Aurora Solar to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Aurora Solar by UsefulAPI** and the URL `https://aurora-solar.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Aurora API key** and **Aurora tenant id**. Then turn on **Aurora Solar by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aurora-solar https://aurora-solar.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aurora-solar/#connect).

### How do I connect Aurora Solar to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Aurora Solar by UsefulAPI** and the URL `https://aurora-solar.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Aurora API key** and **Aurora tenant id**. Then install **Aurora Solar by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Aurora Solar MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Aurora API key** and **Aurora tenant id**. See [Before you connect](https://usefulapi.io/aurora-solar/#setup) for where to find them.

### Do I put my Aurora Solar key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Aurora API key** and **Aurora tenant id**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Aurora Solar credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Aurora Solar API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Aurora Solar.

### Can the AI change my Aurora Solar data?

Yes, if you approve it. 2 of the 28 Aurora Solar tools can create or change data. The other 26 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aurora_usage_status` is free). They do not change the limits of the Aurora Solar API, which still apply. Each subscription covers this Aurora Solar server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aurora_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aurora_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aurora_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Aurora Solar tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aurora_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Aurora Solar MCP server page](https://usefulapi.io/aurora-solar/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
