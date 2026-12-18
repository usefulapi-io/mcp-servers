# Solve360 MCP server

> Search contacts, companies and tickets; create and update records, add notes and tasks in Solve360. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Solve360).

- Server URL: https://solve-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/solve-crm/

## Connect Solve360 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Solve360 by UsefulAPI, URL https://solve-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Solve360%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsolve-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http solve-crm https://solve-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install solve-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Solve360 by UsefulAPI' https://solve-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add solve-crm --url https://solve-crm.usefulapi.io/mcp`, then `codex mcp login solve-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Solve360 by UsefulAPI, URL https://solve-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Solve360 by UsefulAPI, URL https://solve-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://solve-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Solve user email** and **Solve API Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the token in Solve under **Settings → My Account → API Token**. The connection acts as your Solve user, with that user's rights only, and the token is sent to Solve on each call as HTTP Basic credentials. Reset the token in Solve to stop access.

## Example requests

- Find the contact Aaron Baileys and show his related companies and open tasks.
- Which tickets are still unassigned?
- Create a company record for Acme Ltd, owned by the Sales group, in the category Prospect.
- Add a note to contact 31507: called back, wants a quote on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Solve360 server only.

## Tools (12)

### Read only (5)

- `solve360_list_records`: List records. List Solve360 records of one type (contacts, companies, project blogs or tickets) with search, filter, sort and paging. Use it to find record ids.
- `solve360_get_record`: Get a record. Get one Solve360 record by id: its fields, categories, related records and activities (tasks, notes, comments) except email.
- `solve360_list_categories`: List category tags. List the category tags of one record type. Their ids are used when creating or updating records.
- `solve360_list_fields`: List fields. List the field definitions of one record type: names, labels, types, option values and category links. Use the names with solve360\_create\_record and solve360\_update\_record.
- `solve360_list_ownership`: List users and groups. List the Solve users and workgroups. Their ids are the owner ids for records and the assignee ids for activities.

### Changes data (3)

- `solve360_create_record`: Create a record. Create a Solve360 contact, company, project blog or ticket. Fields are optional; set the owner, category tags and related records when needed. Creates one record.
- `solve360_update_record`: Update a record. Update fields, owner, category tags or related records of one existing Solve360 record. Only the given fields change. Solve360 limits PUT to one request per second.
- `solve360_add_activity`: Add an activity. Add a note, task or comment in Solve360. The parent depends on the type: a note goes on a contact, company, project blog or ticket (the record id); a task goes in a task list (the task list id, not the record id); a comment goes on an activity such as a note, task or task list (that activity's id, for example the id returned when you added a note). Task fields: title, details, assignedto, duedate (yyyy-mm-dd), priority (0-6). Note fields: details. Comment fields: posttext.

### Your UsefulAPI plan (4)

- `solve360_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `solve360_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Solve360 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `solve360_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Solve360 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `solve360_cancel_subscription`: Cancel the paid plan. Cancel every paid Solve360 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run solve360\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Solve360 in Claude or ChatGPT?

Find a contact and review its history. Review the tickets that match a filter. Tag records and change their owners. Create a company or contact from a lead. Log a call note or a follow-up task. See [what you can do](https://usefulapi.io/solve-crm/#uses) for the details.

### Is this an official Solve360 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Solve360. The server calls the Solve360 API with your own Solve360 access, so it sees only the data that your account can see.

### How do I connect Solve360 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Solve360 by UsefulAPI** and the URL `https://solve-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Solve user email** and **Solve API Token**. Then turn on **Solve360 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http solve-crm https://solve-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/solve-crm/#connect).

### How do I connect Solve360 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Solve360 by UsefulAPI** and the URL `https://solve-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Solve user email** and **Solve API Token**. Then install **Solve360 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Solve360 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Solve user email** and **Solve API Token**. See [Before you connect](https://usefulapi.io/solve-crm/#setup) for where to find them.

### Do I put my Solve360 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Solve user email** and **Solve API Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Solve360 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Solve360 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Solve360.

### Can the AI change my Solve360 data?

Yes, if you approve it. 3 of the 8 Solve360 tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`solve360_usage_status` is free). They do not change the limits of the Solve360 API, which still apply. Each subscription covers this Solve360 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `solve360_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `solve360_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `solve360_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Solve360 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `solve360_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Solve360 MCP server page](https://usefulapi.io/solve-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
