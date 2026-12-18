# 1CRM MCP server

> Read module records and their links; create or update records in 1CRM. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by 1CRM).

- Server URL: https://1crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/1crm/

## Connect 1CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name 1CRM by UsefulAPI, URL https://1crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=1CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2F1crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http 1crm https://1crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install 1crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web '1CRM by UsefulAPI' https://1crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add 1crm --url https://1crm.usefulapi.io/mcp`, then `codex mcp login 1crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name 1CRM by UsefulAPI, URL https://1crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name 1CRM by UsefulAPI, URL https://1crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://1crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **1CRM cloud instance**, **1CRM user name** and **1CRM password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The instance is the first part of your 1CRM address (`https://**yourname**.1crmcloud.com`). Your administrator must enable **Basic authentication** for the API in the 1CRM administration interface (it is off by default). Use a dedicated 1CRM user for this connection, with only the rights the AI client needs. Your password is sent to 1CRM on each call, as 1CRM requires for Basic authentication. Disable the user or change its password in 1CRM to stop access.

## Example requests

- Which open opportunities are worth more than 10,000 and close this month?
- Show the contacts of the account Acme Ltd.
- Create a new lead for Jan Novak from the website form.
- Update the status of the case 4711 to Closed.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this 1CRM server only.

## Tools (11)

### Read only (5)

- `onecrm_whoami`: Show the signed-in user. Show the 1CRM user the connection signs in as (id, user name, name). Use it to check the connection.
- `onecrm_get_module_fields`: List the fields of a module. List the fields of a 1CRM module with their types and labels. Use it before you filter, sort or write a module.
- `onecrm_list_records`: List records. List records of a 1CRM module, with optional equality filters, text search, sort, fields, offset and limit (max 100). Returns records and total\_results. Use onecrm\_get\_module\_fields for the field names.
- `onecrm_get_record`: Get a record. Get one record of a 1CRM module by id, with all fields or only the fields you pass.
- `onecrm_list_related_records`: List related records. List the records linked to one record through a relationship link (for example the contacts of an account). The link name is the relationship name from onecrm\_get\_module\_fields. Same paging and filters as onecrm\_list\_records.

### Changes data (2)

- `onecrm_create_record`: Create a record. Create one record in a 1CRM module from the field values you pass (for example a new Lead). Creates only; it changes no existing record. Returns the new id.
- `onecrm_update_record`: Update a record. Change the fields you pass on one existing record of a 1CRM module. Only the given fields change. It never deletes a record; use the 1CRM interface for that.

### Your UsefulAPI plan (4)

- `onecrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `onecrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the 1CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `onecrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for 1CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `onecrm_cancel_subscription`: Cancel the paid plan. Cancel every paid 1CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run onecrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with 1CRM in Claude or ChatGPT?

Find open deals by value and close date. Show the contacts of an account. Check the connection before a change. Create a lead from a website form. Update the status of a case. See [what you can do](https://usefulapi.io/1crm/#uses) for the details.

### Is this an official 1CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by 1CRM. The server calls the 1CRM API with your own 1CRM access, so it sees only the data that your account can see.

### How do I connect 1CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **1CRM by UsefulAPI** and the URL `https://1crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **1CRM cloud instance**, **1CRM user name** and **1CRM password**. Then turn on **1CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http 1crm https://1crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/1crm/#connect).

### How do I connect 1CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **1CRM by UsefulAPI** and the URL `https://1crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **1CRM cloud instance**, **1CRM user name** and **1CRM password**. Then install **1CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted 1CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **1CRM cloud instance**, **1CRM user name** and **1CRM password**. See [Before you connect](https://usefulapi.io/1crm/#setup) for where to find them.

### Do I put my 1CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **1CRM cloud instance**, **1CRM user name** and **1CRM password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my 1CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the 1CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in 1CRM.

### Can the AI change my 1CRM data?

Yes, if you approve it. 2 of the 7 1CRM tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`onecrm_usage_status` is free). They do not change the limits of the 1CRM API, which still apply. Each subscription covers this 1CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `onecrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `onecrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `onecrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a 1CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `onecrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [1CRM MCP server page](https://usefulapi.io/1crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
