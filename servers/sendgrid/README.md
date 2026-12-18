# SendGrid MCP server

> Send email and read templates, marketing contacts, lists, stats, bounces and unsubscribes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SendGrid).

- Server URL: https://sendgrid.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendgrid/

## Connect SendGrid to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SendGrid by UsefulAPI, URL https://sendgrid.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SendGrid%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendgrid.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendgrid https://sendgrid.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendgrid@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SendGrid by UsefulAPI' https://sendgrid.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendgrid --url https://sendgrid.usefulapi.io/mcp`, then `codex mcp login sendgrid`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SendGrid by UsefulAPI, URL https://sendgrid.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SendGrid by UsefulAPI, URL https://sendgrid.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendgrid.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendGrid API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in SendGrid → **Settings → API Keys** (create a key with Full Access, or at least read access). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many emails did we deliver last week, and how many bounced?
- Show the addresses that bounced recently and why.
- How many marketing contacts do we have in total?
- Show last week's email delivery, bounce and spam complaint counts.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SendGrid server only.

## Tools (15)

### Read only (9)

- `sendgrid_ping`: Ping (health check). Health check — verifies the API key works and returns the scopes (permissions) granted to it.
- `sendgrid_list_templates`: List email templates. List your transactional email templates (Dynamic and/or Legacy). Returns { result: \[...\], \_metadata } — use \_metadata.next / page\_token to paginate.
- `sendgrid_get_template`: Get email template. Get a single transactional email template by id, including its versions (subject + content).
- `sendgrid_list_marketing_lists`: List marketing lists. List your Marketing Campaigns contact lists, each with its id, name, and contact\_count. Returns { result: \[...\], \_metadata }.
- `sendgrid_get_contact_count`: Get contact count. Get the total number of Marketing Campaigns contacts on your account. Returns { contact\_count, billable\_count }.
- `sendgrid_search_contacts_by_email`: Search contacts by email. Look up marketing contacts by exact email address (a read-only lookup — mutates nothing). Returns { result: { "\<email\>": { contact: {...} } } }.
- `sendgrid_get_stats`: Get email stats. Get global email statistics over a date range (delivered, opens, clicks, bounces, spam reports, etc.). Returns an array of { date, stats: \[{ metrics: {...} }\] }.
- `sendgrid_list_bounces`: List bounces. List bounced email addresses (the bounce suppression list). Returns an array of { created, email, reason, status }.
- `sendgrid_list_global_unsubscribes`: List global unsubscribes. List globally-unsubscribed email addresses (the global suppression list). Returns an array of { created, email }.

### Changes data (2)

- `sendgrid_send_mail`: Send email. SENDS A REAL EMAIL immediately via SendGrid. Provide `from_email` and one or more `to` recipients, plus EITHER a subject + content OR a `template_id` (dynamic template ids start with "d-", pass values via dynamic\_template\_data). Returns { status: "accepted", message\_id }.
- `sendgrid_add_or_update_contacts`: Add or update marketing contacts. UPSERTS marketing contacts (creates new ones, updates existing ones by email) and optionally adds them to lists. This is an ASYNC job — returns { job\_id } you can poll.

### Your UsefulAPI plan (4)

- `sendgrid_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendgrid_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SendGrid tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendgrid_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SendGrid (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendgrid_cancel_subscription`: Cancel the paid plan. Cancel every paid SendGrid subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendgrid\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SendGrid in Claude or ChatGPT?

Check delivery, bounce and spam numbers for a period. List bounced and unsubscribed addresses. Check our marketing contacts and lists. Review our email templates. Send an email or a template email. Add or update marketing contacts. See [what you can do](https://usefulapi.io/sendgrid/#uses) for the details.

### Is this an official SendGrid product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SendGrid. The server calls the SendGrid API with your own SendGrid access, so it sees only the data that your account can see.

### How do I connect SendGrid to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SendGrid by UsefulAPI** and the URL `https://sendgrid.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SendGrid API key**. Then turn on **SendGrid by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendgrid https://sendgrid.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendgrid/#connect).

### How do I connect SendGrid to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SendGrid by UsefulAPI** and the URL `https://sendgrid.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SendGrid API key**. Then install **SendGrid by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SendGrid MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SendGrid API key**. See [Before you connect](https://usefulapi.io/sendgrid/#setup) for where to find it.

### Do I put my SendGrid key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendGrid API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SendGrid credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SendGrid API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SendGrid.

### Can the AI change my SendGrid data?

Yes, if you approve it. 2 of the 11 SendGrid tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendgrid_usage_status` is free). They do not change the limits of the SendGrid API, which still apply. Each subscription covers this SendGrid server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendgrid_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendgrid_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendgrid_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SendGrid tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendgrid_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SendGrid MCP server page](https://usefulapi.io/sendgrid/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
