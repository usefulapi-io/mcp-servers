# MailerSend MCP server

> Read messages, delivery activity, domains and suppressions, and send email in MailerSend. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by MailerSend).

- Server URL: https://mailersend.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailersend/

## Connect MailerSend to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name MailerSend by UsefulAPI, URL https://mailersend.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=MailerSend%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailersend.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailersend https://mailersend.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailersend@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'MailerSend by UsefulAPI' https://mailersend.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailersend --url https://mailersend.usefulapi.io/mcp`, then `codex mcp login mailersend`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name MailerSend by UsefulAPI, URL https://mailersend.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name MailerSend by UsefulAPI, URL https://mailersend.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailersend.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailerSend API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy a token in your MailerSend account, in the API tokens section. The token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many emails did we send and open this month, by day?
- Which of our sending domains are verified, and which DNS records are still missing?
- Show the last 20 messages that bounced.
- Send a short welcome email to jane@example.com from our support address.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this MailerSend server only.

## Tools (22)

### Read only (17)

- `mailersend_get_api_quota`: Get API quota. Show the API quota left for this account. Uses GET /api-quota.
- `mailersend_list_domains`: List domains. List the sending domains of the account, with their verification and sending settings. Uses GET /domains.
- `mailersend_get_domain`: Get a domain. Get one sending domain by id. Uses GET /domains/{domain\_id}.
- `mailersend_get_domain_dns_records`: Get domain DNS records. Get the DNS records (SPF, DKIM, tracking) a domain needs. Uses GET /domains/{domain\_id}/dns-records.
- `mailersend_get_domain_verification_status`: Get domain verification status. Check whether a domain passed DNS verification. Uses GET /domains/{domain\_id}/verify.
- `mailersend_list_messages`: List messages. List sent messages of the account. Uses GET /messages.
- `mailersend_get_message`: Get a message. Get one sent message by id. Uses GET /messages/{message\_id}.
- `mailersend_list_activity`: List activity for a domain. List delivery activity events (sent, delivered, opened, clicked, bounced, ...) for one domain in a time range. Uses GET /activity/{domain\_id}.
- `mailersend_get_activity`: Get one activity event. Get one activity event by id. Uses GET /activities/{activity\_id}.
- `mailersend_get_analytics_by_date`: Get analytics by date. Count activity events per day for a time range. Pass one or more event names in events (for example sent, opened, clicked). Uses GET /analytics/date.
- `mailersend_list_recipients`: List recipients. List recipients stored in the account. Uses GET /recipients.
- `mailersend_get_recipient`: Get a recipient. Get one recipient by id. Uses GET /recipients/{recipient\_id}.
- `mailersend_list_suppressions`: List a suppression list. List the addresses on one suppression list: blocklist, hard-bounces, spam-complaints or unsubscribes. Read only; this tool does not add or remove addresses.
- `mailersend_list_templates`: List templates. List email templates of the account. Uses GET /templates.
- `mailersend_list_scheduled_messages`: List scheduled messages. List messages scheduled to send later. Uses GET /message-schedules.
- `mailersend_list_sender_identities`: List sender identities. List the sender identities (from addresses and names) of the account. Uses GET /identities.
- `mailersend_list_webhooks`: List webhooks. List the webhooks set up for one domain. Uses GET /webhooks?domain\_id.

### Changes data (1)

- `mailersend_send_email`: Send an email. SENDS A REAL EMAIL to the given recipients from a sender of the account's verified domain. Only call it when the user asked to send this message. Uses POST /email.

### Your UsefulAPI plan (4)

- `mailersend_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailersend_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MailerSend tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailersend_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MailerSend (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailersend_cancel_subscription`: Cancel the paid plan. Cancel every paid MailerSend subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailersend\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with MailerSend in Claude or ChatGPT?

Check delivery and bounces for a time range. Confirm a sending domain is ready. Look up a recipient and review sent messages. Send one email from a verified sender. Review scheduled messages and webhooks. See [what you can do](https://usefulapi.io/mailersend/#uses) for the details.

### Is this an official MailerSend product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by MailerSend. The server calls the MailerSend API with your own MailerSend access, so it sees only the data that your account can see.

### How do I connect MailerSend to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **MailerSend by UsefulAPI** and the URL `https://mailersend.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **MailerSend API token**. Then turn on **MailerSend by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailersend https://mailersend.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailersend/#connect).

### How do I connect MailerSend to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **MailerSend by UsefulAPI** and the URL `https://mailersend.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **MailerSend API token**. Then install **MailerSend by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted MailerSend MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **MailerSend API token**. See [Before you connect](https://usefulapi.io/mailersend/#setup) for where to find it.

### Do I put my MailerSend key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **MailerSend API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my MailerSend credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the MailerSend API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in MailerSend.

### Can the AI change my MailerSend data?

Yes, if you approve it. 1 of the 18 MailerSend tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailersend_usage_status` is free). They do not change the limits of the MailerSend API, which still apply. Each subscription covers this MailerSend server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailersend_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailersend_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailersend_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a MailerSend tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailersend_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [MailerSend MCP server page](https://usefulapi.io/mailersend/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
