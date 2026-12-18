# Lawcus MCP server

> Read Lawcus contacts, matters, leads, time and billing reports; create contacts and tasks. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Lawcus).

- Server URL: https://lawcus.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/lawcus/

## Connect Lawcus to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Lawcus by UsefulAPI, URL https://lawcus.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Lawcus%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flawcus.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http lawcus https://lawcus.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install lawcus@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Lawcus by UsefulAPI' https://lawcus.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add lawcus --url https://lawcus.usefulapi.io/mcp`, then `codex mcp login lawcus`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Lawcus by UsefulAPI, URL https://lawcus.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Lawcus by UsefulAPI, URL https://lawcus.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://lawcus.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Where is your Lawcus firm hosted?** and **Lawcus API long-life token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Lawcus click your **profile icon → Settings → API Tokens → Add**, pick the type **API long-life token** and copy it (it is shown once). The token acts with the permissions of its user; for limited access, give a dedicated user a custom role first. API access needs a Lawcus plan that includes it. Your token is used only to call the Lawcus API on your behalf; it is never shown to anyone.

## Example requests

- Which of my open matters have a trust balance above $5,000?
- Show last month's accounts receivable report, grouped by client.
- List the new leads from the past two weeks and their contact details.
- Create a task on the Smith matter to file the motion by Friday and assign it to Jane.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Lawcus server only.

## Tools (31)

### Read only (25)

- `lawcus_get_me`: Get my Lawcus user. Lawcus: the user the API token belongs to (id, uuid, name, timezone, role such as OWNER/ADMIN/MEMBER).
- `lawcus_get_firm`: Get firm details. Lawcus: the firm (team) details: name, address, currency, locale and phone numbers.
- `lawcus_list_team_members`: List team members. Lawcus: the people on the firm's team with id, uuid, name, role and hourly rate. Ids are used in matter, task and report filters.
- `lawcus_search`: Search Lawcus. Lawcus: global search across contacts, matters and leads for a keyword.
- `lawcus_list_contacts`: List contacts. Lawcus: list contacts (people and companies; clients are contacts), filterable by name, email, type or update date. Paged with skip/take.
- `lawcus_get_contact`: Get a contact. Lawcus: one contact by UUID, with addresses, phones, emails and custom fields.
- `lawcus_list_matters`: List matters. Lawcus: list matters (cases) with status, client, billing type, trust and retainer balances. Filter by status, name, number, client or dates. Paged with skip/take; the reply also carries opened/closed counts.
- `lawcus_get_matter`: Get a matter. Lawcus: one matter by UUID with its client, workflow stage, billing settings, balances and custom fields.
- `lawcus_list_leads`: List leads. Lawcus: list leads (prospective matters) with client contact details and pipeline stage. Paged with skip/take.
- `lawcus_get_lead`: Get a lead. Lawcus: one lead by UUID.
- `lawcus_list_lead_sources`: List lead sources. Lawcus: the firm's lead sources (Website, Referral, Google, ...). Ids go into lead and contact filters.
- `lawcus_list_workflows`: List workflows. Lawcus: the workflows (matter and lead pipelines) with their ids.
- `lawcus_list_workflow_stages`: List workflow stages. Lawcus: the stages of one workflow (pipeline).
- `lawcus_list_tasks`: List tasks. Lawcus: list tasks, optionally by completion, assignee, matter or tag. The API returns the whole list; the reply is cut to `limit`.
- `lawcus_list_time_entries`: List time entries. Lawcus: time entries (hours worked, rate, total, matter, invoiced or not). The API returns all entries; filter here by matter and date range, reply cut to `limit`.
- `lawcus_list_expenses`: List expenses. Lawcus: expenses logged against matters. The API returns all expenses; filter here by matter and date range, reply cut to `limit`.
- `lawcus_list_billing_items`: List billing items. Lawcus: billable activity (time entries, expenses and flat fees) with payment details, filterable by date range, user, practice area, matter, client and invoiced state. Also returns time totals for today/week/month/year.
- `lawcus_list_interactions`: List interactions. Lawcus: logged client interactions (emails, calls, secure messages) with subject, matter and contact. Paged with skip/paginate.
- `lawcus_report_accounts_receivable`: Accounts receivable report. Lawcus report (needs the Admin role): unpaid invoices by age (who owes the firm what).
- `lawcus_report_matter_balance`: Matter balance report. Lawcus report (needs the Admin role): balance summary of all matters, optionally trust balances only.
- `lawcus_report_revenue`: Attorney revenue report. Lawcus report (needs the Admin role): revenue by attorney for a period.
- `lawcus_report_time_entries`: Time entries summary report. Lawcus report (needs the Admin role): time entries summarized per user for a period.
- `lawcus_report_payments_collected`: Payments collected report. Lawcus report (needs the Admin role): payments the firm collected in a period.
- `lawcus_report_invoice_history`: Invoice history report. Lawcus report (needs the Admin role): summary of issued invoices for a period.
- `lawcus_report_client_trust`: Client trust balance report. Lawcus report (needs the Admin role): client trust (IOLTA) balances; zero balances hidden unless display\_zero is true.

### Changes data (2)

- `lawcus_create_contact`: Create a contact. WRITE: create a new contact in Lawcus (a person or a company). It does not send anything to the contact. Person needs first\_name and last\_name; Company needs name. Check lawcus\_list\_contacts first to avoid duplicates.
- `lawcus_create_task`: Create a task. WRITE: create a task in Lawcus, optionally on a matter and assigned to team members. Lawcus may email or SMS the assignees if reminders are set; no reminders are set by this tool.

### Your UsefulAPI plan (4)

- `lawcus_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `lawcus_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Lawcus tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `lawcus_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Lawcus (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `lawcus_cancel_subscription`: Cancel the paid plan. Cancel every paid Lawcus subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run lawcus\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Lawcus in Claude or ChatGPT?

Find matters with their status and trust balance. Review new leads and where they came from. Run billing and receivable reports for a period. Review time entries, expenses and billing items. Look up or add a contact. Create a task on a matter and assign it. See [what you can do](https://usefulapi.io/lawcus/#uses) for the details.

### Is this an official Lawcus product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Lawcus. The server calls the Lawcus API with your own Lawcus access, so it sees only the data that your account can see.

### How do I connect Lawcus to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Lawcus by UsefulAPI** and the URL `https://lawcus.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Where is your Lawcus firm hosted?** and **Lawcus API long-life token**. Then turn on **Lawcus by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http lawcus https://lawcus.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/lawcus/#connect).

### How do I connect Lawcus to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Lawcus by UsefulAPI** and the URL `https://lawcus.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Where is your Lawcus firm hosted?** and **Lawcus API long-life token**. Then install **Lawcus by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Lawcus MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Where is your Lawcus firm hosted?** and **Lawcus API long-life token**. See [Before you connect](https://usefulapi.io/lawcus/#setup) for where to find them.

### Do I put my Lawcus key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Where is your Lawcus firm hosted?** and **Lawcus API long-life token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Lawcus credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Lawcus API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Lawcus.

### Can the AI change my Lawcus data?

Yes, if you approve it. 2 of the 27 Lawcus tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`lawcus_usage_status` is free). They do not change the limits of the Lawcus API, which still apply. Each subscription covers this Lawcus server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `lawcus_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `lawcus_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `lawcus_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Lawcus tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `lawcus_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Lawcus MCP server page](https://usefulapi.io/lawcus/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
