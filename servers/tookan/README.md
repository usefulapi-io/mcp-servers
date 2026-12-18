# Tookan MCP server

> Read Tookan tasks, agents, teams and customers; create delivery tasks and assign agents. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tookan).

- Server URL: https://tookan.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tookan/

## Connect Tookan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tookan by UsefulAPI, URL https://tookan.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tookan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftookan.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tookan https://tookan.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tookan@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tookan by UsefulAPI' https://tookan.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tookan --url https://tookan.usefulapi.io/mcp`, then `codex mcp login tookan`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tookan by UsefulAPI, URL https://tookan.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tookan by UsefulAPI, URL https://tookan.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tookan.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tookan V2 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Tookan → **Settings → API Keys** (V2 section). Your key is used only to call the Tookan API on your behalf and to look up your account id; it is never shown to anyone.

## Example requests

- How many delivery tasks succeeded and how many failed this week?
- Which tasks are scheduled for today and who is assigned?
- Where is driver Tom Brown right now, and what is he working on?
- Find the customer with phone number 555-0100.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Tookan server only.

## Tools (19)

### Read only (12)

- `tookan_get_account`: Get account. The connected Tookan account (admin user): user\_id, email, name, company name and address. Good first call.
- `tookan_list_tasks`: List tasks. List tasks (Tookan calls them jobs) of one task type within a date range of the task date (at most 31 days, within the last 31 days). Paginated: one Tookan page per call (page, default 1). Filter by status, agent (fleet\_id), team, customer, job ids or your order ids. Task status codes: 0 assigned, 1 started, 2 successful, 3 failed, 4 in progress/arrived, 6 unassigned, 7 accepted/acknowledged, 8 declined, 9 cancelled, 10 deleted.
- `tookan_get_tasks`: Get task details. Full details of up to 100 tasks by job id: customer, addresses, agent (fleet\_id/fleet\_name), status, timestamps (started/arrived/completed), tracking link, custom fields; optionally the status history. Task status codes: 0 assigned, 1 started, 2 successful, 3 failed, 4 in progress/arrived, 6 unassigned, 7 accepted/acknowledged, 8 declined, 9 cancelled, 10 deleted.
- `tookan_get_tasks_by_order_id`: Get tasks by order id. Full details of the tasks carrying the given order ids (the reference you set when creating a task).
- `tookan_get_task_stats`: Task statistics. Task counts per status (e.g. successful vs failed), optionally for one task type, one team and a date range. Task status codes: 0 assigned, 1 started, 2 successful, 3 failed, 4 in progress/arrived, 6 unassigned, 7 accepted/acknowledged, 8 declined, 9 cancelled, 10 deleted.
- `tookan_list_agents`: List agents. List agents (drivers / field workers; Tookan calls them fleets) with fleet\_id, name, phone, tags, team and live status (0 available, 1 offline, 2 busy). Filter by name, tags, availability or fleet ids. The API returns the whole list; this tool returns a window (limit/offset, next\_offset).
- `tookan_get_agent`: Get agent profile. One agent's profile (name, email, phone, tags, transport, location, rating, active state) and current tasks. Only profile fields are returned; app tokens and password hashes never are.
- `tookan_get_agent_location`: Get agent location. An agent's last known coordinates (latitude/longitude).
- `tookan_list_teams`: List teams. List teams (team\_id, name, address, tags). With include\_agents, each team also lists its agents. Returns a window (limit/offset, next\_offset). POST /v2/view\_all\_team\_only (or /v2/view\_teams with agents).
- `tookan_list_customers`: List customers. List customers (customer\_id, name, phone, email, address), optionally searched by name or phone. Paginated: one Tookan page per call (page, default 1).
- `tookan_find_customer_by_phone`: Find customer by phone. Find customers by exact phone number.
- `tookan_get_customer`: Get customer profile. One customer's profile (contact details, address, coordinates).

### Changes data (3)

- `tookan_create_delivery_task`: Create a delivery task. WRITE: create a delivery task (job) for a customer address, due by job\_delivery\_datetime in the given timezone. Optionally assign it to an agent (fleet\_id) or team, or let Tookan auto-assign it within the team. Returns job\_id and tracking link. Always uses the address given here, not one saved for the customer's phone (ignore\_customer\_lat\_long 1). POST /v2/create\_task (has\_pickup 0, has\_delivery 1, layout\_type 0).
- `tookan_assign_agent_to_task`: Assign an agent to a task. WRITE: assign (or reassign) a task to an agent of a team; replaces any previous agent. Notifies the agent unless notify is false (so repeating the call notifies again).
- `tookan_update_task_status`: Update task status. WRITE (DESTRUCTIVE): force a task's status, overriding the agent app. Completing (2 successful, 3 failed) or cancelling (9) closes the task and notifies per the account's settings; confirm with the user first. Deleting (10) is not offered. Settable: 0 assigned, 1 started, 2 successful, 3 failed, 4 arrived, 6 unassigned, 7 accepted, 8 declined, 9 cancelled.

### Your UsefulAPI plan (4)

- `tookan_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tookan_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tookan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tookan_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tookan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tookan_cancel_subscription`: Cancel the paid plan. Cancel every paid Tookan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tookan\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tookan in Claude or ChatGPT?

Compare successful and failed delivery tasks. List tasks for a period, or find the tasks of an order. Check where an agent is and what they are doing. Find a customer by phone or name. Create a delivery task and assign an agent. Change a task's status by hand. See [what you can do](https://usefulapi.io/tookan/#uses) for the details.

### Is this an official Tookan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tookan. The server calls the Tookan API with your own Tookan access, so it sees only the data that your account can see.

### How do I connect Tookan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tookan by UsefulAPI** and the URL `https://tookan.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Tookan V2 API key**. Then turn on **Tookan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tookan https://tookan.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tookan/#connect).

### How do I connect Tookan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tookan by UsefulAPI** and the URL `https://tookan.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Tookan V2 API key**. Then install **Tookan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tookan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Tookan V2 API key**. See [Before you connect](https://usefulapi.io/tookan/#setup) for where to find it.

### Do I put my Tookan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Tookan V2 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tookan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tookan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tookan.

### Can the AI change my Tookan data?

Yes, if you approve it. 3 of the 15 Tookan tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tookan_usage_status` is free). They do not change the limits of the Tookan API, which still apply. Each subscription covers this Tookan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tookan_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tookan_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tookan_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tookan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tookan_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tookan MCP server page](https://usefulapi.io/tookan/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
