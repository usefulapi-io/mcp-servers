# Zomentum MCP server

> Read opportunities, contacts, documents and tasks, and add tasks or comments in Zomentum. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zomentum).

- Server URL: https://zomentum.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zomentum/

## Connect Zomentum to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zomentum by UsefulAPI, URL https://zomentum.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zomentum%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzomentum.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zomentum https://zomentum.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zomentum@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zomentum by UsefulAPI' https://zomentum.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zomentum --url https://zomentum.usefulapi.io/mcp`, then `codex mcp login zomentum`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zomentum by UsefulAPI, URL https://zomentum.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zomentum by UsefulAPI, URL https://zomentum.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zomentum.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zomentum API user refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Grow, open **Settings → Users**, open the API user and copy its **Refresh Token**. The API User role needs the Growth plan or the API Access add-on. Reset Token in Grow invalidates the old token. The token is used only to call the API on your behalf and is never shown to anyone.

## Example requests

- Which opportunities are closing this month, and what is their total value?
- Show the open tasks due this week and who they are assigned to.
- Find the client company Acme and list its contacts and open documents.
- Add a comment to the Acme opportunity saying the proposal was sent today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zomentum server only.

## Tools (29)

### Read only (23)

- `zomentum_list_opportunities`: List opportunities. List sales opportunities (deals) with name, stage, value, close date, owner and client company. Optionally limit to one pipeline.
- `zomentum_get_opportunity`: Get opportunity. Fetch one opportunity with its stage, value, close date, linked contacts, documents and comments.
- `zomentum_count_opportunities`: Count opportunities by stage. Count opportunities per pipeline stage, for a pipeline dashboard.
- `zomentum_list_pipelines`: List pipelines. List the sales pipelines and their stages. Use the ids with the opportunity tools.
- `zomentum_get_pipeline`: Get pipeline. Fetch one pipeline with its stages.
- `zomentum_search`: Search workspace. Search across opportunities, client companies, documents, catalog items, users and suppliers by text. Results show only the types the API user may read.
- `zomentum_list_client_companies`: List client companies. List client companies (customers and prospects) with market, source, owner and opportunity count.
- `zomentum_get_client_company`: Get client company. Fetch one client company with its contacts, opportunities and comments.
- `zomentum_list_client_users`: List contacts. List client contacts (people at client companies) with email, phone, job title and company.
- `zomentum_get_client_user`: Get contact. Fetch one client contact.
- `zomentum_list_documents`: List documents. List documents (quotes, proposals, orders and similar) with status, number, recipients and linked opportunity.
- `zomentum_get_document`: Get document. Fetch one document with its status, revisions, recipients and signers.
- `zomentum_get_document_download_url`: Get document PDF link. Return a signed, short-lived URL to download one document as PDF. Share it only with people who may read the document.
- `zomentum_list_items`: List catalog items. List catalog items (products and services) with pricing, category, manufacturer and SKU.
- `zomentum_get_item`: Get catalog item. Fetch one catalog item with its pricing, optionally in one currency.
- `zomentum_list_activities`: List sales activities. List all sales activities (tasks, meetings, calls and emails) in the workspace.
- `zomentum_list_tasks`: List tasks. List sales tasks with title, due date, priority, completion state and linked record.
- `zomentum_list_meetings`: List meetings. List sales meetings with title, start and end time, attendees and linked record.
- `zomentum_list_suppliers`: List suppliers. List suppliers with name, email and drop-ship or electronic PO flags.
- `zomentum_list_users`: List team members. List the team members of the company with email, job title, roles and whether they are disabled.
- `zomentum_get_user`: Get team member. Fetch one team member with roles and settings.
- `zomentum_list_tags`: List tags. List tags with the entity type each tag applies to and its colour.
- `zomentum_list_custom_fields`: List custom fields. List the custom field definitions for one entity type, to read custom field ids and dropdown values.

### Changes data (2)

- `zomentum_create_task`: Create task. Create an open sales task (not completed), with a due date and an optional link to an opportunity, client company or contact. The author must be a team member id.
- `zomentum_add_comment`: Add comment. Add a comment to an opportunity, client company, document or other record. The author must be a team member id.

### Your UsefulAPI plan (4)

- `zomentum_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zomentum_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zomentum tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zomentum_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zomentum (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zomentum_cancel_subscription`: Cancel the paid plan. Cancel every paid Zomentum subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zomentum\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zomentum in Claude or ChatGPT?

Review the deals in each pipeline stage. Prepare a call with a client company. Check the status of a quote or proposal. Review sales tasks and their due dates. Add a follow-up task and a comment. See [what you can do](https://usefulapi.io/zomentum/#uses) for the details.

### Is this an official Zomentum product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zomentum. The server calls the Zomentum API with your own Zomentum access, so it sees only the data that your account can see.

### How do I connect Zomentum to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zomentum by UsefulAPI** and the URL `https://zomentum.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zomentum API user refresh token**. Then turn on **Zomentum by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zomentum https://zomentum.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zomentum/#connect).

### How do I connect Zomentum to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zomentum by UsefulAPI** and the URL `https://zomentum.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zomentum API user refresh token**. Then install **Zomentum by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zomentum MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zomentum API user refresh token**. See [Before you connect](https://usefulapi.io/zomentum/#setup) for where to find it.

### Do I put my Zomentum key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zomentum API user refresh token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zomentum credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zomentum API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zomentum.

### Can the AI change my Zomentum data?

Yes, if you approve it. 2 of the 25 Zomentum tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zomentum_usage_status` is free). They do not change the limits of the Zomentum API, which still apply. Each subscription covers this Zomentum server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zomentum_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zomentum_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zomentum_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zomentum tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zomentum_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zomentum MCP server page](https://usefulapi.io/zomentum/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
