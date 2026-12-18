# Qvoo CRM MCP server

> Read leads, contacts, properties and tasks; create, update and complete records in Qvoo CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qvoo CRM).

- Server URL: https://qvoo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qvoo/

## Connect Qvoo CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qvoo CRM by UsefulAPI, URL https://qvoo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qvoo%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqvoo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qvoo https://qvoo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qvoo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qvoo CRM by UsefulAPI' https://qvoo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qvoo --url https://qvoo.usefulapi.io/mcp`, then `codex mcp login qvoo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qvoo CRM by UsefulAPI, URL https://qvoo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qvoo CRM by UsefulAPI, URL https://qvoo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qvoo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qvoo workspace ID** and **Qvoo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the workspace ID in Qvoo CRM → **Settings**. Create the API key in **Developer Settings**. The key is used only to call the Qvoo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads came in during the last 24 hours, and what is their status?
- Show the open tasks assigned to each team member.
- List the properties that are currently available, with their prices.
- Add a comment to the lead Jane Smith saying the viewing is confirmed for Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qvoo CRM server only.

## Tools (37)

### Read only (24)

- `qvoo_get_workspace`: Get workspace. Get the workspace name, timezone, currency and active modules. Good first call to confirm the connection.
- `qvoo_get_schema`: Get field schema. List the standard and custom field definitions for leads, contacts and customers. Use it before you create records with custom fields.
- `qvoo_list_leads`: List leads. List leads in the workspace, one page at a time.
- `qvoo_get_lead`: Get a lead. Get one lead with its status, stage, tags and custom fields.
- `qvoo_list_recent_leads`: List recent leads. List leads created in the last N hours (default set by Qvoo).
- `qvoo_sync_leads`: Sync leads. Incremental lead sync: leads changed since a timestamp, with a cursor for the next page.
- `qvoo_get_lead_comments`: Get lead comments. List the comments on one lead.
- `qvoo_check_duplicate_lead`: Check for a duplicate lead. Check whether a lead with this phone number already exists. It only reads and creates nothing.
- `qvoo_list_properties`: List properties. List properties in the workspace, one page at a time.
- `qvoo_get_property`: Get a property. Get one property with its price, type, location and status.
- `qvoo_list_property_units`: List property units. List the units of one property.
- `qvoo_list_property_towers`: List property towers. List the towers or blocks of one property.
- `qvoo_get_property_inventory`: Get property inventory. Get the property inventory summary for the workspace.
- `qvoo_get_property_availability`: Get property availability. Get the availability list for properties in the workspace.
- `qvoo_list_contacts`: List contacts. List contacts in the workspace, one page at a time.
- `qvoo_get_contact`: Get a contact. Get one contact with its name, phone, email and custom fields.
- `qvoo_list_customers`: List customers. List customers (won deals) in the workspace, one page at a time.
- `qvoo_get_customer`: Get a customer. Get one customer with its deal date, amounts and linked property.
- `qvoo_list_tasks`: List tasks. List tasks in the workspace, one page at a time.
- `qvoo_get_task`: Get a task. Get one task with its title, due date, status, priority and assignee.
- `qvoo_get_team_members`: List team members. List the team members of the workspace. Their ids are the assignee values for tasks.
- `qvoo_get_metadata`: Get workspace metadata. List the workspace's lead statuses, lead stages, lead sources, lead tags or property types.
- `qvoo_list_whatsapp_conversations`: List WhatsApp conversations. List WhatsApp conversations, with optional search and status filters.
- `qvoo_list_whatsapp_templates`: List WhatsApp templates. List the WhatsApp message templates approved for the workspace.

### Changes data (9)

- `qvoo_create_lead`: Create a lead. Create a lead. Name and mobile number are required by Qvoo. Creates a new record in the CRM.
- `qvoo_update_lead`: Update a lead. Replace a lead's details. Qvoo takes the full lead body, so send name and mobile\_number with every change.
- `qvoo_add_lead_comment`: Add a lead comment. Add a comment to a lead. It is visible to the team in Qvoo.
- `qvoo_create_contact`: Create a contact. Create a contact. Name and mobile number are required by Qvoo.
- `qvoo_update_contact`: Update a contact. Replace a contact's details. Qvoo takes the full contact body, so send name and mobile\_number with every change.
- `qvoo_create_task`: Create a task. Create a task. Title and assignee are required by Qvoo; the assignee is a team member id (see qvoo\_get\_team\_members).
- `qvoo_update_task`: Update a task. Replace a task's details. Qvoo takes the full task body, so send title and assigned\_to with every change.
- `qvoo_complete_task`: Complete a task. Mark a task as complete. Completing a task that is already complete changes nothing.
- `qvoo_reopen_task`: Reopen a task. Mark a completed task as open again.

### Your UsefulAPI plan (4)

- `qvoo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qvoo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qvoo CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qvoo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qvoo CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qvoo_cancel_subscription`: Cancel the paid plan. Cancel every paid Qvoo CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qvoo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qvoo CRM in Claude or ChatGPT?

Review the newest leads and their status. Check for a duplicate lead before you add one. Show properties with their availability and units. Assign a follow-up task and record a comment. Review tasks and their owners. See [what you can do](https://usefulapi.io/qvoo/#uses) for the details.

### Is this an official Qvoo CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qvoo CRM. The server calls the Qvoo CRM API with your own Qvoo CRM access, so it sees only the data that your account can see.

### How do I connect Qvoo CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qvoo CRM by UsefulAPI** and the URL `https://qvoo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qvoo workspace ID** and **Qvoo API key**. Then turn on **Qvoo CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qvoo https://qvoo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qvoo/#connect).

### How do I connect Qvoo CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qvoo CRM by UsefulAPI** and the URL `https://qvoo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qvoo workspace ID** and **Qvoo API key**. Then install **Qvoo CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qvoo CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qvoo workspace ID** and **Qvoo API key**. See [Before you connect](https://usefulapi.io/qvoo/#setup) for where to find them.

### Do I put my Qvoo CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qvoo workspace ID** and **Qvoo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qvoo CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qvoo CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qvoo CRM.

### Can the AI change my Qvoo CRM data?

Yes, if you approve it. 9 of the 33 Qvoo CRM tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qvoo_usage_status` is free). They do not change the limits of the Qvoo CRM API, which still apply. Each subscription covers this Qvoo CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qvoo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qvoo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qvoo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qvoo CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qvoo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qvoo CRM MCP server page](https://usefulapi.io/qvoo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
