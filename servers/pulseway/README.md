# Pulseway MCP server

> List devices, alerts, antivirus status and audit logs, and run scripts on devices in Pulseway. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Pulseway).

- Server URL: https://pulseway.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/pulseway/

## Connect Pulseway to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Pulseway by UsefulAPI, URL https://pulseway.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Pulseway%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpulseway.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http pulseway https://pulseway.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install pulseway@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Pulseway by UsefulAPI' https://pulseway.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add pulseway --url https://pulseway.usefulapi.io/mcp`, then `codex mcp login pulseway`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Pulseway by UsefulAPI, URL https://pulseway.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Pulseway by UsefulAPI, URL https://pulseway.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://pulseway.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pulseway Token ID** and **Pulseway Token Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Pulseway: Administration \> Configuration \> API Access \> Third-Party Access \> Create Token, and give it the permissions you need (sign-in uses Environment Information). The server name is under Server Admin \> Overview \> Server Information \> Name. The pair is used only to call the Pulseway API on your behalf and to derive a private account id; it is never shown to anyone. Self-hosted Enterprise Servers on another domain are not supported yet.

## Example requests

- List the devices in the organization with 'Acme' in its name.
- Show the critical notifications raised for device WEB-01 this week.
- Which automation scripts can run on our devices?
- Show the audit log entries from the last 24 hours.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Pulseway server only.

## Tools (20)

### Read only (15)

- `pulseway_get_environment`: Get environment. Show the Pulseway instance behind this token: customer name, server type (SaaS or On-Prem), product version, language and license dates.
- `pulseway_get_rate_limits`: Get rate limits. Show the remaining requests for this token per endpoint and the failed-request limits per IP address. Use it before a large batch of calls.
- `pulseway_list_devices`: List devices. List devices (computers and servers) with their group, site and organization. Filter with OData $filter on Identifier or Name.
- `pulseway_get_device`: Get a device. Show one device: name, group, site, organization and agent state.
- `pulseway_get_device_antivirus`: Get device antivirus status. Show the antivirus state of one device: protection, definitions and scan status.
- `pulseway_list_device_notifications`: List device notifications. List the notifications (alerts) raised for one device. Filter on Id, Message, DateTime or Priority.
- `pulseway_list_notifications`: List notifications. List notifications across all devices. Filter on Id, Message, DateTime or Priority.
- `pulseway_list_assets`: List assets. List assets (hardware and software inventory records) with their group and description. Filter on Identifier, Name, GroupName or Description.
- `pulseway_list_organizations`: List organizations. List organizations (customers of the MSP).
- `pulseway_list_sites`: List sites. List sites (locations within an organization).
- `pulseway_list_groups`: List groups. List groups (device groups within a site).
- `pulseway_list_scripts`: List automation scripts. List the automation scripts that can run on devices, with their id, name and input variables.
- `pulseway_get_script_executions`: Get script executions on a device. List the past runs of one script on one device, with state and times.
- `pulseway_list_workflows`: List automation workflows. List the automation workflows in this instance, with their trigger type.
- `pulseway_list_audit_logs`: List audit log entries. List audit log entries: who did what in Pulseway and when. Filter on the audit fields, e.g. EventDescription or AuditLogRecordDateTime.

### Changes data (1)

- `pulseway_run_script`: Run a script on a device (write). WRITE ACTION: runs one automation script on ONE device. The device must be online. Each call starts a new run. After an error, check pulseway\_get\_script\_executions for the device before any second call.

### Your UsefulAPI plan (4)

- `pulseway_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `pulseway_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Pulseway tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `pulseway_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Pulseway (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `pulseway_cancel_subscription`: Cancel the paid plan. Cancel every paid Pulseway subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run pulseway\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Pulseway in Claude or ChatGPT?

List devices and their agent state. Review recent device alerts. Check antivirus status of a device. Review past script runs on a device. Run a script on an online device. Find who changed what in Pulseway. See [what you can do](https://usefulapi.io/pulseway/#uses) for the details.

### Is this an official Pulseway product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Pulseway. The server calls the Pulseway API with your own Pulseway access, so it sees only the data that your account can see.

### How do I connect Pulseway to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Pulseway by UsefulAPI** and the URL `https://pulseway.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Pulseway Token ID** and **Pulseway Token Secret**. Then turn on **Pulseway by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http pulseway https://pulseway.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/pulseway/#connect).

### How do I connect Pulseway to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Pulseway by UsefulAPI** and the URL `https://pulseway.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Pulseway Token ID** and **Pulseway Token Secret**. Then install **Pulseway by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Pulseway MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Pulseway Token ID** and **Pulseway Token Secret**. See [Before you connect](https://usefulapi.io/pulseway/#setup) for where to find them.

### Do I put my Pulseway key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Pulseway Token ID** and **Pulseway Token Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Pulseway credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Pulseway API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Pulseway.

### Can the AI change my Pulseway data?

Yes, if you approve it. 1 of the 16 Pulseway tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`pulseway_usage_status` is free). They do not change the limits of the Pulseway API, which still apply. Each subscription covers this Pulseway server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `pulseway_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `pulseway_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `pulseway_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Pulseway tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `pulseway_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Pulseway MCP server page](https://usefulapi.io/pulseway/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
