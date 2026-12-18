# Mailcoach MCP server

> Read lists, subscribers, campaigns and sends; draft campaigns and send mail in Mailcoach. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailcoach).

- Server URL: https://mailcoach.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailcoach/

## Connect Mailcoach to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailcoach by UsefulAPI, URL https://mailcoach.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailcoach%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailcoach.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailcoach https://mailcoach.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailcoach@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailcoach by UsefulAPI' https://mailcoach.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailcoach --url https://mailcoach.usefulapi.io/mcp`, then `codex mcp login mailcoach`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailcoach by UsefulAPI, URL https://mailcoach.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailcoach by UsefulAPI, URL https://mailcoach.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailcoach.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailcoach team** and **Mailcoach API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Team: the **yourteam** part of yourteam.mailcoach.app. Token: **account settings → API Tokens** on your team domain (use an **All API endpoints** token). Your token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which email lists do we have, and how many subscribers are on each?
- Show the opens and clicks for our last sent campaign.
- Create a draft campaign for our newsletter list and send a test copy to me.
- Send a transactional welcome email to jane@example.com with the saved welcome template, in fake mode first.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mailcoach server only.

## Tools (24)

### Read only (14)

- `mailcoach_get_user`: Get the token owner. Return the id and email of the user that owns this API token. Good first call to check the connection.
- `mailcoach_list_email_lists`: List email lists. List the email lists (audiences) in the team, with their names and ids.
- `mailcoach_get_email_list`: Get an email list. Get one email list by UUID, including its name and settings.
- `mailcoach_list_subscribers`: List subscribers. List the subscribers of one email list, with their status and tags.
- `mailcoach_get_subscriber`: Get a subscriber. Get one subscriber by UUID, including status, tags and custom fields.
- `mailcoach_list_tags`: List tags of a list. List the tags used on one email list.
- `mailcoach_list_segments`: List segments of a list. List the tag-based segments of one email list.
- `mailcoach_list_campaigns`: List campaigns. List the email campaigns in the team (drafts, scheduled and sent), with status and subject.
- `mailcoach_get_campaign`: Get a campaign. Get one campaign by UUID, including its subject, status, schedule and statistics.
- `mailcoach_get_campaign_activity`: Get campaign activity. List the opens, clicks, bounces or unsubscribes of one sent campaign.
- `mailcoach_list_templates`: List templates. List the saved campaign and email templates (layouts).
- `mailcoach_list_transactional_templates`: List transactional templates. List the saved transactional email templates, by name and UUID.
- `mailcoach_list_sends`: List sends. List individual email sends (one row per recipient and mail), optionally for one subscriber.
- `mailcoach_get_send`: Get a send. Get one send by UUID: recipient, mail, status and timestamps.

### Changes data (6)

- `mailcoach_create_campaign`: Create a campaign draft. Create a campaign DRAFT for one email list. It is not sent. Mailcoach API: POST /api/campaigns (fields: name, email\_list\_uuid, subject, html or template\_uuid).
- `mailcoach_update_campaign`: Update a campaign draft. Change fields of a campaign that is still a draft (name, subject, html).
- `mailcoach_send_campaign_test`: Send a campaign test. Send a test copy of a campaign to the given addresses only. Not a send to the audience.
- `mailcoach_add_subscriber`: Add or update a subscriber. Add one subscriber to an email list, or update the existing one. Supplied tags REPLACE the subscriber's tags. Double opt-in lists send a confirmation mail.
- `mailcoach_update_subscriber`: Update a subscriber. Change the name or email of one subscriber by UUID.
- `mailcoach_send_transactional_email`: Send a transactional email. Send one transactional email to one recipient, with inline HTML or a saved template. Set fake=true to log it without sending.

### Your UsefulAPI plan (4)

- `mailcoach_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailcoach_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailcoach tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailcoach_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailcoach (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailcoach_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailcoach subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailcoach\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailcoach in Claude or ChatGPT?

Review the subscribers of a list. Check opens and clicks of a sent campaign. Trace the sends to one recipient. Draft a campaign and send a test copy. Add or update one subscriber. Send one transactional email. See [what you can do](https://usefulapi.io/mailcoach/#uses) for the details.

### Is this an official Mailcoach product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailcoach. The server calls the Mailcoach API with your own Mailcoach access, so it sees only the data that your account can see.

### How do I connect Mailcoach to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailcoach by UsefulAPI** and the URL `https://mailcoach.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mailcoach team** and **Mailcoach API token**. Then turn on **Mailcoach by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailcoach https://mailcoach.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailcoach/#connect).

### How do I connect Mailcoach to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailcoach by UsefulAPI** and the URL `https://mailcoach.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mailcoach team** and **Mailcoach API token**. Then install **Mailcoach by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailcoach MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mailcoach team** and **Mailcoach API token**. See [Before you connect](https://usefulapi.io/mailcoach/#setup) for where to find them.

### Do I put my Mailcoach key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailcoach team** and **Mailcoach API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailcoach credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailcoach API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailcoach.

### Can the AI change my Mailcoach data?

Yes, if you approve it. 6 of the 20 Mailcoach tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailcoach_usage_status` is free). They do not change the limits of the Mailcoach API, which still apply. Each subscription covers this Mailcoach server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailcoach_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailcoach_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailcoach_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailcoach tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailcoach_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailcoach MCP server page](https://usefulapi.io/mailcoach/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
