# RAYNET CRM MCP server

> Read companies, persons, leads, deals and tasks; create leads and tasks in RAYNET CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RAYNET CRM).

- Server URL: https://raynetcrm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/raynetcrm/

## Connect RAYNET CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RAYNET CRM by UsefulAPI, URL https://raynetcrm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RAYNET%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fraynetcrm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http raynetcrm https://raynetcrm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install raynetcrm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RAYNET CRM by UsefulAPI' https://raynetcrm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add raynetcrm --url https://raynetcrm.usefulapi.io/mcp`, then `codex mcp login raynetcrm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RAYNET CRM by UsefulAPI, URL https://raynetcrm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RAYNET CRM by UsefulAPI, URL https://raynetcrm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://raynetcrm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region of your RAYNET CRM**, **User name (e-mail of an admin or API user)**, **API key** and **Instance name**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key in RAYNET CRM → **Application settings → For developers → API keys**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the company Raynet and show me its contacts.
- How many open deals do we have, and which ones are the largest?
- Show me the newest leads and their status.
- Create a task for the account manager to call this lead tomorrow.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this RAYNET CRM server only.

## Tools (20)

### Read only (13)

- `raynetcrm_get_security_info`: Get the signed-in user and instance. Return the instance name, the user name and the user account id that the API key belongs to. Use it to confirm the connection.
- `raynetcrm_list_companies`: List companies. List accounts (companies) in the CRM, with optional full-text search and paging.
- `raynetcrm_get_company`: Get a company. Get one company with its details and addresses.
- `raynetcrm_list_persons`: List persons. List contact persons, with optional full-text search and paging.
- `raynetcrm_get_person`: Get a person. Get one contact person with the details.
- `raynetcrm_list_leads`: List leads. List sales leads, with optional full-text search and paging.
- `raynetcrm_get_lead`: Get a lead. Get one lead with its details.
- `raynetcrm_list_deals`: List deals. List business deals (RAYNET CRM calls them business cases), with optional full-text search and paging.
- `raynetcrm_get_deal`: Get a deal. Get one business deal with its details.
- `raynetcrm_list_tasks`: List tasks. List tasks (to-dos), with optional full-text search and paging.
- `raynetcrm_get_task`: Get a task. Get one task with its details.
- `raynetcrm_list_products`: List products. List products in the product catalogue.
- `raynetcrm_list_users`: List user accounts. List the user accounts of the instance. Use the ids as the owner of a lead or task.

### Changes data (3)

- `raynetcrm_create_company`: Create a company. Create one company record. Confirm the company name, rating, relationship status and role.
- `raynetcrm_create_lead`: Create a lead. WRITE: create a new lead in RAYNET CRM. The topic and priority are required.
- `raynetcrm_create_task`: Create a task. WRITE: create a new task in RAYNET CRM. The title, priority and owner are required. Link it to a person, company, lead or deal by id.

### Your UsefulAPI plan (4)

- `raynetcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `raynetcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RAYNET CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `raynetcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RAYNET CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `raynetcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid RAYNET CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run raynetcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RAYNET CRM in Claude or ChatGPT?

Look up a company and its contacts. Review the business deals. Check leads and who owns them. Review the tasks. Add a lead and a follow-up task. See [what you can do](https://usefulapi.io/raynetcrm/#uses) for the details.

### Is this an official RAYNET CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RAYNET CRM. The server calls the RAYNET CRM API with your own RAYNET CRM access, so it sees only the data that your account can see.

### How do I connect RAYNET CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RAYNET CRM by UsefulAPI** and the URL `https://raynetcrm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Region of your RAYNET CRM**, **User name (e-mail of an admin or API user)**, **API key** and **Instance name**. Then turn on **RAYNET CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http raynetcrm https://raynetcrm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/raynetcrm/#connect).

### How do I connect RAYNET CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RAYNET CRM by UsefulAPI** and the URL `https://raynetcrm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Region of your RAYNET CRM**, **User name (e-mail of an admin or API user)**, **API key** and **Instance name**. Then install **RAYNET CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RAYNET CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Region of your RAYNET CRM**, **User name (e-mail of an admin or API user)**, **API key** and **Instance name**. See [Before you connect](https://usefulapi.io/raynetcrm/#setup) for where to find them.

### Do I put my RAYNET CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region of your RAYNET CRM**, **User name (e-mail of an admin or API user)**, **API key** and **Instance name**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RAYNET CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RAYNET CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RAYNET CRM.

### Can the AI change my RAYNET CRM data?

Yes, if you approve it. 3 of the 16 RAYNET CRM tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`raynetcrm_usage_status` is free). They do not change the limits of the RAYNET CRM API, which still apply. Each subscription covers this RAYNET CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `raynetcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `raynetcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `raynetcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RAYNET CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `raynetcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RAYNET CRM MCP server page](https://usefulapi.io/raynetcrm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
