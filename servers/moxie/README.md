# Moxie MCP server

> Read clients, projects, time and invoices; create clients, notes and expenses in Moxie. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Moxie).

- Server URL: https://moxie.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moxie/

## Connect Moxie to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Moxie by UsefulAPI, URL https://moxie.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Moxie%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoxie.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moxie https://moxie.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moxie@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Moxie by UsefulAPI' https://moxie.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moxie --url https://moxie.usefulapi.io/mcp`, then `codex mcp login moxie`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Moxie by UsefulAPI, URL https://moxie.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Moxie by UsefulAPI, URL https://moxie.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moxie.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Moxie workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Moxie: open **Custom API** (Settings → Apps, Automation) and choose **Enable**. Custom API needs a Pro or Teams plan. Your key is used only to call the Moxie API on your behalf and to derive a private account id; it is never shown to anyone. Leave the pod at **pod01** unless Moxie shows another pod in the base URL for your workspace.

## Example requests

- Which clients in Moxie have an invoice that is still open?
- Log a 120 EUR expense for Adobe stock photos and bill it to Acme Kft.
- Show all time entries for Acme's projects in October.
- Add a note to the Website redesign project with this week's decisions.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Moxie server only.

## Tools (20)

### Read only (10)

- `moxie_list_clients`: List clients. List active clients in the workspace with their contacts, address, tax and billing details.
- `moxie_search_clients`: Search clients. Find active clients by an exact id, or by free text matched on the client name, phone, or contact email and name.
- `moxie_search_contacts`: Search contacts. List or search active contacts by email, first name, or last name. Omit query to list all.
- `moxie_search_projects`: Search projects. List active projects, or the projects of one client by its exact name. Set includeArchived to add archived projects.
- `moxie_list_project_notes`: List project notes. List the private workspace notes of one project, newest first.
- `moxie_list_time_entries`: List time entries. List completed time entries in a time window, with filters by user, client, project, task, or ticket. The maximum is 10,000 entries per call; narrow the window when a call returns that many.
- `moxie_list_open_invoices`: List open invoices. List outstanding (payable) invoices, optionally for one client by its exact name, or one invoice by id.
- `moxie_search_opportunities`: Search opportunities. Find pipeline opportunities by text, client, stage, or status. Archived records are included only by status ARCHIVED or includeArchived.
- `moxie_search_agreements`: Search agreements. List agreements in the workspace, or the agreements of one client. Read-only: Moxie does not allow agreement writes through the API.
- `moxie_get_account`: Get the workspace account. Get the supplier identity of the workspace (name, address, tax id, currency) for an accountId seen on invoices.

### Changes data (6)

- `moxie_create_client`: Create a client. Create a client in the workspace. Only the name is required.
- `moxie_update_client`: Update a client. Change the fields you pass on an existing client (partial update; omitted fields stay as they are). The tool never sends a full replace.
- `moxie_create_project_note`: Create a project note. Add a private note to a project. The note body is replaced only by moxie\_update\_project\_note.
- `moxie_update_project_note`: Update a project note. Replace the body of an existing project note (not an append).
- `moxie_create_expense`: Create an expense. Record an expense, optionally billable to a client with a markup.
- `moxie_create_opportunity`: Create an opportunity. Create a sales opportunity in the pipeline.

### Your UsefulAPI plan (4)

- `moxie_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moxie_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Moxie tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moxie_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Moxie (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moxie_cancel_subscription`: Cancel the paid plan. Cancel every paid Moxie subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moxie\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Moxie in Claude or ChatGPT?

Find open invoices for a client. Review time logged on client projects. Read private project notes. Add or update a project note. Record a billable expense for a client. Track sales opportunities. See [what you can do](https://usefulapi.io/moxie/#uses) for the details.

### Is this an official Moxie product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Moxie. The server calls the Moxie API with your own Moxie access, so it sees only the data that your account can see.

### How do I connect Moxie to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Moxie by UsefulAPI** and the URL `https://moxie.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Moxie workspace API key**. Then turn on **Moxie by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moxie https://moxie.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moxie/#connect).

### How do I connect Moxie to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Moxie by UsefulAPI** and the URL `https://moxie.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Moxie workspace API key**. Then install **Moxie by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Moxie MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Moxie workspace API key**. See [Before you connect](https://usefulapi.io/moxie/#setup) for where to find it.

### Do I put my Moxie key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Moxie workspace API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Moxie credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Moxie API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Moxie.

### Can the AI change my Moxie data?

Yes, if you approve it. 6 of the 16 Moxie tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moxie_usage_status` is free). They do not change the limits of the Moxie API, which still apply. Each subscription covers this Moxie server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moxie_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moxie_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moxie_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Moxie tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moxie_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Moxie MCP server page](https://usefulapi.io/moxie/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
