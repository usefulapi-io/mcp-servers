# Salesflare MCP server

> Read accounts, contacts, deals and tasks; create and update them in Salesflare. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Salesflare).

- Server URL: https://salesflare.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salesflare/

## Connect Salesflare to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Salesflare by UsefulAPI, URL https://salesflare.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Salesflare%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalesflare.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salesflare https://salesflare.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salesflare@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Salesflare by UsefulAPI' https://salesflare.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salesflare --url https://salesflare.usefulapi.io/mcp`, then `codex mcp login salesflare`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Salesflare by UsefulAPI, URL https://salesflare.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Salesflare by UsefulAPI, URL https://salesflare.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salesflare.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salesflare API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Salesflare → **Settings → API keys**, then click the large orange **+** button to create one. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which open deals in our pipeline close this month, and what is their total value?
- Find the contact jane@acme.com and show her account and open tasks.
- Create a follow-up task for Acme's owner to call them on Monday.
- Move the Globex opportunity to the Proposal stage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Salesflare server only.

## Tools (25)

### Read only (13)

- `salesflare_get_me`: Get my user and team. Get the Salesflare user behind this API key, with team details. Use it to confirm which account the key belongs to.
- `salesflare_list_users`: List users. List the users in the team, with their ids (needed for owner and assignee fields).
- `salesflare_list_groups`: List groups. List the user groups of the team.
- `salesflare_list_pipelines`: List pipelines. List the sales pipelines with their currency and stages. Use the ids with salesflare\_list\_stages and salesflare\_list\_opportunities.
- `salesflare_list_stages`: List stages. List the pipeline stages, optionally for one pipeline. Stage ids are used by salesflare\_create\_opportunity and salesflare\_update\_opportunity.
- `salesflare_list_tags`: List tags. List the tags used on accounts, contacts and opportunities.
- `salesflare_list_accounts`: List accounts. List companies (accounts) in the CRM. Filter by name, domain, tag or city; use search for free text.
- `salesflare_get_account`: Get an account. Get one account by id, with its address, owner and tags.
- `salesflare_list_contacts`: List contacts. List people (contacts) in the CRM. Filter by email, name, account or tag; use search for free text.
- `salesflare_get_contact`: Get a contact. Get one contact by id, with email, phone numbers, account and owner.
- `salesflare_list_opportunities`: List opportunities. List deals (opportunities) with stage, value, owner and close date. Filter by pipeline, stage, owner, account or closed state.
- `salesflare_get_opportunity`: Get an opportunity. Get one opportunity by id, with its stage, value, owner, account and close date.
- `salesflare_list_tasks`: List tasks. List follow-up tasks, optionally for one account or matching a search.

### Changes data (8)

- `salesflare_create_account`: Create an account. Create a company (account) in the CRM. Writes a new record.
- `salesflare_update_account`: Update an account. Change fields of one account. Only the fields you pass are sent. Writes to the CRM.
- `salesflare_create_contact`: Create a contact. Create a person (contact) in the CRM, optionally linked to an account. Writes a new record.
- `salesflare_update_contact`: Update a contact. Change fields of one contact. Only the fields you pass are sent. Writes to the CRM.
- `salesflare_create_opportunity`: Create an opportunity. Create a deal (opportunity) for an account, in a pipeline stage. Writes a new record.
- `salesflare_update_opportunity`: Update an opportunity. Change fields of one deal, for example its stage, value, owner or closed state. Only the fields you pass are sent. Writes to the CRM.
- `salesflare_create_task`: Create a task. Create a follow-up task, optionally linked to an account and assigned to users. Writes a new record.
- `salesflare_update_task`: Update a task. Change a task, for example mark it completed or move its reminder date. Only the fields you pass are sent. Writes to the CRM.

### Your UsefulAPI plan (4)

- `salesflare_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salesflare_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Salesflare tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salesflare_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Salesflare (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salesflare_cancel_subscription`: Cancel the paid plan. Cancel every paid Salesflare subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salesflare\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Salesflare in Claude or ChatGPT?

Review the open deals of a pipeline. Find a contact and review its account. Add a new contact to an account. Move a deal to another stage. Set a follow-up task for an account. See [what you can do](https://usefulapi.io/salesflare/#uses) for the details.

### Is this an official Salesflare product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Salesflare. The server calls the Salesflare API with your own Salesflare access, so it sees only the data that your account can see.

### How do I connect Salesflare to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Salesflare by UsefulAPI** and the URL `https://salesflare.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Salesflare API key**. Then turn on **Salesflare by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salesflare https://salesflare.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salesflare/#connect).

### How do I connect Salesflare to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Salesflare by UsefulAPI** and the URL `https://salesflare.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Salesflare API key**. Then install **Salesflare by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Salesflare MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Salesflare API key**. See [Before you connect](https://usefulapi.io/salesflare/#setup) for where to find it.

### Do I put my Salesflare key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Salesflare API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Salesflare credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Salesflare API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Salesflare.

### Can the AI change my Salesflare data?

Yes, if you approve it. 8 of the 21 Salesflare tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salesflare_usage_status` is free). They do not change the limits of the Salesflare API, which still apply. Each subscription covers this Salesflare server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salesflare_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salesflare_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salesflare_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Salesflare tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salesflare_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Salesflare MCP server page](https://usefulapi.io/salesflare/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
