# Elastic Email MCP server

> Read stats and contacts; send transactional email and manage list membership in Elastic Email. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Elastic Email).

- Server URL: https://elastic-email.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/elastic-email/

## Connect Elastic Email to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Elastic Email by UsefulAPI, URL https://elastic-email.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Elastic%20Email%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Felastic-email.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http elastic-email https://elastic-email.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install elastic-email@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Elastic Email by UsefulAPI' https://elastic-email.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add elastic-email --url https://elastic-email.usefulapi.io/mcp`, then `codex mcp login elastic-email`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Elastic Email by UsefulAPI, URL https://elastic-email.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Elastic Email by UsefulAPI, URL https://elastic-email.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://elastic-email.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elastic Email API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Elastic Email → **Settings → API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many emails did we send and how many bounced last week?
- Which contacts unsubscribed from our newsletter this month?
- Send a receipt to jane@example.com from billing@yourdomain.com.
- Pause the 'Spring sale' campaign and show its statistics.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Elastic Email server only.

## Tools (25)

### Read only (16)

- `elasticemail_get_account`: Get account. Get the account behind the API key: identity, profile, daily send limit, email credits and feature flags. Good first call to check the key works.
- `elasticemail_get_statistics`: Get sending statistics. Get summary sending counts for a date range: recipients, delivered, bounced, opened, clicked, unsubscribed and complaints.
- `elasticemail_list_campaigns`: List campaigns. List email campaigns, optionally filtered by a name fragment. Shows each campaign's name, status and recipients.
- `elasticemail_get_campaign`: Get a campaign. Get one campaign by name: its content, status, recipient lists and options.
- `elasticemail_get_campaign_statistics`: Get campaign statistics. Get sending counts for one campaign: recipients, delivered, bounced, opened, clicked and unsubscribed.
- `elasticemail_list_contacts`: List contacts. List contacts in the account with their status (Active, Bounced, Unsubscribed, Abuse and more), names and custom fields.
- `elasticemail_get_contact`: Get a contact. Get one contact by email address: status, consent, source, dates and activity.
- `elasticemail_list_lists`: List contact lists. List the contact lists in the account, with their names and creation dates.
- `elasticemail_get_list_contacts`: List contacts in a list. List the contacts that belong to one contact list.
- `elasticemail_list_suppressions`: List suppressions. List suppressed addresses: bounces, complaints and unsubscribes. The account does not send to these.
- `elasticemail_list_templates`: List templates. List email templates in the Personal or Global scope. Use a template name with elasticemail\_get\_template.
- `elasticemail_get_template`: Get a template. Get one email template by name, with its subject and body.
- `elasticemail_list_domains`: List sending domains. List the sending domains with their verification state (SPF, DKIM, DMARC) and tracking settings. Check here before sending from a new address.
- `elasticemail_list_events`: List email events. List recent delivery events for the account in a date range: sent, delivered, opened, clicked, bounced and so on.
- `elasticemail_get_transaction_events`: Get events for a transaction. Get the delivery events for one send, by its transaction id (from a send or a campaign).
- `elasticemail_get_transaction_status`: Get status of a transaction. Get the status of one send by transaction id: recipient count, sent, delivered, failed and pending, with error text for failures.

### Changes data (5)

- `elasticemail_pause_campaign`: Pause a campaign. Pause a running campaign by name. Pausing stops further sends from that campaign; it can be resumed in Elastic Email.
- `elasticemail_send_email`: Send an email. Send ONE transactional email (for example a receipt or a password reset) to up to 50 recipients. It is sent for real and cannot be unsent. Not for bulk or marketing mail: use campaigns in Elastic Email for that. The From domain must be verified. Give html, text or both.
- `elasticemail_add_contacts`: Add or update contacts. Add contacts to the account, or update them when the email already exists. Only add people who gave consent to receive your email (terms 2.3).
- `elasticemail_add_contacts_to_list`: Add contacts to a list. Add existing contacts (by email address) to one contact list.
- `elasticemail_remove_contacts_from_list`: Remove contacts from a list. Remove contacts from one contact list. The contacts stay in the account.

### Your UsefulAPI plan (4)

- `elasticemail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `elasticemail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Elastic Email tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `elasticemail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Elastic Email (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `elasticemail_cancel_subscription`: Cancel the paid plan. Cancel every paid Elastic Email subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run elasticemail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Elastic Email in Claude or ChatGPT?

Check sending statistics for a period. Trace one send through its delivery events. Find contacts and check suppressions. Send one transactional email. Organise contacts into lists. Pause a running campaign. See [what you can do](https://usefulapi.io/elastic-email/#uses) for the details.

### Is this an official Elastic Email product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Elastic Email. The server calls the Elastic Email API with your own Elastic Email access, so it sees only the data that your account can see.

### How do I connect Elastic Email to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Elastic Email by UsefulAPI** and the URL `https://elastic-email.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Elastic Email API key**. Then turn on **Elastic Email by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http elastic-email https://elastic-email.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/elastic-email/#connect).

### How do I connect Elastic Email to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Elastic Email by UsefulAPI** and the URL `https://elastic-email.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Elastic Email API key**. Then install **Elastic Email by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Elastic Email MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Elastic Email API key**. See [Before you connect](https://usefulapi.io/elastic-email/#setup) for where to find it.

### Do I put my Elastic Email key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elastic Email API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Elastic Email credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Elastic Email API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Elastic Email.

### Can the AI change my Elastic Email data?

Yes, if you approve it. 5 of the 21 Elastic Email tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`elasticemail_usage_status` is free). They do not change the limits of the Elastic Email API, which still apply. Each subscription covers this Elastic Email server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `elasticemail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `elasticemail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `elasticemail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Elastic Email tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `elasticemail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Elastic Email MCP server page](https://usefulapi.io/elastic-email/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
