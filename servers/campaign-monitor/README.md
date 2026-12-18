# Campaign Monitor MCP server

> Read clients, lists, subscribers, scheduled campaigns and campaign results in Campaign Monitor. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Campaign Monitor).

- Server URL: https://campaign-monitor.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/campaign-monitor/

## Connect Campaign Monitor to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Campaign Monitor by UsefulAPI, URL https://campaign-monitor.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Campaign%20Monitor%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcampaign-monitor.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http campaign-monitor https://campaign-monitor.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install campaign-monitor@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Campaign Monitor by UsefulAPI' https://campaign-monitor.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add campaign-monitor --url https://campaign-monitor.usefulapi.io/mcp`, then `codex mcp login campaign-monitor`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Campaign Monitor by UsefulAPI, URL https://campaign-monitor.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Campaign Monitor by UsefulAPI, URL https://campaign-monitor.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://campaign-monitor.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Campaign Monitor API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Campaign Monitor → **Account settings → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our lists lost the most subscribers this month?
- How did our last sent campaign perform: opens, clicks and bounces?
- Is jane@example.com subscribed to our newsletter list, and when did she join?
- Show me the scheduled campaigns and drafts for this client.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Campaign Monitor server only.

## Tools (23)

### Read only (18)

- `campaignmonitor_get_clients`: List clients. List the clients (client accounts) the API key can see, with their ClientID and Name. Start here to find a client id.
- `campaignmonitor_get_client_lists`: List subscriber lists. List the subscriber lists of one client, with their ListID, name and unsubscribe settings. Use a ListID with the list and subscriber tools.
- `campaignmonitor_get_templates`: List templates. List the email templates of one client, with their TemplateID, name and preview URLs.
- `campaignmonitor_get_suppression_list`: Get suppression list. List the email addresses that a client has suppressed (blocked from sending), with the date and reason.
- `campaignmonitor_get_list`: Get a list. Get one subscriber list's details: name, unsubscribe page, confirmed opt-in and bounce settings.
- `campaignmonitor_get_list_stats`: Get list statistics. Get the totals for one list: active, unsubscribed, bounced and deleted subscriber counts, and the list's growth figures.
- `campaignmonitor_get_active_subscribers`: List active subscribers. List the active (subscribed) subscribers of one list, page by page, with email, name, joined date and custom fields.
- `campaignmonitor_get_unsubscribed_subscribers`: List unsubscribed subscribers. List the subscribers who unsubscribed from one list, with the date they left.
- `campaignmonitor_get_bounced_subscribers`: List bounced subscribers. List the subscribers whose address bounced on one list, with the bounce type and date.
- `campaignmonitor_get_subscriber`: Get a subscriber. Get one subscriber on a list by email address: state (active, unsubscribed, bounced), name, custom fields and tags.
- `campaignmonitor_get_sent_campaigns`: List sent campaigns. List the sent campaigns of one client, with CampaignID, subject, sent date and recipient counts. Use a CampaignID with the campaign report tools.
- `campaignmonitor_get_scheduled_campaigns`: List scheduled campaigns. List the campaigns of one client that are scheduled to send, with CampaignID, subject and scheduled date.
- `campaignmonitor_get_draft_campaigns`: List draft campaigns. List the unsent draft campaigns of one client, with CampaignID, name and subject.
- `campaignmonitor_get_campaign_summary`: Get campaign summary. Get the headline results of one sent campaign: recipients, opens, clicks, bounces, unsubscribes, spam complaints and the unique and total counts.
- `campaignmonitor_get_campaign_opens`: List campaign opens. List the subscribers who opened one sent campaign, with the open time and the number of opens.
- `campaignmonitor_get_campaign_clicks`: List campaign clicks. List the link clicks of one sent campaign: subscriber, clicked URL and click time.
- `campaignmonitor_get_campaign_bounces`: List campaign bounces. List the bounced recipients of one sent campaign, with the bounce type and time.
- `campaignmonitor_get_campaign_unsubscribes`: List campaign unsubscribes. List the subscribers who unsubscribed after one sent campaign, with the time they left.

### Changes data (1)

- `campaignmonitor_add_subscriber`: Add or update a subscriber. WRITE: add one subscriber to a list, or overwrite the name, mobile number and custom fields you pass for the subscriber with that email. Ask the user before calling it, and ask for consent\_to\_track: there is no default. Campaign Monitor queues the add, so a new subscriber can take a short time to appear. It may send the list's welcome or confirmation email. A retry with the same email usually updates the same subscriber, but can repeat its webhooks or emails, and an unconfirmed double opt-in address can return an error. Resubscribe true re-adds an unsubscribed, suppressed or inactive subscriber and can send the list's emails again.

### Your UsefulAPI plan (4)

- `campaignmonitor_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `campaignmonitor_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Campaign Monitor tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `campaignmonitor_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Campaign Monitor (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `campaignmonitor_cancel_subscription`: Cancel the paid plan. Cancel every paid Campaign Monitor subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run campaignmonitor\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Campaign Monitor in Claude or ChatGPT?

Track the growth and churn of one list. Report on a sent campaign. Check the state of one subscriber. Review the suppressed addresses. Check scheduled sends and drafts. Find the bounced subscribers of a list. See [what you can do](https://usefulapi.io/campaign-monitor/#uses) for the details.

### Is this an official Campaign Monitor product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Campaign Monitor. The server calls the Campaign Monitor API with your own Campaign Monitor access, so it sees only the data that your account can see.

### How do I connect Campaign Monitor to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Campaign Monitor by UsefulAPI** and the URL `https://campaign-monitor.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Campaign Monitor API key**. Then turn on **Campaign Monitor by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http campaign-monitor https://campaign-monitor.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/campaign-monitor/#connect).

### How do I connect Campaign Monitor to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Campaign Monitor by UsefulAPI** and the URL `https://campaign-monitor.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Campaign Monitor API key**. Then install **Campaign Monitor by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Campaign Monitor MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Campaign Monitor API key**. See [Before you connect](https://usefulapi.io/campaign-monitor/#setup) for where to find it.

### Do I put my Campaign Monitor key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Campaign Monitor API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Campaign Monitor credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Campaign Monitor API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Campaign Monitor.

### Can the AI change my Campaign Monitor data?

Yes, if you approve it. 1 of the 19 Campaign Monitor tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`campaignmonitor_usage_status` is free). They do not change the limits of the Campaign Monitor API, which still apply. Each subscription covers this Campaign Monitor server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `campaignmonitor_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `campaignmonitor_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `campaignmonitor_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Campaign Monitor tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `campaignmonitor_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Campaign Monitor MCP server page](https://usefulapi.io/campaign-monitor/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
