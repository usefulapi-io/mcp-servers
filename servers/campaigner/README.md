# Campaigner MCP server

> Read lists, subscribers, campaigns and suppressions; add or remove list emails in Campaigner. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Campaigner).

- Server URL: https://campaigner.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/campaigner/

## Connect Campaigner to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Campaigner by UsefulAPI, URL https://campaigner.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Campaigner%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcampaigner.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http campaigner https://campaigner.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install campaigner@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Campaigner by UsefulAPI' https://campaigner.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add campaigner --url https://campaigner.usefulapi.io/mcp`, then `codex mcp login campaigner`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Campaigner by UsefulAPI, URL https://campaigner.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Campaigner by UsefulAPI, URL https://campaigner.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://campaigner.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Campaigner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in your Campaigner account under **API settings**. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our contact lists have the most active members?
- Show me the campaigns sent last month and their open and click activity.
- Is this email address on a suppression list or a bounce list?
- Add these 20 new sign-ups to our newsletter list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Campaigner server only.

## Tools (29)

### Read only (23)

- `campaigner_get_account`: Get account and key permissions. Return the Campaigner account name and the permissions this API key has (for example Campaigns\_GetStats, Emails\_Get). Use it first to see what the key can read.
- `campaigner_get_database_columns`: List subscriber database columns. List the custom subscriber fields (columns) defined in the account database. Use it before filtering subscribers by a field.
- `campaigner_get_database_column`: Get a subscriber database column. Return the details of one custom subscriber field by name.
- `campaigner_list_lists`: List contact lists. List all contact lists with their names, descriptions and active member counts.
- `campaigner_get_list`: Get a contact list. Return the details of one contact list.
- `campaigner_list_list_members`: List members of a contact list. Page through the subscribers of one contact list. Campaigner API: GET /Lists/{listID}/Members (PageSize, PageNumber, Since).
- `campaigner_list_campaigns`: List campaigns by status. List email campaigns in one status: active, sent, drafts, all, sending or scheduled.
- `campaigner_get_campaign`: Get a campaign. Return the details of one campaign.
- `campaigner_list_campaign_links`: List campaign links. List the tracked links in one campaign.
- `campaigner_list_campaign_activity`: List campaign activity. Page through one campaign's recipients, opens, clicks, removes, complaints, soft or hard bounces. Campaigner API: GET /Campaigns/{campaignID}/\<activity\> (PageSize, PageNumber, Since).
- `campaigner_list_publications`: List publications. List the publications (subscription newsletters) in the account.
- `campaigner_get_publication`: Get a publication. Return the details of one publication.
- `campaigner_list_publication_members`: List publication subscribers. Page through the subscribers of one publication. Campaigner API: GET /Publications/{publicationID}/Members (PageSize, PageNumber, Since).
- `campaigner_list_sources`: List sign-up sources. List the sources (where subscribers joined) in the account.
- `campaigner_list_subscribers`: List subscribers. Page through the subscribers in the account, optionally since a date. Campaigner API: GET /Subscribers (PageSize, PageNumber, Since).
- `campaigner_get_subscriber`: Get a subscriber. Return one subscriber's record and status by email address.
- `campaigner_get_subscriber_properties`: Get subscriber fields. Return one subscriber's custom field values, lists and publications by email.
- `campaigner_get_subscriber_history`: Get subscriber history. Return one subscriber's action history (subscribed, opened, clicked, workflow steps) by email.
- `campaigner_list_bounces`: List bounces. Page through bounced addresses: all, hard or soft bounces. Campaigner API: GET /Bounces, /Bounces/Hard, /Bounces/Soft (PageSize, PageNumber, Since).
- `campaigner_list_suppression_lists`: List suppression lists. List the suppression lists (addresses and domains never to email).
- `campaigner_list_suppression_emails`: List suppressed addresses. Page through the addresses in one suppression list.
- `campaigner_list_workflows`: List workflows. List the automation workflows in the account.
- `campaigner_get_workflow_stats`: Get workflow stats. Return the statistics of one workflow.

### Changes data (2)

- `campaigner_add_emails_to_list`: Add subscribers to a list. WRITE: add up to 100 email addresses to one contact list. Changes the customer's own list. Use it only for contacts who gave consent to email. Campaigner API: POST /Lists/{listID}/AddEmails. HTTP 400 can mean some addresses failed: read the Failures list.
- `campaigner_remove_emails_from_list`: Remove subscribers from a list. WRITE: remove up to 100 email addresses from one contact list. The contacts stop receiving that list's mail.

### Your UsefulAPI plan (4)

- `campaigner_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `campaigner_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Campaigner tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `campaigner_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Campaigner (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `campaigner_cancel_subscription`: Cancel the paid plan. Cancel every paid Campaigner subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run campaigner\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Campaigner in Claude or ChatGPT?

Report how a sent campaign performed. Check whether an address is suppressed or bounced. Compare contact list sizes and sign-up sources. Review a subscriber's fields and history. Add consenting sign-ups to a contact list. Remove contacts from a contact list. See [what you can do](https://usefulapi.io/campaigner/#uses) for the details.

### Is this an official Campaigner product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Campaigner. The server calls the Campaigner API with your own Campaigner access, so it sees only the data that your account can see.

### How do I connect Campaigner to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Campaigner by UsefulAPI** and the URL `https://campaigner.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Campaigner API key**. Then turn on **Campaigner by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http campaigner https://campaigner.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/campaigner/#connect).

### How do I connect Campaigner to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Campaigner by UsefulAPI** and the URL `https://campaigner.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Campaigner API key**. Then install **Campaigner by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Campaigner MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Campaigner API key**. See [Before you connect](https://usefulapi.io/campaigner/#setup) for where to find it.

### Do I put my Campaigner key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Campaigner API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Campaigner credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Campaigner API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Campaigner.

### Can the AI change my Campaigner data?

Yes, if you approve it. 2 of the 25 Campaigner tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`campaigner_usage_status` is free). They do not change the limits of the Campaigner API, which still apply. Each subscription covers this Campaigner server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `campaigner_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `campaigner_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `campaigner_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Campaigner tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `campaigner_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Campaigner MCP server page](https://usefulapi.io/campaigner/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
