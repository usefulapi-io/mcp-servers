# Basimob MCP server

> Read leads, properties, sales and rentals; add leads, notes, tasks and appointments in Basimob. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Basimob).

- Server URL: https://basimob.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/basimob/

## Connect Basimob to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Basimob by UsefulAPI, URL https://basimob.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Basimob%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbasimob.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http basimob https://basimob.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install basimob@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Basimob by UsefulAPI' https://basimob.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add basimob --url https://basimob.usefulapi.io/mcp`, then `codex mcp login basimob`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Basimob by UsefulAPI, URL https://basimob.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Basimob by UsefulAPI, URL https://basimob.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://basimob.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Basimob API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in the Basimob CRM. The API is part of the Pro plan and up. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads came in this week and which stage are they in?
- Create a task for the broker on lead 1234 to call back tomorrow at 10:00.
- List the properties that are available for rent in São Paulo.
- Show the open rental occurrences and their estimated costs.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Basimob server only.

## Tools (34)

### Read only (25)

- `basimob_get_account`: Get the account behind this key. Show which real-estate agency this API key belongs to, the key's name and its permissions. Works with any valid key.
- `basimob_list_leads`: List leads. List leads (contacts in the sales funnel), newest first. Filter by funnel stage key, phone digits, email, name, or archived state.
- `basimob_get_lead`: Get a lead. Get one lead by id, with stage, owner, team, interest properties and developments.
- `basimob_list_activities`: List activities. List the agency timeline: notes, stage changes, visits and other CRM events. Filter by leadId for one lead's timeline.
- `basimob_list_properties`: List properties. List the agency's property catalogue with prices, features and address. Includes hidden and unavailable properties.
- `basimob_get_property`: Get a property. Get one property by id, in the same format as the list.
- `basimob_list_developments`: List developments. List real-estate developments (empreendimentos) with builder, stage and delivery date.
- `basimob_get_development`: Get a development. Get one development by id.
- `basimob_list_owners`: List property owners. List property owners with contact details and how many properties each one has.
- `basimob_list_sales`: List sales. List sales and sale proposals with status, stage, value and the responsible broker.
- `basimob_get_sale`: Get a sale. Get one sale or sale proposal by id.
- `basimob_list_financing_proposals`: List financing proposals. List mortgage (financing) proposals and their bank stage.
- `basimob_get_financing_proposal`: Get a financing proposal. Get one financing proposal by id.
- `basimob_list_simulations`: List financing simulations. List mortgage simulations made in the CRM or on the agency website: property value, down payment and term.
- `basimob_list_agenda`: List appointments. List visits and meetings in a time window.
- `basimob_list_tasks`: List tasks. List CRM tasks with status, priority and owner.
- `basimob_list_rental_contracts`: List rental contracts. List rental contracts (contratos de aluguel). Needs the rental area in the agency's plan.
- `basimob_get_rental_contract`: Get a rental contract. Get one rental contract by id.
- `basimob_list_rent_payments`: List rent installments. List rent installments (parcelas) with due date, status and contract.
- `basimob_list_inspections`: List inspections. List move-in and move-out inspection reports (vistorias).
- `basimob_list_occurrences`: List rental occurrences. List rental occurrences (maintenance, complaints, claims) with status and cost.
- `basimob_list_financial_entries`: List financial entries. List income and expense entries (lançamentos financeiros). Needs the finance permission on the key.
- `basimob_list_team`: List team members. List team members (brokers and staff) and teams of the agency.
- `basimob_list_goals`: List goals. List sales goals for the agency, a team or a person, for one month.
- `basimob_list_webhooks`: List webhook subscriptions. List the event subscriptions created by this key (URLs and event names).

### Changes data (5)

- `basimob_create_lead`: Create a lead. Create a lead in the agency funnel, as a website lead would be created: duplicate check, broker assignment, notification and outgoing webhooks.
- `basimob_add_lead_note`: Add a note to a lead. Append a note to the timeline of an existing lead.
- `basimob_move_lead_stage`: Move a lead to another stage. Move a lead to another funnel column. Use basimob\_list\_leads to see the current stage.
- `basimob_create_task`: Create a task. Create a CRM task. It notifies the responsible person, or the team when no person is set.
- `basimob_schedule_appointment`: Schedule an appointment. Create a visit, meeting or call in the agenda, as the CRM screen would. It notifies the person in charge.

### Your UsefulAPI plan (4)

- `basimob_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `basimob_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Basimob tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `basimob_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Basimob (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `basimob_cancel_subscription`: Cancel the paid plan. Cancel every paid Basimob subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run basimob\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Basimob in Claude or ChatGPT?

Review new leads and their funnel stage. Find properties to show a client. Plan the visits and tasks of the day. Follow sales and financing proposals. Review rental contracts, rent and occurrences. Add a lead and schedule a follow-up call. See [what you can do](https://usefulapi.io/basimob/#uses) for the details.

### Is this an official Basimob product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Basimob. The server calls the Basimob API with your own Basimob access, so it sees only the data that your account can see.

### How do I connect Basimob to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Basimob by UsefulAPI** and the URL `https://basimob.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Basimob API key**. Then turn on **Basimob by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http basimob https://basimob.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/basimob/#connect).

### How do I connect Basimob to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Basimob by UsefulAPI** and the URL `https://basimob.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Basimob API key**. Then install **Basimob by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Basimob MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Basimob API key**. See [Before you connect](https://usefulapi.io/basimob/#setup) for where to find it.

### Do I put my Basimob key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Basimob API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Basimob credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Basimob API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Basimob.

### Can the AI change my Basimob data?

Yes, if you approve it. 5 of the 30 Basimob tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`basimob_usage_status` is free). They do not change the limits of the Basimob API, which still apply. Each subscription covers this Basimob server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `basimob_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `basimob_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `basimob_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Basimob tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `basimob_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Basimob MCP server page](https://usefulapi.io/basimob/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
