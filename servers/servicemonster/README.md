# ServiceMonster MCP server

> Read ServiceMonster customers, jobs, orders and schedules, and add customer notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ServiceMonster).

- Server URL: https://servicemonster.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/servicemonster/

## Connect ServiceMonster to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ServiceMonster by UsefulAPI, URL https://servicemonster.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ServiceMonster%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fservicemonster.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http servicemonster https://servicemonster.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install servicemonster@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ServiceMonster by UsefulAPI' https://servicemonster.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add servicemonster --url https://servicemonster.usefulapi.io/mcp`, then `codex mcp login servicemonster`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ServiceMonster by UsefulAPI, URL https://servicemonster.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ServiceMonster by UsefulAPI, URL https://servicemonster.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://servicemonster.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API User username** and **API User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a dedicated ServiceMonster API User, rather than a personal login. API access requires an eligible ServiceMonster plan. Real-account reads and note creation have not been tested; live invalid credentials receive the vendor's authentication rejection.

An administrator creates an API User in **Settings → API Users → +API User**. API access requires **Grow or Premier**. Choose **Read Only** for lookups; adding notes needs a role with note-writing permission. Your requested business/customer records pass through UsefulAPI to your chosen AI client and its LLM provider. Delete or revoke this API User in ServiceMonster to stop vendor access. Billing is per API username: changing its password keeps the same identity, but a different API User starts a separate usage/billing identity. This is an independent integration.

## Example requests

- Show the service schedule for tomorrow and the customers for each job.
- Which orders still have a balance due?
- Review this customer's service history and recent notes.
- Add a note to the selected customer's account after I review the wording.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API User, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API User, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API User, 1,000,000 tool calls / month

Each paid plan covers this ServiceMonster server only.

## Tools (45)

### Read only (40)

