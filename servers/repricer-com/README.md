# Repricer.com MCP server

> Request, download and schedule reports; export and import the repricer file in Repricer.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Repricer.com).

- Server URL: https://repricer-com.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/repricer-com/

## Connect Repricer.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Repricer.com by UsefulAPI, URL https://repricer-com.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Repricer.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frepricer-com.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http repricer-com https://repricer-com.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install repricer-com@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Repricer.com by UsefulAPI' https://repricer-com.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add repricer-com --url https://repricer-com.usefulapi.io/mcp`, then `codex mcp login repricer-com`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Repricer.com by UsefulAPI, URL https://repricer-com.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Repricer.com by UsefulAPI, URL https://repricer-com.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://repricer-com.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Admin username** and **Admin password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The Repricer API needs the **Ultimate or Extreme** plan. Use the admin login of your account; the API uses HTTP Basic authentication with it. Reports and files pass to your chosen AI client. An import changes live repricing settings, so it always needs your approval in the chat. If you change the admin password, connect again with the new one.

## Example requests

- Request a new inventory report for my Amazon channel and tell me when it is ready.
- Download my latest inventory report and list the products that are priced at their minimum.
- Schedule the inventory report to run every 8 hours.
- Export my repricer file and show the SKUs that have no minimum price.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Repricer.com server only.

## Tools (11)

### Read only (4)

- `repricer_list_report_requests`: List report requests. List report requests with their status (ReportRequestId, report type, processing status). Use it to find the ReportRequestId of a report that you requested.
- `repricer_list_reports`: List reports. List the generated reports that are ready to download, with their ReportId and availability date. Use a ReportId with repricer\_download\_report.
- `repricer_download_report`: Download a report. Download a generated report as CSV text by its ReportId (from repricer\_list\_reports). Long files are cut by the server, and the reply says so.
- `repricer_get_repricer_file`: Get the repricer file. Export the account's repricer file as CSV: the All Available Fields Amazon template with every listing. The call has a 2-minute timeout and is not suitable above 25,000 SKUs; use a report for large accounts. Long files are cut by the server, and the reply says so.

### Changes data (3)

- `repricer_submit_report_request`: Submit a report request. Ask Repricer to generate a report (for example \_\_INVENTORY\_\_). It returns a ReportRequestId. Repricer starts the next report only after the previous one completes. Check progress with repricer\_list\_report\_requests.
- `repricer_schedule_report`: Schedule a report. Create or change a report schedule, so Repricer regenerates the report on that period (each new run overwrites the last report). Use schedule NEVER to remove the schedule. Schedule values: 30\_MINUTES, 1\_HOUR, 2\_HOURS, 4\_HOURS, 8\_HOURS, 12\_HOURS, 1\_DAY, 2\_DAYS, 3\_DAYS, 7\_DAYS, 14\_DAYS, 15\_DAYS, 30\_DAYS, NEVER.
- `repricer_upload_repricer_file`: Upload a repricer file. Import a CSV file into the Repricer account. The import changes repricing settings (minimum and maximum prices, rules) of the listings in the file, and so can change live prices on the marketplace. Only the All Available Fields Amazon template is supported. A second import fails until the first one finishes. Pass confirm true only after the user approved this exact file.

### Your UsefulAPI plan (4)

- `repricer_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `repricer_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Repricer.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `repricer_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Repricer.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `repricer_cancel_subscription`: Cancel the paid plan. Cancel every paid Repricer.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run repricer\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Repricer.com in Claude or ChatGPT?

Request an inventory report and download it when ready. Find products that sit at their minimum price. Find SKUs with no minimum price. Regenerate a report every 8 hours. Import an approved repricer file. See [what you can do](https://usefulapi.io/repricer-com/#uses) for the details.

### Is this an official Repricer.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Repricer.com. The server calls the Repricer.com API with your own Repricer.com access, so it sees only the data that your account can see.

### How do I connect Repricer.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Repricer.com by UsefulAPI** and the URL `https://repricer-com.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Admin username** and **Admin password**. Then turn on **Repricer.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http repricer-com https://repricer-com.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/repricer-com/#connect).

### How do I connect Repricer.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Repricer.com by UsefulAPI** and the URL `https://repricer-com.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Admin username** and **Admin password**. Then install **Repricer.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Repricer.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Admin username** and **Admin password**. See [Before you connect](https://usefulapi.io/repricer-com/#setup) for where to find them.

### Do I put my Repricer.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Admin username** and **Admin password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Repricer.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Repricer.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Repricer.com.

### Can the AI change my Repricer.com data?

Yes, if you approve it. 3 of the 7 Repricer.com tools can create or change data. The other 4 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`repricer_usage_status` is free). They do not change the limits of the Repricer.com API, which still apply. Each subscription covers this Repricer.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `repricer_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `repricer_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `repricer_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Repricer.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `repricer_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Repricer.com MCP server page](https://usefulapi.io/repricer-com/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
