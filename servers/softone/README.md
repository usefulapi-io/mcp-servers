# SoftOne MCP server

> List business objects and search or read records in SoftOne. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SoftOne).

- Server URL: https://softone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/softone/

## Connect SoftOne to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SoftOne by UsefulAPI, URL https://softone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SoftOne%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsoftone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http softone https://softone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install softone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SoftOne by UsefulAPI' https://softone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add softone --url https://softone.usefulapi.io/mcp`, then `codex mcp login softone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SoftOne by UsefulAPI, URL https://softone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SoftOne by UsefulAPI, URL https://softone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://softone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SoftOne installation host label**, **Web Service AppID**, **SoftOne Web Account username** and **SoftOne Web Account password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

SoftOne requires the paid Web Service Connector module and a Web Account with access to the selected AppID. Enter the host label from your registered-name or serial-number address (for example, acme.oncloud.gr), then the AppID and login details. If this account has one company/branch selection, it is selected automatically. If it has several, the login page shows the available selections; choose one by entering its COMPANY, BRANCH, MODULE, and REFID values. The shared login form trims surrounding whitespace from fields. If your password has leading or trailing spaces, enter the password without those spaces and set the matching space counts below. Use a dedicated least-privilege Web Account. Your credentials are used to call SoftOne on your behalf and are never shown to the AI client.

## Example requests

- Which Business Objects are in my SoftOne application catalog?
- Show me the fields in the CUSTOMER business object.
- Find customers whose code begins with 30.
- Read SoftOne customer record 47.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SoftOne server only.

## Tools (9)

### Read only (5)

- `softone_list_objects`: List SoftOne business objects. List Business Objects in the SoftOne application catalog, with their type and caption. This is object metadata; it does not prove that the current Web Account can read records from every listed object. Uses getObjects.
- `softone_get_object_tables`: List object tables. List the tables belonging to one Business Object, such as CUSTOMER. Uses getObjectTables.
- `softone_get_table_fields`: List table fields. Return field names, types, captions, and editability for a table in a Business Object. Uses getTableFields.
- `softone_list_records`: Search SoftOne records. Run a SoftOne browser and return up to 100 matching rows plus field and column metadata. FILTERS uses SoftOne's documented browser filter syntax; this tool only reads records. Uses getBrowserInfo VERSION 2.
- `softone_get_record`: Get a SoftOne record. Read one record by its Business Object and key. Optional LOCATEINFO selects fields and related tables using SoftOne's documented syntax. Uses getData and never changes data.

### Your UsefulAPI plan (4)

- `softone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `softone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SoftOne tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `softone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SoftOne (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `softone_cancel_subscription`: Cancel the paid plan. Cancel every paid SoftOne subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run softone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SoftOne in Claude or ChatGPT?

Explore the business objects of the application. Search records with a browser filter. Read one record by its key. See [what you can do](https://usefulapi.io/softone/#uses) for the details.

### Is this an official SoftOne product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SoftOne. The server calls the SoftOne API with your own SoftOne access, so it sees only the data that your account can see.

### How do I connect SoftOne to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SoftOne by UsefulAPI** and the URL `https://softone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SoftOne installation host label**, **Web Service AppID**, **SoftOne Web Account username** and **SoftOne Web Account password**. Then turn on **SoftOne by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http softone https://softone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/softone/#connect).

### How do I connect SoftOne to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SoftOne by UsefulAPI** and the URL `https://softone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SoftOne installation host label**, **Web Service AppID**, **SoftOne Web Account username** and **SoftOne Web Account password**. Then install **SoftOne by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SoftOne MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SoftOne installation host label**, **Web Service AppID**, **SoftOne Web Account username** and **SoftOne Web Account password**. See [Before you connect](https://usefulapi.io/softone/#setup) for where to find them.

### Do I put my SoftOne key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SoftOne installation host label**, **Web Service AppID**, **SoftOne Web Account username** and **SoftOne Web Account password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SoftOne credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SoftOne API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SoftOne.

### Can the AI change my SoftOne data?

All 5 SoftOne tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`softone_usage_status` is free). They do not change the limits of the SoftOne API, which still apply. Each subscription covers this SoftOne server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `softone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `softone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `softone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SoftOne tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `softone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SoftOne MCP server page](https://usefulapi.io/softone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
