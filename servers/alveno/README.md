# Alveno MCP server

> Read employees, records and headcount; disable or enable employees in Alveno. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Alveno).

- Server URL: https://alveno.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/alveno/

## Connect Alveno to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Alveno by UsefulAPI, URL https://alveno.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Alveno%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Falveno.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http alveno https://alveno.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install alveno@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Alveno by UsefulAPI' https://alveno.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add alveno --url https://alveno.usefulapi.io/mcp`, then `codex mcp login alveno`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Alveno by UsefulAPI, URL https://alveno.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Alveno by UsefulAPI, URL https://alveno.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://alveno.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Alveno instance ID**, **Alveno region** and **Alveno access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your administrator creates the token in Alveno HR → **Settings → Instance → Alveno HR system API**. The instance ID is shown in the Instance section (often your company ID). Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- How many active employees do we have in each workgroup, and how many have a termination date?
- Show the employee record for Jane Smith, including her job title and start date.
- List the contracts stored for employee number 1042.
- Disable the employee who left the company last week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Alveno server only.

## Tools (17)

### Read only (11)

- `alveno_status`: Instance status. Show the Alveno HR instance status and details (GET /v1/{tenant}/status). A first call to check the connection.
- `alveno_get_employee_fields`: Employee fields. Show the configured employee data fields (the enhanced employee structure). Use it to read the values of alveno\_get\_employee.
- `alveno_list_employees`: List employees. List employees (name, job title, workgroup, start and termination dates, email, activity flags). Returns active employees by default.
- `alveno_get_employee`: Get employee. Show one employee with all standard fields and enhanced data values.
- `alveno_list_record_definitions`: List record definitions. List the record types (for example documents, contracts, or certificates) configured in the instance.
- `alveno_get_record_definition`: Get record definition. Show one record type with its data structure (its fields).
- `alveno_list_definition_records`: List records of a type. List the records of one record type (for example all contracts).
- `alveno_list_employee_records`: List records of an employee. List the records linked to one employee or mentioned with them (archived records are included).
- `alveno_get_record`: Get record. Show one record with its field values.
- `alveno_list_operations`: List operations. List the operations (the audit trail of changes) in the instance.
- `alveno_headcount_report`: Headcount report. Headcount per workgroup from the employee list: counts active employees, the number with a termination date, and the skipped inactive ones. Rows are sorted by headcount, largest first. Reads at most 2,000 employees; complete = false when the list is longer. A list that changes while it is read can shift rows, so an employee is counted once by id. GET /v1/{tenant}/employees, paged. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (2)

- `alveno_disable_employee`: Disable employee. Deactivate one employee (the employee stops appearing in lists by default). Reversible with alveno\_enable\_employee.
- `alveno_enable_employee`: Enable employee. Activate a disabled employee again.

### Your UsefulAPI plan (4)

- `alveno_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `alveno_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Alveno tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `alveno_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Alveno (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `alveno_cancel_subscription`: Cancel the paid plan. Cancel every paid Alveno subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run alveno\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Alveno in Claude or ChatGPT?

Count active staff per workgroup. Look up one employee and their fields. Review the records of one employee. Check the audit trail of changes. Disable or enable one employee. See [what you can do](https://usefulapi.io/alveno/#uses) for the details.

### Is this an official Alveno product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Alveno. The server calls the Alveno API with your own Alveno access, so it sees only the data that your account can see.

### How do I connect Alveno to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Alveno by UsefulAPI** and the URL `https://alveno.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Alveno instance ID**, **Alveno region** and **Alveno access token**. Then turn on **Alveno by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http alveno https://alveno.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/alveno/#connect).

### How do I connect Alveno to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Alveno by UsefulAPI** and the URL `https://alveno.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Alveno instance ID**, **Alveno region** and **Alveno access token**. Then install **Alveno by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Alveno MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Alveno instance ID**, **Alveno region** and **Alveno access token**. See [Before you connect](https://usefulapi.io/alveno/#setup) for where to find them.

### Do I put my Alveno key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Alveno instance ID**, **Alveno region** and **Alveno access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Alveno credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Alveno API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Alveno.

### Can the AI change my Alveno data?

Yes, if you approve it. 2 of the 13 Alveno tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`alveno_usage_status` is free). They do not change the limits of the Alveno API, which still apply. Each subscription covers this Alveno server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `alveno_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `alveno_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `alveno_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Alveno tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `alveno_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Alveno MCP server page](https://usefulapi.io/alveno/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
