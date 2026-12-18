# Woodpecker MCP server

> Read campaigns, prospects, replies and reports; pause campaigns and add prospects in Woodpecker. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Woodpecker).

- Server URL: https://woodpecker.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/woodpecker/

## Connect Woodpecker to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Woodpecker by UsefulAPI, URL https://woodpecker.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Woodpecker%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwoodpecker.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http woodpecker https://woodpecker.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install woodpecker@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Woodpecker by UsefulAPI' https://woodpecker.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add woodpecker --url https://woodpecker.usefulapi.io/mcp`, then `codex mcp login woodpecker`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Woodpecker by UsefulAPI, URL https://woodpecker.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Woodpecker by UsefulAPI, URL https://woodpecker.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://woodpecker.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Woodpecker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Woodpecker → **Add-ons → API & Integrations → API keys** (the add-on must be active on your account). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my cold email campaigns are running, and how many replies has each one had?
- Show me everyone who replied as interested in the last week.
- Add these three prospects to my Q1 outreach campaign.
- Pause the campaign that is bouncing the most emails.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Woodpecker server only.

## Tools (21)

### Read only (15)

- `woodpecker_list_campaigns`: List campaigns. List cold email campaigns with their status (RUNNING, DRAFT, EDITED, PAUSED, STOPPED, COMPLETED). Filter by status or ids.
- `woodpecker_get_campaign`: Get a campaign. Get one campaign with its detailed information and statistics (sent, opened, replied, bounced).
- `woodpecker_list_prospects`: List prospects. List prospects across the account with their global status (ACTIVE, BOUNCED, REPLIED, BLACKLIST, INVALID).
- `woodpecker_list_campaign_prospects`: List prospects in a campaign. List the prospects enrolled in one or more campaigns, with their status and replies inside those campaigns.
- `woodpecker_search_prospects`: Search prospects. Find prospects by field, for example email=jane@acme.com or company=Acme. Set campaigns\_details to also get the campaigns each prospect belongs to.
- `woodpecker_get_prospect_responses`: Get a prospect's replies. Get the replies one prospect sent, optionally only for some campaigns.
- `woodpecker_list_inbox_messages`: List inbox messages. List replies in the unified inbox, filterable by campaign, mailbox, prospect status or interest, and read state. Paginated with cursors (max 50 per page).
- `woodpecker_list_mailboxes`: List mailboxes. List the connected sending mailboxes (SMTP and IMAP) with provider, daily limit and sent\_today.
- `woodpecker_get_mailbox`: Get a mailbox. Get one mailbox by id: email, provider, daily limit, sent\_today and sending delay.
- `woodpecker_list_manual_tasks`: List manual tasks. List manual tasks (follow-ups a person should do by hand, such as a call or LinkedIn step).
- `woodpecker_list_users`: List account users. List the users of the Woodpecker account with their role (admin or user).
- `woodpecker_list_blacklisted_domains`: List blacklisted domains. List blacklisted domains (never contacted again). Use domain\_filter to check specific domains; \* is a wildcard.
- `woodpecker_list_blacklisted_emails`: List blacklisted emails. List blacklisted email addresses (never contacted again). Use email\_filter to check specific addresses; \* is a wildcard.
- `woodpecker_request_campaign_report`: Request a campaign report. Start a per-campaign statistics report for a date range of up to 30 days ending today. Returns a hash: pass it to woodpecker\_get\_report.
- `woodpecker_get_report`: Get a report. Fetch a report by the hash from woodpecker\_request\_campaign\_report. The status field says READY when data is complete; call again later if it is not.

### Changes data (2)

- `woodpecker_pause_campaign`: Pause a campaign. Pause a running campaign so no more emails go out until it is run again. Reversible by the user in Woodpecker. Repeating the call on a paused campaign is safe.
- `woodpecker_add_prospects_to_campaign`: Add prospects to a campaign. Add one or more prospects to a campaign's prospect list. A prospect whose account-wide status is not ACTIVE (for example REPLIED or BOUNCED) is not added. The campaign then emails them when it runs.

### Your UsefulAPI plan (4)

- `woodpecker_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `woodpecker_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Woodpecker tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `woodpecker_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Woodpecker (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `woodpecker_cancel_subscription`: Cancel the paid plan. Cancel every paid Woodpecker subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run woodpecker\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Woodpecker in Claude or ChatGPT?

Check which campaigns are running. Read replies in the unified inbox. Find a prospect and its campaigns. Build a statistics report for up to 30 days. Check mailbox limits and blacklists. Pause a campaign or add prospects to it. See [what you can do](https://usefulapi.io/woodpecker/#uses) for the details.

### Is this an official Woodpecker product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Woodpecker. The server calls the Woodpecker API with your own Woodpecker access, so it sees only the data that your account can see.

### How do I connect Woodpecker to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Woodpecker by UsefulAPI** and the URL `https://woodpecker.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Woodpecker API key**. Then turn on **Woodpecker by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http woodpecker https://woodpecker.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/woodpecker/#connect).

### How do I connect Woodpecker to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Woodpecker by UsefulAPI** and the URL `https://woodpecker.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Woodpecker API key**. Then install **Woodpecker by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Woodpecker MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Woodpecker API key**. See [Before you connect](https://usefulapi.io/woodpecker/#setup) for where to find it.

### Do I put my Woodpecker key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Woodpecker API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Woodpecker credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Woodpecker API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Woodpecker.

### Can the AI change my Woodpecker data?

Yes, if you approve it. 2 of the 17 Woodpecker tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`woodpecker_usage_status` is free). They do not change the limits of the Woodpecker API, which still apply. Each subscription covers this Woodpecker server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `woodpecker_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `woodpecker_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `woodpecker_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Woodpecker tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `woodpecker_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Woodpecker MCP server page](https://usefulapi.io/woodpecker/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
