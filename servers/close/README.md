# Close MCP server

> Search leads, read activity; create leads, notes and tasks; update leads, tasks and deals in Close. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Close).

- Server URL: https://close.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/close/

## Connect Close to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Close by UsefulAPI, URL https://close.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Close%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclose.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http close https://close.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install close@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Close by UsefulAPI' https://close.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add close --url https://close.usefulapi.io/mcp`, then `codex mcp login close`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Close by UsefulAPI, URL https://close.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Close by UsefulAPI, URL https://close.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://close.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Close API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Close → **Settings → Developer → API Keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads are in the Proposal status, and who owns them?
- Find the lead for Acme Corp and show its latest activity.
- Add a note to the Globex lead: called, asked for pricing, follow up Monday.
- Create a task to call the Initech contact on 2027-01-15.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Close server only.

## Tools (24)

### Read only (12)

- `close_whoami`: Show the connected user. Show the Close user and organization this API key belongs to. Good first call to confirm the connection.
- `close_list_users`: List users. List the users (sales reps and admins) in the organization. Use their ids as assigned\_to.
- `close_list_lead_statuses`: List lead statuses. List the lead statuses of the organization, in order. Use their ids as status\_id.
- `close_list_opportunity_statuses`: List opportunity statuses. List the opportunity statuses (pipeline stages) of the organization.
- `close_list_pipelines`: List pipelines. List the opportunity pipelines and the statuses in each.
- `close_list_leads`: List leads. List leads (companies or accounts) in the organization, one page at a time. Use close\_search\_leads to find a lead by name.
- `close_get_lead`: Get a lead. Fetch one lead with its name, status, addresses and custom fields.
- `close_search_leads`: Search leads by name. Find leads whose name contains every word in the text (full words). Uses Close's Advanced Filtering.
- `close_list_contacts`: List contacts. List contacts (people), optionally only those on one lead.
- `close_list_opportunities`: List opportunities. List opportunities (deals), optionally filtered by lead or status.
- `close_list_activities`: List activities on a lead. List the activity timeline of one lead: notes, calls, emails, status changes. Close API: GET /activity/ with lead\_id.
- `close_list_tasks`: List tasks. List lead tasks (action items with a due date), optionally filtered by lead, assignee or completion.

### Changes data (8)

- `close_create_lead`: Create a lead. Create a lead (a company or account). Close API: POST /lead/. Creates a record; no delete tool exists.
- `close_update_lead`: Update a lead. Change the name, website, description or status of a lead. Only the fields you pass change.
- `close_create_contact`: Create a contact. Add a contact (a person) to a lead.
- `close_create_note`: Add a note to a lead. Add a plain-text note to a lead's activity timeline.
- `close_create_task`: Create a task. Create a follow-up task on a lead with an optional due date and assignee. Close may email the assignee.
- `close_update_task`: Complete or reassign a task. Mark a task complete or open again, or change its assignee.
- `close_create_opportunity`: Create an opportunity. Create a deal (opportunity) on a lead, with an optional value in cents, status and win likelihood.
- `close_update_opportunity`: Update an opportunity. Move an opportunity to another status, or change its value, likelihood or note. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `close_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `close_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Close tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `close_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Close (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `close_cancel_subscription`: Cancel the paid plan. Cancel every paid Close subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run close\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Close in Claude or ChatGPT?

Find a lead and its latest activity. Review pipelines and open deals. Log a call note on a lead. Create a follow-up task. Move a deal to another stage. Add a lead and its contact person. See [what you can do](https://usefulapi.io/close/#uses) for the details.

### Is this an official Close product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Close. The server calls the Close API with your own Close access, so it sees only the data that your account can see.

### How do I connect Close to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Close by UsefulAPI** and the URL `https://close.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Close API key**. Then turn on **Close by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http close https://close.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/close/#connect).

### How do I connect Close to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Close by UsefulAPI** and the URL `https://close.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Close API key**. Then install **Close by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Close MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Close API key**. See [Before you connect](https://usefulapi.io/close/#setup) for where to find it.

### Do I put my Close key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Close API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Close credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Close API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Close.

### Can the AI change my Close data?

Yes, if you approve it. 8 of the 20 Close tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`close_usage_status` is free). They do not change the limits of the Close API, which still apply. Each subscription covers this Close server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `close_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `close_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `close_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Close tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `close_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Close MCP server page](https://usefulapi.io/close/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