- `servicemonster_list_accounts`: List customer accounts. Customer accounts with names, contact details and account status. GET /v1/accounts; returns one page, not all matching records.
- `servicemonster_list_jobs`: List jobs. Jobs with account/order/route IDs, estimated times and status. GET /v1/jobs; returns one page, not all matching records.
- `servicemonster_list_orders`: List orders. Orders including estimates/invoices and available totals and balance information. GET /v1/orders; returns one page, not all matching records.
- `servicemonster_list_sites`: List service sites. Customer service locations and their addresses. GET /v1/sites; returns one page, not all matching records.
- `servicemonster_list_notes`: List notes. Notes attached to accounts, orders and sites. GET /v1/notes; returns one page, not all matching records.
- `servicemonster_list_tasks`: List tasks. Tasks; use returned fields to inspect assignments and follow-ups. GET /v1/tasks; returns one page, not all matching records.
- `servicemonster_list_routes`: List routes. Service routes; their IDs can filter the scheduling view. GET /v1/routes; returns one page, not all matching records.
- `servicemonster_list_employees`: List employees. Team members to resolve scheduling employee IDs. GET /v1/employees; returns one page, not all matching records.
- `servicemonster_list_serviceitems`: List service items. The company's service-item catalogue. GET /v1/serviceitems; returns one page, not all matching records.
- `servicemonster_list_mailactivities`: List mail activities. Mail activities logged in ServiceMonster, for all accounts. For one customer or order use servicemonster\_list\_account\_mailactivities or servicemonster\_list\_order\_mailactivities. The vendor does not document the fields: read them from the result. GET /v1/mailactivities; returns one page, not all matching records.
- `servicemonster_list_callactivities`: List call activities. Logged and planned calls with account ID, subject, category, status, due date and completion date. GET /v1/callactivities; returns one page, not all matching records.
- `servicemonster_list_reminders`: List reminders. Reminders with account/site IDs, name, start and end time, reminderTemplateID and transactionDateTime (when the reminder was dismissed or committed). The API has no endpoint for the templates. GET /v1/reminders; returns one page, not all matching records.
- `servicemonster_list_leadsources`: List lead sources. Marketing lead sources with campaignID (the record's own ID), name, category, active state, fmsCampaignID (related FillMySchedule campaign) and runOptionsXml (run options). An account's leadSourceID points to its lead source. The API has no endpoint for campaign steps, enrollment triggers or stop rules. GET /v1/leadsources; returns one page, not all matching records.
- `servicemonster_get_account`: Get one customer account. Read the selected record.
- `servicemonster_get_job`: Get one job. Read the selected record.
- `servicemonster_get_order`: Get one order. Read the selected record.
- `servicemonster_get_site`: Get one service site. Read the selected record.
- `servicemonster_get_note`: Get one note. Read the selected record.
- `servicemonster_get_route`: Get one route. Read the selected record.
- `servicemonster_get_mailactivity`: Get one mail activity. Read the selected record.
- `servicemonster_get_callactivity`: Get one call activity. Read the selected record.
- `servicemonster_get_reminder`: Get one reminder. Read the selected record.
- `servicemonster_get_leadsource`: Get one lead source. Read the selected record.
- `servicemonster_list_account_orders`: List an account's orders. Read one page of related records.
- `servicemonster_list_account_sites`: List an account's sites. Read one page of related records.
- `servicemonster_list_account_notes`: List an account's notes. Read one page of related records.
- `servicemonster_list_account_tasks`: List an account's tasks. Read one page of related records.
- `servicemonster_list_account_mailactivities`: List an account's mail activities. Read one page of related records.
- `servicemonster_list_account_callactivities`: List an account's call activities. Read one page of related records.
- `servicemonster_list_order_jobs`: List an order's jobs. Read one page of related records.
- `servicemonster_list_order_lineitems`: List an order's line items. Read one page of related records.
- `servicemonster_list_order_notes`: List an order's notes. Read one page of related records.
- `servicemonster_list_order_tasks`: List an order's tasks. Read one page of related records.
- `servicemonster_list_order_mailactivities`: List an order's mail activities. Read one page of related records.
- `servicemonster_list_order_callactivities`: List an order's call activities. Read one page of related records.
- `servicemonster_list_job_timelogs`: List a job's time logs. Read one page of related records.
- `servicemonster_list_site_noteactivities`: List a site's note activities. Read one page of related records.
- `servicemonster_get_account_profile`: Get customer account profile. Read the account's service/order history statistics and available balance information.
- `servicemonster_list_scheduling`: Read the service schedule. GET /v1/scheduling. Defaults to today through7days ahead at the vendor. Use startDate/endDate for a bounded period; dates follow the company's scheduling context. Flattened event view, optionally one route.
- `servicemonster_list_scheduleitems`: Read detailed schedule items. GET /v1/scheduleitems. Defaults to today through7days ahead at the vendor. Use startDate/endDate for a bounded period; dates follow the company's scheduling context. Returns each event and its associated job/activity/reminder/event details.

### Changes data (1)

- `servicemonster_create_note`: Add a customer, order or site note. Create a note immediately (POST /v1/notes); no preview or separate confirmation is enforced. Requires an API User permitted to create notes; Read Only cannot write. Specify accountID, orderID or siteID; orderID and siteID cannot be combined. Ask the user to review the exact record and text before calling. No scheduling or messaging is performed.

### Your UsefulAPI plan (4)

- `servicemonster_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `servicemonster_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ServiceMonster tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `servicemonster_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ServiceMonster (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `servicemonster_cancel_subscription`: Cancel the paid plan. Cancel every paid ServiceMonster subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run servicemonster\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ServiceMonster in Claude or ChatGPT?

Review a customer's service history. Check the service schedule. Review orders with balances due. Add a note to a customer account. See [what you can do](https://usefulapi.io/servicemonster/#uses) for the details.

### Is this an official ServiceMonster product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ServiceMonster. The server calls the ServiceMonster API with your own ServiceMonster access, so it sees only the data that your account can see.

### How do I connect ServiceMonster to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ServiceMonster by UsefulAPI** and the URL `https://servicemonster.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API User username** and **API User password**. Then turn on **ServiceMonster by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http servicemonster https://servicemonster.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/servicemonster/#connect).

### How do I connect ServiceMonster to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ServiceMonster by UsefulAPI** and the URL `https://servicemonster.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API User username** and **API User password**. Then install **ServiceMonster by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ServiceMonster MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API User username** and **API User password**. See [Before you connect](https://usefulapi.io/servicemonster/#setup) for where to find them.

### Do I put my ServiceMonster key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API User username** and **API User password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ServiceMonster credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ServiceMonster API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ServiceMonster.

### Can the AI change my ServiceMonster data?

Yes, if you approve it. 1 of the 41 ServiceMonster tools can create or change data. The other 40 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`servicemonster_usage_status` is free). They do not change the limits of the ServiceMonster API, which still apply. Each subscription covers this ServiceMonster server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `servicemonster_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `servicemonster_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `servicemonster_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ServiceMonster tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `servicemonster_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ServiceMonster MCP server page](https://usefulapi.io/servicemonster/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
