# Smartlead MCP server

> Read campaigns, leads and analytics; create draft campaigns and pause leads in Smartlead. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Smartlead).

- Server URL: https://smartlead.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartlead/

## Connect Smartlead to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Smartlead by UsefulAPI, URL https://smartlead.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Smartlead%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartlead.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartlead https://smartlead.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartlead@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Smartlead by UsefulAPI' https://smartlead.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartlead --url https://smartlead.usefulapi.io/mcp`, then `codex mcp login smartlead`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Smartlead by UsefulAPI, URL https://smartlead.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Smartlead by UsefulAPI, URL https://smartlead.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartlead.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smartlead API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Smartlead under **Settings → API Keys**. The key is used only to call the Smartlead API for you. The server lets an AI app read campaigns and leads and make the safe changes listed in its tools.

## Example requests

- Which campaigns are running right now, and how many leads does each have?
- Show the overall reply and bounce rates for the last 30 days.
- Find the lead with the address jane@example.com and show her message history in a campaign.
- Create a draft campaign called Spring outreach.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Smartlead server only.

## Tools (24)

### Read only (16)

- `smartlead_check_api_key`: Check API key. Show which Smartlead account and plan the connected API key belongs to.
- `smartlead_list_campaigns`: List campaigns. List one page of email campaigns with their status and schedule. Use offset and limit for more pages. Start here to find a campaign id.
- `smartlead_get_campaign`: Get campaign. Get one campaign by id: status, schedule and settings.
- `smartlead_get_campaign_sequences`: Get campaign sequences. Get the email sequence steps of a campaign: subjects, bodies, delays and A/B variants.
- `smartlead_get_campaign_analytics`: Get campaign analytics. Get the top-level totals of one campaign: sent, opened, clicked, replied, bounced and unsubscribed counts.
- `smartlead_get_campaign_analytics_by_date`: Get campaign analytics by date. Get the day-by-day statistics of one campaign for a date range.
- `smartlead_get_campaign_statistics`: Get campaign statistics. List the per-email send statistics of one campaign: recipient, sequence step, status and sent time. Paged.
- `smartlead_get_overall_analytics`: Get overall analytics. Get the overall performance of the account (or of chosen campaigns) for a date range.
- `smartlead_list_campaign_webhooks`: List campaign webhooks. List the webhooks configured on one campaign: URL, event types and categories.
- `smartlead_list_campaign_leads`: List campaign leads. List the leads of one campaign with their status and category. Paged.
- `smartlead_get_lead`: Get lead. Get one lead by id: contact fields and custom fields.
- `smartlead_get_lead_message_history`: Get lead message history. Get the sent emails and replies of one lead in one campaign, in order.
- `smartlead_list_email_accounts`: List email accounts. List the sending email accounts (mailboxes) of the account with their limits and warmup state. Paged.
- `smartlead_get_email_account`: Get email account. Get one sending email account by id.
- `smartlead_list_campaign_email_accounts`: List campaign email accounts. List the email accounts attached to one campaign.
- `smartlead_list_clients`: List clients. List the client accounts of an agency account (white-label clients).

### Changes data (4)

- `smartlead_create_campaign`: Create campaign (draft). WRITE: create an empty draft campaign with a name. It does not send email. Add sequences, leads and email accounts afterwards in Smartlead.
- `smartlead_set_campaign_status`: Pause or stop campaign. WRITE: pause (PAUSED) or permanently stop (STOPPED) a campaign. Starting a campaign is not offered here because it sends email.
- `smartlead_pause_campaign_lead`: Pause lead in campaign. WRITE: pause the sequence for one lead in one campaign. Other campaigns are not affected.
- `smartlead_unsubscribe_lead_from_campaign`: Unsubscribe lead from campaign. WRITE: mark one lead as unsubscribed in one campaign so no more mail goes to them there.

### Your UsefulAPI plan (4)

- `smartlead_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartlead_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Smartlead tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartlead_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Smartlead (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartlead_cancel_subscription`: Cancel the paid plan. Cancel every paid Smartlead subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartlead\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Smartlead in Claude or ChatGPT?

Check campaign results for a date range. Review one lead and its messages in a campaign. Review the email steps of a campaign. Check daily sending in a date range. Create a draft campaign to fill in later. Pause or stop a campaign, or unsubscribe one lead. See [what you can do](https://usefulapi.io/smartlead/#uses) for the details.

### Is this an official Smartlead product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Smartlead. The server calls the Smartlead API with your own Smartlead access, so it sees only the data that your account can see.

### How do I connect Smartlead to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Smartlead by UsefulAPI** and the URL `https://smartlead.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Smartlead API key**. Then turn on **Smartlead by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartlead https://smartlead.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartlead/#connect).

### How do I connect Smartlead to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Smartlead by UsefulAPI** and the URL `https://smartlead.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Smartlead API key**. Then install **Smartlead by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Smartlead MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Smartlead API key**. See [Before you connect](https://usefulapi.io/smartlead/#setup) for where to find it.

### Do I put my Smartlead key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Smartlead API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Smartlead credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Smartlead API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Smartlead.

### Can the AI change my Smartlead data?

Yes, if you approve it. 4 of the 20 Smartlead tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartlead_usage_status` is free). They do not change the limits of the Smartlead API, which still apply. Each subscription covers this Smartlead server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartlead_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartlead_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartlead_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Smartlead tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartlead_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Smartlead MCP server page](https://usefulapi.io/smartlead/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
