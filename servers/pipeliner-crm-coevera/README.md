# Coevera MCP server

> Read accounts, leads and opportunities; create or update leads and tasks, add notes in Coevera. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Coevera).

- Server URL: https://pipeliner-crm-coevera.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pipeliner-crm-coevera/

## Connect Coevera to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Coevera by UsefulAPI, URL https://pipeliner-crm-coevera.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Coevera%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpipeliner-crm-coevera.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pipeliner-crm-coevera https://pipeliner-crm-coevera.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pipeliner-crm-coevera@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Coevera by UsefulAPI' https://pipeliner-crm-coevera.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pipeliner-crm-coevera --url https://pipeliner-crm-coevera.usefulapi.io/mcp`, then `codex mcp login pipeliner-crm-coevera`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Coevera by UsefulAPI, URL https://pipeliner-crm-coevera.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Coevera by UsefulAPI, URL https://pipeliner-crm-coevera.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pipeliner-crm-coevera.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coevera region of your space**, **Space ID**, **API application user name** and **API application password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Coevera, a space admin opens **Administration → API applications** and creates an application. **Show Access** shows the space ID and the region. Give the application only the permissions the assistant needs. Your password is sent to Coevera on each call, as Coevera requires for HTTP Basic. Disable the application in Coevera to stop access.

## Example requests

- Which opportunities close this month, and which of them are still open?
- Find the contacts of the account Northwind and show their e-mail addresses.
- Create a lead for Jan Novak from the website form and assign it to me.
- Add a note to the account Acme Ltd: we agreed to a demo on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Coevera server only.

## Tools (21)

### Read only (12)

- `coevera_list_accounts`: List accounts. List accounts (companies) in the Coevera space, optionally by name. Returns data and page\_info; pass page\_info.end\_cursor as after for the next page.
- `coevera_get_account`: Get an account. Get one account by id, with all its fields.
- `coevera_list_contacts`: List contacts. List contacts (people) in the Coevera space, by last name or exact e-mail. Returns data and page\_info.
- `coevera_get_contact`: Get a contact. Get one contact by id, with all its fields.
- `coevera_list_leads`: List leads. List leads in the Coevera space, by name, pipeline step or owner. Returns data and page\_info.
- `coevera_get_lead`: Get a lead. Get one lead by id, with all its fields.
- `coevera_list_opportunities`: List opportunities. List opportunities (deals) in the Coevera space, by name, owner and closing date range. Returns data and page\_info.
- `coevera_get_opportunity`: Get an opportunity. Get one opportunity by id, with all its fields.
- `coevera_list_tasks`: List tasks. List tasks in the Coevera space, by status, owner or due date. Status: 1 NotStarted, 2 InProgress, 3 Waiting, 4 Completed, 5 Deferred.
- `coevera_list_pipelines`: List pipelines. List the sales pipelines of the Coevera space, optionally by name. Use their ids with coevera\_list\_steps.
- `coevera_list_steps`: List pipeline steps. List the steps of a pipeline, in their sort order. Step ids are used by opportunities and leads.
- `coevera_list_clients`: List users. List the users (clients) of the Coevera space, optionally by name. Their ids are the owner\_id of records and tasks.

### Changes data (5)

- `coevera_create_lead`: Create a lead. Create a lead. Needs a name and an owner\_id (a user id from coevera\_list\_clients) or a unit\_id. Creates one record; nothing else changes.
- `coevera_update_lead`: Update a lead. Change a lead: its name, description, step or owner. Send only the fields to change. Pass the revision from get\_lead when the lead may have changed.
- `coevera_create_task`: Create a task. Create a task. Needs a subject; the owner, due date, priority and status are optional. Creates one record.
- `coevera_update_task`: Update a task. Change a task: its subject, status, due date, priority, owner or description. Send only the fields to change.
- `coevera_create_note`: Add a note. Add a note to an account, a contact or a lead/opportunity. Needs the note text and the author's owner\_id. Creates one record.

### Your UsefulAPI plan (4)

- `coevera_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `coevera_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Coevera tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `coevera_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Coevera (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `coevera_cancel_subscription`: Cancel the paid plan. Cancel every paid Coevera subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run coevera\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Coevera in Claude or ChatGPT?

Review opportunities closing this month. Find an account and its contact details. Create a lead and assign it to an owner. Move a lead to the next step. Log a call as a task and a note. See [what you can do](https://usefulapi.io/pipeliner-crm-coevera/#uses) for the details.

### Is this an official Coevera product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Coevera. The server calls the Coevera API with your own Coevera access, so it sees only the data that your account can see.

### How do I connect Coevera to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Coevera by UsefulAPI** and the URL `https://pipeliner-crm-coevera.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Coevera region of your space**, **Space ID**, **API application user name** and **API application password**. Then turn on **Coevera by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pipeliner-crm-coevera https://pipeliner-crm-coevera.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pipeliner-crm-coevera/#connect).

### How do I connect Coevera to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Coevera by UsefulAPI** and the URL `https://pipeliner-crm-coevera.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Coevera region of your space**, **Space ID**, **API application user name** and **API application password**. Then install **Coevera by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Coevera MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Coevera region of your space**, **Space ID**, **API application user name** and **API application password**. See [Before you connect](https://usefulapi.io/pipeliner-crm-coevera/#setup) for where to find them.

### Do I put my Coevera key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Coevera region of your space**, **Space ID**, **API application user name** and **API application password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Coevera credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Coevera API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Coevera.

### Can the AI change my Coevera data?

Yes, if you approve it. 5 of the 17 Coevera tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`coevera_usage_status` is free). They do not change the limits of the Coevera API, which still apply. Each subscription covers this Coevera server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `coevera_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `coevera_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `coevera_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Coevera tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `coevera_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Coevera MCP server page](https://usefulapi.io/pipeliner-crm-coevera/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
