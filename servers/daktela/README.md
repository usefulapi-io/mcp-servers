# Daktela MCP server

> Read tickets, calls, transcripts, emails, chats, contacts and agent status in Daktela. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Daktela).

- Server URL: https://daktela.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/daktela/

## Connect Daktela to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Daktela by UsefulAPI, URL https://daktela.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Daktela%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdaktela.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http daktela https://daktela.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install daktela@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Daktela by UsefulAPI' https://daktela.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add daktela --url https://daktela.usefulapi.io/mcp`, then `codex mcp login daktela`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Daktela by UsefulAPI, URL https://daktela.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Daktela by UsefulAPI, URL https://daktela.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://daktela.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Daktela instance name** and **Daktela access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Instance name: the part before **.daktela.com** (for example `acme`). Access token: in Daktela, open your **user details** and copy the token. The token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which tickets are open right now, and which were edited longest ago?
- How many tickets are waiting for a customer reply?
- Show the latest call transcripts and summarise any complaints in them.
- Which agents are online right now?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Daktela server only.

## Tools (32)

### Read only (28)

- `daktela_list_tickets`: List tickets. List helpdesk tickets. Filter by stage (OPEN = agent working, WAIT = awaiting customer, CLOSE = resolved, ARCHIVE = archived), by agent login, or by category.
- `daktela_get_ticket`: Get ticket. Get one ticket with its fields, stage, priority, owner and contact.
- `daktela_count_tickets`: Count tickets. Count tickets, optionally by stage or agent login. Daktela API: GET /api/v6/tickets.json (total only).
- `daktela_list_ticket_categories`: List ticket categories. List ticket categories used to group tickets.
- `daktela_list_activities`: List activities. List activities (the timeline of ticket and contact events).
- `daktela_list_calls`: List calls. List call activities (inbound and outbound calls with duration, queue and agent).
- `daktela_get_call`: Get call. Get one call activity with its details.
- `daktela_list_call_transcripts`: List call transcripts. List transcript segments of recorded calls (one speaker segment per row). Filter by activity (the call id) to read one call in order.
- `daktela_list_emails`: List emails. List email activities (inbound and outbound emails in tickets).
- `daktela_get_email`: Get email. Get one email activity including its body.
- `daktela_list_chats`: List chats. List chat activities for one messaging channel (webchat, sms, messenger, instagram, whatsapp, viber). Daktela API: GET /api/v6/\<channel endpoint\>.json (activitiesWeb, activitiesSms, activitiesFbm, activitiesIgdm, activitiesWap or activitiesVbr).
- `daktela_list_contacts`: List contacts. List contacts (people who contact the company).
- `daktela_get_contact`: Get contact. Get one contact with its fields.
- `daktela_list_accounts`: List accounts. List accounts (companies that contacts belong to).
- `daktela_get_account`: Get account. Get one account with its fields.
- `daktela_list_crm_records`: List CRM records. List CRM records (custom CRM objects linked to contacts and accounts).
- `daktela_list_campaign_records`: List campaign records. List outbound campaign records (contacts to call or email in a campaign).
- `daktela_list_campaign_types`: List campaign types. List campaign types.
- `daktela_list_articles`: List knowledge base articles. List knowledge base articles.
- `daktela_list_article_folders`: List article folders. List knowledge base folders.
- `daktela_get_article`: Get article. Get one knowledge base article with its content.
- `daktela_list_realtime_sessions`: List real-time sessions. List current agent sessions (status, queue and pause state right now).
- `daktela_list_users`: List users. List users (agents) with their login names. Use the login name in other filters.
- `daktela_list_queues`: List queues. List queues that route calls and tickets to agents.
- `daktela_list_groups`: List groups. List agent groups.
- `daktela_list_statuses`: List statuses. List ticket and activity statuses.
- `daktela_list_pauses`: List pauses. List agent pause reasons (for example break or training).
- `daktela_list_templates`: List templates. List reply templates (canned email and chat texts).

### Your UsefulAPI plan (4)

- `daktela_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `daktela_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Daktela tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `daktela_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Daktela (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `daktela_cancel_subscription`: Cancel the paid plan. Cancel every paid Daktela subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run daktela\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Daktela in Claude or ChatGPT?

Find open tickets and their workload. Read a ticket with its contact and timeline. Summarise complaints in call transcripts. Read emails and chat messages of a customer. See which agents are online and paused. Find a knowledge base article for a customer question. See [what you can do](https://usefulapi.io/daktela/#uses) for the details.

### Is this an official Daktela product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Daktela. The server calls the Daktela API with your own Daktela access, so it sees only the data that your account can see.

### How do I connect Daktela to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Daktela by UsefulAPI** and the URL `https://daktela.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Daktela instance name** and **Daktela access token**. Then turn on **Daktela by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http daktela https://daktela.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/daktela/#connect).

### How do I connect Daktela to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Daktela by UsefulAPI** and the URL `https://daktela.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Daktela instance name** and **Daktela access token**. Then install **Daktela by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Daktela MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Daktela instance name** and **Daktela access token**. See [Before you connect](https://usefulapi.io/daktela/#setup) for where to find them.

### Do I put my Daktela key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Daktela instance name** and **Daktela access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Daktela credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Daktela API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Daktela.

### Can the AI change my Daktela data?

All 28 Daktela tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`daktela_usage_status` is free). They do not change the limits of the Daktela API, which still apply. Each subscription covers this Daktela server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `daktela_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `daktela_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `daktela_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Daktela tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `daktela_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Daktela MCP server page](https://usefulapi.io/daktela/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
