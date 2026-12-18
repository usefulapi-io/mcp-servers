# CultureMonkey MCP server

> List, add, update and deactivate employees in CultureMonkey. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CultureMonkey).

- Server URL: https://culturemonkey.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/culturemonkey/

## Connect CultureMonkey to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CultureMonkey by UsefulAPI, URL https://culturemonkey.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CultureMonkey%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fculturemonkey.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http culturemonkey https://culturemonkey.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install culturemonkey@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CultureMonkey by UsefulAPI' https://culturemonkey.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add culturemonkey --url https://culturemonkey.usefulapi.io/mcp`, then `codex mcp login culturemonkey`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CultureMonkey by UsefulAPI, URL https://culturemonkey.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CultureMonkey by UsefulAPI, URL https://culturemonkey.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://culturemonkey.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CultureMonkey subdomain** and **CultureMonkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the **acme** part of acme.culturemonkey.io. Find the API key in CultureMonkey → **Settings → Integrations**. The key is used only to call the API on your behalf and is never shown to anyone.

## Example requests

- List the employees in our CultureMonkey directory who are on the Customer Success team.
- Add Priya Menon to CultureMonkey with external\_id EMP-10482 in Bengaluru.
- Move employee EMP-10482 to the Revenue Operations team and update her designation.
- Deactivate the employee who left us today, external\_id EMP-10377.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CultureMonkey server only.

## Tools (9)

### Read only (2)

- `culturemonkey_list_employees`: List employees. List one page (100 employees) of the account's employee directory: names, emails, external\_id, team, location, manager, dates and active status. The reply has meta.total\_page; call again with page+1 until it passes that number. Read-only.
- `culturemonkey_get_employee`: Get employee. Fetch one employee by external\_id, the stable id your system assigned. Read-only.

### Changes data (3)

- `culturemonkey_create_employee`: Create employee. Add an employee to the directory. Required: first\_name, email\_address, external\_id, team\_name, location\_name. A team, location, sub-team, business unit or group that does not exist is created. A manager must already exist. Fails with 409 if external\_id is taken (use update).
- `culturemonkey_update_employee`: Update employee. Change fields of one employee, identified by external\_id. Send only the fields to change; the others stay as they are. external\_id itself cannot change.
- `culturemonkey_deactivate_employee`: Deactivate employee. Offboard one employee by external\_id. This is a soft delete: it sets is\_active to false, stops future survey sends and keeps the historical responses. No tool in this server erases data.

### Your UsefulAPI plan (4)

- `culturemonkey_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `culturemonkey_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CultureMonkey tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `culturemonkey_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CultureMonkey (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `culturemonkey_cancel_subscription`: Cancel the paid plan. Cancel every paid CultureMonkey subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run culturemonkey\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CultureMonkey in Claude or ChatGPT?

Read the employee directory page by page. Add a new hire to the directory. Change an employee's team or designation. Offboard an employee who left. See [what you can do](https://usefulapi.io/culturemonkey/#uses) for the details.

### Is this an official CultureMonkey product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CultureMonkey. The server calls the CultureMonkey API with your own CultureMonkey access, so it sees only the data that your account can see.

### How do I connect CultureMonkey to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CultureMonkey by UsefulAPI** and the URL `https://culturemonkey.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CultureMonkey subdomain** and **CultureMonkey API key**. Then turn on **CultureMonkey by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http culturemonkey https://culturemonkey.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/culturemonkey/#connect).

### How do I connect CultureMonkey to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CultureMonkey by UsefulAPI** and the URL `https://culturemonkey.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CultureMonkey subdomain** and **CultureMonkey API key**. Then install **CultureMonkey by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CultureMonkey MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CultureMonkey subdomain** and **CultureMonkey API key**. See [Before you connect](https://usefulapi.io/culturemonkey/#setup) for where to find them.

### Do I put my CultureMonkey key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CultureMonkey subdomain** and **CultureMonkey API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CultureMonkey credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CultureMonkey API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CultureMonkey.

### Can the AI change my CultureMonkey data?

Yes, if you approve it. 3 of the 5 CultureMonkey tools can create or change data. The other 2 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`culturemonkey_usage_status` is free). They do not change the limits of the CultureMonkey API, which still apply. Each subscription covers this CultureMonkey server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `culturemonkey_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `culturemonkey_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `culturemonkey_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CultureMonkey tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `culturemonkey_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CultureMonkey MCP server page](https://usefulapi.io/culturemonkey/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
