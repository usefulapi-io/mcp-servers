# SimpleAMS MCP server

> Read clients, policies, leads and commissions; create and update records in SimpleAMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SimpleAMS).

- Server URL: https://simpleams.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/simpleams/

## Connect SimpleAMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SimpleAMS by UsefulAPI, URL https://simpleams.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SimpleAMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsimpleams.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http simpleams https://simpleams.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install simpleams@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SimpleAMS by UsefulAPI' https://simpleams.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add simpleams --url https://simpleams.usefulapi.io/mcp`, then `codex mcp login simpleams`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SimpleAMS by UsefulAPI, URL https://simpleams.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SimpleAMS by UsefulAPI, URL https://simpleams.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://simpleams.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimpleAMS REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in SimpleAMS → **Settings → API & Webhooks → Manage API Keys**. The REST API needs the Manager plan or higher. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my clients have a policy renewing in the next 30 days?
- Create a new lead for Jane Smith from the spring campaign and assign it to agent 12.
- Show the commission transactions for carrier 5 from last month.
- Attach the signed application PDF to client 42.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SimpleAMS server only.

## Tools (32)

### Read only (16)

- `simpleams_get_me`: Check the API key. Show the user the API key belongs to and the key's permissions. Use it first to confirm the key works.
- `simpleams_list_clients`: List clients. List clients the key can see, with optional search and filters. Social Security numbers are never returned.
- `simpleams_get_client`: Get a client. Get one client, including phones, addresses and dependents.
- `simpleams_list_policies`: List policies. List policies with optional search and filters.
- `simpleams_get_policy`: Get a policy. Get one policy.
- `simpleams_list_leads`: List leads. List leads with optional search and filters, including date range.
- `simpleams_get_lead`: Get a lead. Get one lead.
- `simpleams_list_agents`: List agents. List agents with optional search and status filter. Social Security numbers and dates of birth are never returned.
- `simpleams_get_agent`: Get an agent. Get one agent.
- `simpleams_list_carriers`: List carriers. List insurance carriers with optional search and status filter.
- `simpleams_get_carrier`: Get a carrier. Get one carrier.
- `simpleams_list_documents`: List documents. List documents with optional filters: collection, search, and the record they attach to (related\_type and related\_id).
- `simpleams_get_document`: Get a document. Get the details of one document (name, type, size, the record it attaches to).
- `simpleams_download_document`: Download a document. Download one document (up to 10 MB). Returns its type and size, then the content: PDF as text, an image as an image, text files as text. Other types must be opened in the app.
- `simpleams_list_commissions`: List commission transactions. List commission transactions (read-only) with filters for agent, carrier, policy, type, status, source and date range.
- `simpleams_get_commission`: Get a commission transaction. Get one commission transaction (read-only).

### Changes data (12)

- `simpleams_create_client`: Create a client. Create a client. Required: first\_name, last\_name, client\_type. Add other fields in fields. Creating runs the same audit, notification and webhook steps as the app.
- `simpleams_update_client`: Update a client. Update a client. Send only the fields to change in fields; other fields keep their values.
- `simpleams_create_policy`: Create a policy. Create a policy. Required: client\_id, agent\_id, carrier\_id, policy\_number, policy\_status, effective\_date (yyyy-mm-dd). Creating runs the same renewal and commission processing as the app.
- `simpleams_update_policy`: Update a policy. Update a policy. Send only the fields to change in fields. Updating runs the same renewal and commission processing as the app.
- `simpleams_create_lead`: Create a lead. Create a lead. Required: first\_name, last\_name, status. Paid-marketing fields (lead\_cost, marketing\_platform, marketing\_platform\_other) go in fields.
- `simpleams_update_lead`: Update a lead. Update a lead. Send only the fields to change in fields.
- `simpleams_create_agent`: Create an agent. Create an agent. Required: first\_name, last\_name, email, phone\_direct, agent\_code, status, address (city, state, zip\_code), system\_access\_option (none, create or link). Other fields go in fields.
- `simpleams_update_agent`: Update an agent. Update an agent. Send only the fields to change in fields.
- `simpleams_create_carrier`: Create a carrier. Create a carrier. Required: name, status (Active or Inactive). Other fields go in fields.
- `simpleams_update_carrier`: Update a carrier. Update a carrier. Send only the fields to change in fields.
- `simpleams_upload_document`: Upload a document. Attach a file (10 MB maximum) to a client, policy, lead or carrier. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Allowed types: pdf, doc, docx, xls, xlsx, ppt, pptx, txt, csv, jpg, jpeg, png. policy\_id is allowed only when uploading to a client.
- `simpleams_import_commission_statement`: Import a commission statement. Import a carrier commission statement with all its lines in one call. The statement arrives as Pending Review with unmatched lines; the user runs Auto-Match in the app. At most 700 lines per call. The key's user needs the Import Commission Statements permission.

### Your UsefulAPI plan (4)

- `simpleams_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `simpleams_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SimpleAMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `simpleams_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SimpleAMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `simpleams_cancel_subscription`: Cancel the paid plan. Cancel every paid SimpleAMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run simpleams\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SimpleAMS in Claude or ChatGPT?

Review policies before a client call. Create a new lead for a prospect. Attach a signed file to a client. Download a client's documents. Review commissions for one carrier. Import a carrier commission statement. See [what you can do](https://usefulapi.io/simpleams/#uses) for the details.

### Is this an official SimpleAMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SimpleAMS. The server calls the SimpleAMS API with your own SimpleAMS access, so it sees only the data that your account can see.

### How do I connect SimpleAMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SimpleAMS by UsefulAPI** and the URL `https://simpleams.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SimpleAMS REST API key**. Then turn on **SimpleAMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http simpleams https://simpleams.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/simpleams/#connect).

### How do I connect SimpleAMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SimpleAMS by UsefulAPI** and the URL `https://simpleams.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SimpleAMS REST API key**. Then install **SimpleAMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SimpleAMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SimpleAMS REST API key**. See [Before you connect](https://usefulapi.io/simpleams/#setup) for where to find it.

### Do I put my SimpleAMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SimpleAMS REST API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SimpleAMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SimpleAMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SimpleAMS.

### Can the AI change my SimpleAMS data?

Yes, if you approve it. 12 of the 28 SimpleAMS tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`simpleams_usage_status` is free). They do not change the limits of the SimpleAMS API, which still apply. Each subscription covers this SimpleAMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `simpleams_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `simpleams_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `simpleams_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SimpleAMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `simpleams_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SimpleAMS MCP server page](https://usefulapi.io/simpleams/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
