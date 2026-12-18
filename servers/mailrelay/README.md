# Mailrelay MCP server

> Read subscribers, campaign results and automations; add, update and tag subscribers in Mailrelay. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mailrelay).

- Server URL: https://mailrelay.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailrelay/

## Connect Mailrelay to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mailrelay by UsefulAPI, URL https://mailrelay.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mailrelay%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailrelay.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailrelay https://mailrelay.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailrelay@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mailrelay by UsefulAPI' https://mailrelay.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailrelay --url https://mailrelay.usefulapi.io/mcp`, then `codex mcp login mailrelay`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mailrelay by UsefulAPI, URL https://mailrelay.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mailrelay by UsefulAPI, URL https://mailrelay.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailrelay.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailrelay account domain** and **Mailrelay API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account domain is the first part of your Mailrelay address (`https://**yourname**.ipzmarketing.com`). Create the key in Mailrelay under **Settings → API keys**, and give it only the permissions the AI client needs. Mailrelay shows the key only once. Every action done with the key is attributed to its user. Delete the key in Mailrelay to stop access.

## Example requests

- How many subscribers do we have, and how many unsubscribed this month?
- Compare the open and click results of our last five sent campaigns.
- Which automations are switched off right now?
- Add the tag vip to subscriber 4711.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Mailrelay server only.

## Tools (27)

### Read only (19)

- `mailrelay_get_account_package`: Get account package. Get the account plan, its subscriber limit and the current usage (sent emails and subscribers).
- `mailrelay_get_stats`: Get stats summary. Get account totals for a time range of at most 1 calendar month: sent, delivered, bounced, clicks, unique clicks, impressions and unsubscribes.
- `mailrelay_list_subscribers`: List subscribers. List subscribers with optional filters: email or name text, group ids, tag names, unsubscribed, bounced, banned and spam-reported flags, and a created-date range.
- `mailrelay_get_subscriber`: Get a subscriber. Get one subscriber by id: status, email, phones, location, score, bounce and ban flags, and custom fields.
- `mailrelay_get_subscriber_tags`: List a subscriber's tags. List the tags on one subscriber.
- `mailrelay_list_groups`: List groups. List the account's subscriber groups (mailing lists).
- `mailrelay_get_group`: Get a group. Get one group by id.
- `mailrelay_list_segments`: List segments. List the account's segments (saved subscriber filters).
- `mailrelay_list_segment_subscribers`: List a segment's subscribers. List the subscribers that match one segment.
- `mailrelay_list_tags`: List tags. List the account's subscriber tags.
- `mailrelay_list_custom_fields`: List custom fields. List the account's custom subscriber fields and their types.
- `mailrelay_list_campaigns`: List campaigns. List email campaigns with their subject and sender.
- `mailrelay_get_campaign`: Get a campaign. Get one email campaign by id, including its subject, HTML and tracking settings.
- `mailrelay_list_sent_campaigns`: List sent campaigns. List sent campaigns with their status, subject, scheduled\_at, finished\_at and totals. Use this for results.
- `mailrelay_get_sent_campaign`: Get a sent campaign. Get one sent campaign by id with its totals.
- `mailrelay_get_sent_campaign_clicks`: List clicks of a sent campaign. List the link clicks of one sent campaign, with browser, city, country and IP.
- `mailrelay_list_unsubscribe_events`: List unsubscribe events. List unsubscribe events with their source, reason and IP.
- `mailrelay_list_automations`: List automations. List automations (email workflows) with their enabled state.
- `mailrelay_get_automation_stats`: Get automation stats. Get the totals of one automation since it was created: sent, clicks, impressions and unsubscribes. The totals count only the blocks the automation has now.

### Changes data (4)

- `mailrelay_create_subscriber`: Add a subscriber. Add one subscriber with an email and a status, plus optional details and groups. Use active only for a subscriber who already opted in. inactive waits for a confirmation, which this server does not send. Adding can start the account's own automations.
- `mailrelay_update_subscriber`: Update a subscriber. Change the details of one subscriber: name, location, phones, locale and time zone. Only the fields you pass are sent.
- `mailrelay_add_subscriber_tags`: Add tags to a subscriber. Add tags to one subscriber. Tags must already exist in Mailrelay; tags already set stay set. Adding can start the account's own automations.
- `mailrelay_remove_subscriber_tags`: Remove tags from a subscriber. Remove tags from one subscriber. Unknown or unassigned tag names are ignored, and the subscriber stays in Mailrelay. Removing can start the account's own automations.

### Your UsefulAPI plan (4)

- `mailrelay_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailrelay_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Mailrelay tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailrelay_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Mailrelay (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailrelay_cancel_subscription`: Cancel the paid plan. Cancel every paid Mailrelay subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailrelay\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mailrelay in Claude or ChatGPT?

Review the results of sent campaigns. Check account totals and the subscriber limit. Find out who stopped receiving email. Review which automations are switched on. Look up one subscriber and their tags. Add a subscriber and tag them. See [what you can do](https://usefulapi.io/mailrelay/#uses) for the details.

### Is this an official Mailrelay product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mailrelay. The server calls the Mailrelay API with your own Mailrelay access, so it sees only the data that your account can see.

### How do I connect Mailrelay to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mailrelay by UsefulAPI** and the URL `https://mailrelay.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mailrelay account domain** and **Mailrelay API key**. Then turn on **Mailrelay by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailrelay https://mailrelay.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailrelay/#connect).

### How do I connect Mailrelay to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mailrelay by UsefulAPI** and the URL `https://mailrelay.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mailrelay account domain** and **Mailrelay API key**. Then install **Mailrelay by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mailrelay MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mailrelay account domain** and **Mailrelay API key**. See [Before you connect](https://usefulapi.io/mailrelay/#setup) for where to find them.

### Do I put my Mailrelay key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mailrelay account domain** and **Mailrelay API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mailrelay credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mailrelay API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mailrelay.

### Can the AI change my Mailrelay data?

Yes, if you approve it. 4 of the 23 Mailrelay tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailrelay_usage_status` is free). They do not change the limits of the Mailrelay API, which still apply. Each subscription covers this Mailrelay server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailrelay_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailrelay_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailrelay_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mailrelay tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailrelay_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mailrelay MCP server page](https://usefulapi.io/mailrelay/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
