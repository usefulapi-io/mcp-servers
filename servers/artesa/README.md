# Artesa MCP server

> Read customers, assignments, staff, time entries and absences; create customers in Artesa. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Artesa).

- Server URL: https://artesa.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/artesa/

## Connect Artesa to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Artesa by UsefulAPI, URL https://artesa.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Artesa%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fartesa.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http artesa https://artesa.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install artesa@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Artesa by UsefulAPI' https://artesa.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add artesa --url https://artesa.usefulapi.io/mcp`, then `codex mcp login artesa`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Artesa by UsefulAPI, URL https://artesa.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Artesa by UsefulAPI, URL https://artesa.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://artesa.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Artesa API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Artesa → **Settings** (API key; an admin account is needed). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which assignments are planned for our crews next week?
- Show me all open assignments for customer Müller GmbH.
- Which staff members are on absence this month?
- List the time entries of last week for the user Anna Schmidt.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Artesa server only.

## Tools (22)

### Read only (17)

- `artesa_list_customers`: List customers. List customers (private persons or companies that assignments are carried out for). Filter by company name, number or external id.
- `artesa_get_customer`: Get a customer. Get one customer with its phones, emails, URLs and billing address.
- `artesa_list_assignments`: List assignments. List assignments (orders/jobs) with their customer, project, type, responsible user and status.
- `artesa_get_assignment`: Get an assignment. Get one assignment with its details.
- `artesa_list_assignment_events`: List assignment events. List work steps (appointments and events) of assignments, optionally in a time window.
- `artesa_get_assignment_event`: Get an assignment event. Get one assignment event (work step).
- `artesa_list_projects`: List projects. List projects that group assignments.
- `artesa_get_project`: Get a project. Get one project.
- `artesa_list_users`: List users. List users (staff members) with their role. Filter by name, email or role.
- `artesa_get_user`: Get a user. Get one user (staff member).
- `artesa_list_time_entries`: List time entries. List recorded time entries (work time) per user, assignment or event, optionally in a time window.
- `artesa_list_user_absences`: List user absences. List absences (holidays, sick days and similar) of users in a time window.
- `artesa_list_time_sheet_weeks`: List time sheet weeks. List weekly time sheets per user, with their status.
- `artesa_list_assignment_status_types`: List assignment status types. List the assignment status types (Auftragsstatus) your company uses.
- `artesa_list_assignment_types`: List assignment types. List the assignment types (Auftragstypen) your company uses.
- `artesa_list_gangs`: List gangs. List gangs (work crews or teams) of your company.
- `artesa_list_roles`: List roles. List the user roles (Benutzerrollen) of your company.

### Changes data (1)

- `artesa_create_customer`: Create a customer. Create a new customer record (company or private person). Not safe to retry: a retry creates a second customer.

### Your UsefulAPI plan (4)

- `artesa_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `artesa_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Artesa tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `artesa_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Artesa (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `artesa_cancel_subscription`: Cancel the paid plan. Cancel every paid Artesa subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run artesa\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Artesa in Claude or ChatGPT?

Plan the work steps of next week. Review the jobs of one customer. Check staff absences and time sheets. Look up projects and status types. Create a customer for a new client. See [what you can do](https://usefulapi.io/artesa/#uses) for the details.

### Is this an official Artesa product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Artesa. The server calls the Artesa API with your own Artesa access, so it sees only the data that your account can see.

### How do I connect Artesa to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Artesa by UsefulAPI** and the URL `https://artesa.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Artesa API key**. Then turn on **Artesa by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http artesa https://artesa.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/artesa/#connect).

### How do I connect Artesa to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Artesa by UsefulAPI** and the URL `https://artesa.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Artesa API key**. Then install **Artesa by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Artesa MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Artesa API key**. See [Before you connect](https://usefulapi.io/artesa/#setup) for where to find it.

### Do I put my Artesa key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Artesa API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Artesa credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Artesa API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Artesa.

### Can the AI change my Artesa data?

Yes, if you approve it. 1 of the 18 Artesa tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`artesa_usage_status` is free). They do not change the limits of the Artesa API, which still apply. Each subscription covers this Artesa server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `artesa_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `artesa_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `artesa_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Artesa tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `artesa_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Artesa MCP server page](https://usefulapi.io/artesa/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
