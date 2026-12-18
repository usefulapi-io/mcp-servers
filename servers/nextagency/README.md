# NextAgency MCP server

> Read cases, contacts, tasks, notes and benefits; add cases, notes and tasks in NextAgency. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NextAgency).

- Server URL: https://nextagency.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nextagency/

## Connect NextAgency to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NextAgency by UsefulAPI, URL https://nextagency.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NextAgency%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnextagency.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nextagency https://nextagency.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nextagency@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NextAgency by UsefulAPI' https://nextagency.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nextagency --url https://nextagency.usefulapi.io/mcp`, then `codex mcp login nextagency`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NextAgency by UsefulAPI, URL https://nextagency.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NextAgency by UsefulAPI, URL https://nextagency.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nextagency.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own NextAgency app's client ID and secret, then sign in with your NextAgency account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your agency administrator enables the API under **Settings \> Integrations \> API** and copies the Client ID and Secret ID there. Add the redirect URL **https://nextagency.usefulapi.io/callback** to the application. Enter the Client ID and Secret ID on the next page. The secret is stored encrypted and is used only to sign you in and refresh your NextAgency access.

Your NextAgency address is the part before **.nextbroker.io**, for example **youragency**. The API is an add-on: an administrator of your agency must enable it. This server reads cases, contacts, tasks, notes, benefits, employees and users, and it can create cases, case notes and case tasks. It never deletes anything. Social security numbers, tax ids and Medicare ids are removed from the record fields, and SSNs in note text are masked. It can see only what your NextAgency user can see. You can revoke access any time in NextAgency.

## Example requests

- Which cases are still Prospects, and who owns them?
- Show the open tasks of the case for Jane Smith, with their due dates.
- Find the contact with the phone number 5551234567.
- Add a note to the case 42291: the client asked for a renewal quote.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NextAgency server only.

## Tools (26)

### Read only (19)

- `nextagency_get_profile`: Get my profile. The NextAgency user the token acts as: id, name, email and role. Use it to check the connection.
- `nextagency_list_users`: List users. The agency's users (brokers and staff): id, name, email, role. Use the id as assigned\_to in nextagency\_create\_case\_task.
- `nextagency_list_cases`: List cases. The cases the token can see, one page at a time: id, case number, name, sales status, stage, owner, market segment. Filter by sales status (for example Prospect or Client) or by case number. Use the id with the other case tools.
- `nextagency_search_cases`: Search cases. Cases whose name, number or contact details match the query, one page at a time.
- `nextagency_get_case`: Get a case. One case by id: its details, status, stage, owner and addresses.
- `nextagency_list_case_contacts`: List a case's contacts. The contacts linked to one case, with the primary flag. Use nextagency\_get\_contact for one contact.
- `nextagency_list_case_employees`: List a case's employees. The employees of one case (group business): name, employment type, start and termination dates, pay cycle.
- `nextagency_list_case_custom_fields`: List a case's custom fields. The custom fields of one case, with their names and values.
- `nextagency_list_case_benefits`: List a case's benefits. The insurance benefits (policies) of one case: type, carrier and features.
- `nextagency_list_case_tasks`: List a case's tasks. The tasks of one case: title, stage, type, priority, due date and assignees.
- `nextagency_get_case_task`: Get a case task. One task of a case by id.
- `nextagency_list_case_notes`: List a case's notes. The notes of one case: title, body, pinned flag, author and assignees. Use nextagency\_get\_case\_note for one note.
- `nextagency_get_case_note`: Get a case note. One note of a case by id, with its full body.
- `nextagency_list_contacts`: List contacts. The agency's contacts, one page at a time: name, emails, phone numbers and addresses.
- `nextagency_search_contacts`: Search contacts. Contacts whose name, email or details match the query, one page at a time.
- `nextagency_find_contacts_by_phone`: Find contacts by phone number. The contacts that have this phone number. Enter the digits only, for example 5551234567.
- `nextagency_get_contact`: Get a contact. One contact by id: name, emails, phone numbers and addresses.
- `nextagency_list_carriers`: List carriers. The insurance carriers in the agency's list: name, states and contact details.
- `nextagency_list_sub_agents`: List sub-agents. The sub-agents (vendors and individual agents) of the agency.

### Changes data (3)

- `nextagency_create_case`: Create a case. WRITE: create a new case. Give a name, or a first name for an individual (market\_segment individual). The API checks the whole request first: an invalid request stores nothing. Returns the new case.
- `nextagency_create_case_note`: Add a case note. WRITE: add a note to one case. Use the title for a short label and the body for the text. Returns the new note.
- `nextagency_create_case_task`: Add a case task. WRITE: add a task to one case. The due date uses the format of the vendor example: DD-MM-YYYY HH:MM AM UTC. assigned\_to takes user ids from nextagency\_list\_users. Returns the new task.

### Your UsefulAPI plan (4)

- `nextagency_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nextagency_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NextAgency tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nextagency_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NextAgency (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nextagency_cancel_subscription`: Cancel the paid plan. Cancel every paid NextAgency subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nextagency\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NextAgency in Claude or ChatGPT?

Review cases by sales status. Find a contact by name, email or phone number. Check the tasks and notes of a case. Review the employees and benefits of a case. Open a case with a note and a task. See [what you can do](https://usefulapi.io/nextagency/#uses) for the details.

### Is this an official NextAgency product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NextAgency. The server calls the NextAgency API with your own NextAgency access, so it sees only the data that your account can see.

### How do I connect NextAgency to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NextAgency by UsefulAPI** and the URL `https://nextagency.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **NextAgency** app's client ID and secret, then sign in and approve the access. Then turn on **NextAgency by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nextagency https://nextagency.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nextagency/#connect).

### How do I connect NextAgency to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NextAgency by UsefulAPI** and the URL `https://nextagency.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **NextAgency** app's client ID and secret, then sign in and approve the access. Then install **NextAgency by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NextAgency MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own NextAgency API app (see [Before you connect](https://usefulapi.io/nextagency/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A NextAgency account with API access and your own NextAgency API app (its client ID and secret). See [Before you connect](https://usefulapi.io/nextagency/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own NextAgency app's client ID and secret, then sign in with your NextAgency account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NextAgency credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NextAgency API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in NextAgency at any time.

### Can the AI change my NextAgency data?

Yes, if you approve it. 3 of the 22 NextAgency tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nextagency_usage_status` is free). They do not change the limits of the NextAgency API, which still apply. Each subscription covers this NextAgency server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nextagency_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nextagency_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nextagency_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NextAgency tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nextagency_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NextAgency MCP server page](https://usefulapi.io/nextagency/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
