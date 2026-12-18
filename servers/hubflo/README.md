# Hubflo MCP server

> Read contacts, projects, tasks and invoices; create and update contacts and tasks in Hubflo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Hubflo).

- Server URL: https://hubflo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/hubflo/

## Connect Hubflo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Hubflo by UsefulAPI, URL https://hubflo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Hubflo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fhubflo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http hubflo https://hubflo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install hubflo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Hubflo by UsefulAPI' https://hubflo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add hubflo --url https://hubflo.usefulapi.io/mcp`, then `codex mcp login hubflo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Hubflo by UsefulAPI, URL https://hubflo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Hubflo by UsefulAPI, URL https://hubflo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://hubflo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hubflo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Hubflo → **Organizations** → **Integrations** → **Generate key**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which contacts did we add this week?
- List the open tasks that are overdue on our onboarding projects.
- Show the latest form submissions for the intake form.
- Create a note on the Acme project with the call summary.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Hubflo server only.

## Tools (29)

### Read only (19)

- `hubflo_list_contacts`: List contacts. List CRM contacts, filterable by e-mail, phone, company, project or owner.
- `hubflo_get_contact`: Get a contact. Get one contact with its tags (first 100).
- `hubflo_list_companies`: List companies. List companies, filterable by name, project, parent company, owner or contact.
- `hubflo_get_company`: Get a company. Get one company with its tags (first 100).
- `hubflo_list_projects`: List projects. List projects, filterable by name, owner, contact or workspace.
- `hubflo_get_project`: Get a project. Get one project with its tags (first 100).
- `hubflo_list_tasks`: List tasks. List tasks, filterable by project, contact, assignee, completion, overdue state or tag.
- `hubflo_get_task`: Get a task. Get one task with its tags (first 100).
- `hubflo_list_invoices`: List invoices. List invoices, filterable by contact, project or status.
- `hubflo_get_invoice`: Get an invoice. Get one invoice with its totals and status.
- `hubflo_list_flows`: List flows. List flows (running and finished workflows), newest first.
- `hubflo_get_flow`: Get a flow. Get one flow (without its roles and steps).
- `hubflo_list_notes`: List notes. List notes, filterable by contact or project.
- `hubflo_list_chat_rooms`: List chat rooms. List chat rooms, filterable by contact, user, name or type.
- `hubflo_list_chat_messages`: List chat messages. List messages of one chat room.
- `hubflo_list_forms`: List forms. List the organization's forms.
- `hubflo_list_form_submissions`: List form submissions. List answers submitted to one form, filterable by contact or status.
- `hubflo_list_members`: List members. List the members of the current organization, filterable by e-mail or role.
- `hubflo_list_tags`: List tags. List the tags of the current organization.

### Changes data (6)

- `hubflo_create_contact`: Create a contact. Create a CRM contact. Writes customer data.
- `hubflo_update_contact`: Update a contact. Change fields of one contact; only the fields you send change. Tags, when sent, replace the existing tags.
- `hubflo_create_task`: Create a task. Create a task, optionally linked to a project or contact. Writes data visible to the team.
- `hubflo_update_task`: Update a task. Change fields of one task (for example mark it completed); only the fields you send change.
- `hubflo_create_note`: Create a note. Create a note in the library, optionally linked to projects or contacts.
- `hubflo_update_note`: Update a note. Change the body or links of one note; only the fields you send change.

### Your UsefulAPI plan (4)

- `hubflo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `hubflo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Hubflo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `hubflo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Hubflo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `hubflo_cancel_subscription`: Cancel the paid plan. Cancel every paid Hubflo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run hubflo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Hubflo in Claude or ChatGPT?

Review contacts and companies. Check projects and overdue tasks. Read invoices and flows. Read form submissions. Create a task or a note. Update a contact or a task. See [what you can do](https://usefulapi.io/hubflo/#uses) for the details.

### Is this an official Hubflo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Hubflo. The server calls the Hubflo API with your own Hubflo access, so it sees only the data that your account can see.

### How do I connect Hubflo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Hubflo by UsefulAPI** and the URL `https://hubflo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Hubflo API key**. Then turn on **Hubflo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http hubflo https://hubflo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/hubflo/#connect).

### How do I connect Hubflo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Hubflo by UsefulAPI** and the URL `https://hubflo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Hubflo API key**. Then install **Hubflo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Hubflo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Hubflo API key**. See [Before you connect](https://usefulapi.io/hubflo/#setup) for where to find it.

### Do I put my Hubflo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Hubflo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Hubflo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Hubflo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Hubflo.

### Can the AI change my Hubflo data?

Yes, if you approve it. 6 of the 25 Hubflo tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`hubflo_usage_status` is free). They do not change the limits of the Hubflo API, which still apply. Each subscription covers this Hubflo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `hubflo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `hubflo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `hubflo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Hubflo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `hubflo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Hubflo MCP server page](https://usefulapi.io/hubflo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
