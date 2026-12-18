# Livespace MCP server

> Search contacts, companies, deals and tasks; add people, notes, deals and tasks in Livespace. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Livespace).

- Server URL: https://livespace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/livespace/

## Connect Livespace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Livespace by UsefulAPI, URL https://livespace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Livespace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Flivespace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http livespace https://livespace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install livespace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Livespace by UsefulAPI' https://livespace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add livespace --url https://livespace.usefulapi.io/mcp`, then `codex mcp login livespace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Livespace by UsefulAPI, URL https://livespace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Livespace by UsefulAPI, URL https://livespace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://livespace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Livespace address**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Livespace open **Account settings → API → Settings** and turn on the API for users. Then open **Account settings → API → Users**, pick the user and copy the **API key** and the **API secret**. The API needs the Automation package. Your details are used only to call your own Livespace account; they are never shown to anyone.

## Example requests

- Which deals are still open, and who owns each one?
- Show me every task that is not done yet and its due date.
- Add a note to the company Acme Ltd: the customer asked for a call on Monday.
- Find the contact with the email address anna@example.com and show her company.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Livespace server only.

## Tools (31)

### Read only (21)

- `livespace_get_current_user`: Get current user. Show the Livespace user whose API key this server uses (name, login, role). Good first call to check the connection.
- `livespace_list_users`: List users. List the users of the Livespace account (logins, names, roles).
- `livespace_list_custom_fields`: List custom fields. List the custom fields of one object type. Use the field ids when you read or write custom data.
- `livespace_list_sources`: List sources. List the contact sources (where a contact came from). Use these values for contact\_source when you add a person.
- `livespace_list_contact_groups`: List contact groups. List the groups of contacts (companies and people) in the account.
- `livespace_get_person`: Get person. Get one person (contact) by ID: name, emails, phones, company, owner and tags.
- `livespace_list_persons`: List persons. Search people (contacts) by name, email, phone, owner or tags. Returns full records, up to the limit.
- `livespace_get_company`: Get company. Get one company by ID: name, tax ID (NIP), REGON, emails, phones, owner and tags.
- `livespace_list_companies`: List companies. Search companies by name, tax ID (NIP), REGON, email, phone, owner or tags. Returns full records, up to the limit.
- `livespace_get_contact_wall`: Get contact wall. Get the wall (notes, calls, emails, activity) of one person or company profile.
- `livespace_get_deal`: Get deal. Get one deal by ID: name, process, stage, price, owner, company and contact.
- `livespace_list_deals`: List deals. Search deals. Livespace needs at least one condition: give a name, status, process, stage, owner or tag.
- `livespace_list_deal_processes`: List deal processes. List the deal processes with their stages and steps. Use a process ID when you add a deal.
- `livespace_get_space`: Get space. Get one space (a project or workspace in Livespace) by ID.
- `livespace_list_spaces`: List spaces. Search spaces by name, tag or condition. Livespace needs at least one condition.
- `livespace_get_task`: Get task. Get one task by ID: title, date, status, type, owner and related objects.
- `livespace_list_tasks`: List tasks. List tasks, optionally only open or only done, in a date range, or linked to one object. Pages of 50.
- `livespace_list_task_types`: List task types. List the task types. Use a type ID when you add a task.
- `livespace_list_task_statuses`: List task statuses. List the task statuses. Use a status ID when you add a task.
- `livespace_search`: Search Livespace. Search one object type (contact, company, deal, space, ...) for a text. Returns matching records.
- `livespace_list_wall_items`: List wall items. List wall items (notes, calls, emails, activity). By default the last 7 days; set dates to change that.

### Changes data (6)

- `livespace_add_person`: Add person. Create a person (contact). Only the first and last name are required. Search with livespace\_list\_persons first to avoid duplicates.
- `livespace_add_person_note`: Add note to person. Add a note to a person's profile. Creates a new note each call.
- `livespace_add_company_note`: Add note to company. Add a note to a company's profile. Creates a new note each call.
- `livespace_add_deal`: Add deal. Create a deal. Name is required; give a company name or a contact name too. Uses the default process when none is given.
- `livespace_add_deal_note`: Add note to deal. Add a note to a deal's profile. Creates a new note each call.
- `livespace_add_task`: Add task. Create a task. Optionally link it to an object (for example a deal or a contact). Creates a new task each call.

### Your UsefulAPI plan (4)

- `livespace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `livespace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Livespace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `livespace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Livespace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `livespace_cancel_subscription`: Cancel the paid plan. Cancel every paid Livespace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run livespace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Livespace in Claude or ChatGPT?

Review open deals and their owners. Find a person or company and read its history. List tasks that are not done yet. Add a note to a company profile. Create a task for a deal. See [what you can do](https://usefulapi.io/livespace/#uses) for the details.

### Is this an official Livespace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Livespace. The server calls the Livespace API with your own Livespace access, so it sees only the data that your account can see.

### How do I connect Livespace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Livespace by UsefulAPI** and the URL `https://livespace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Livespace address**, **API key** and **API secret**. Then turn on **Livespace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http livespace https://livespace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/livespace/#connect).

### How do I connect Livespace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Livespace by UsefulAPI** and the URL `https://livespace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Livespace address**, **API key** and **API secret**. Then install **Livespace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Livespace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Livespace address**, **API key** and **API secret**. See [Before you connect](https://usefulapi.io/livespace/#setup) for where to find them.

### Do I put my Livespace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Livespace address**, **API key** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Livespace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Livespace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Livespace.

### Can the AI change my Livespace data?

Yes, if you approve it. 6 of the 27 Livespace tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`livespace_usage_status` is free). They do not change the limits of the Livespace API, which still apply. Each subscription covers this Livespace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `livespace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `livespace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `livespace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Livespace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `livespace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Livespace MCP server page](https://usefulapi.io/livespace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
