# Ecomail MCP server

> Read lists, subscribers and campaign stats; add subscribers and create drafts in Ecomail. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Ecomail).

- Server URL: https://ecomail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/ecomail/

## Connect Ecomail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Ecomail by UsefulAPI, URL https://ecomail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ecomail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fecomail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http ecomail https://ecomail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install ecomail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Ecomail by UsefulAPI' https://ecomail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add ecomail --url https://ecomail.usefulapi.io/mcp`, then `codex mcp login ecomail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Ecomail by UsefulAPI, URL https://ecomail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Ecomail by UsefulAPI, URL https://ecomail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://ecomail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ecomail API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Ecomail → **Manage your account → For developers → Copy API Key**. The key is used only to call the Ecomail API on your behalf and to derive a private account id. Let only the people you authorise use this connection: the API gives access to your contacts.

## Example requests

- Which of our lists has the most subscribers, and how many unsubscribed this month?
- Show the stats of our last campaign: opens, clicks and unsubscribes.
- Add jane@example.com to our newsletter list and skip the double opt-in email.
- Create a draft campaign for the spring sale in the newsletter list. Do not send it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Ecomail server only.

## Tools (28)

### Read only (19)

- `ecomail_list_lists`: List subscriber lists. List all subscriber lists in the account with their ids and names. Good first call.
- `ecomail_get_list`: Get a list. Show one list with its custom fields, groups, segments and subscriber counts.
- `ecomail_get_segments`: Get list segments. List the segments defined on one list.
- `ecomail_list_subscribers`: List subscribers in a list. Page through the subscribers of one list. status filters: subscribed (default), unsubscribed, not\_confirmed, bounced, complained.
- `ecomail_get_list_subscriber`: Get a subscriber in a list. Get one subscriber from one list by email address.
- `ecomail_get_subscriber`: Get a subscriber across the account. Get one subscriber by email across all lists in the account.
- `ecomail_find_contact`: Find a contact by email. Search the account for a contact with an exact email address. Ecomail API: POST /search (read only).
- `ecomail_get_subscriber_events`: Get a subscriber's events. List the tracked events (website activity and custom events) of one subscriber.
- `ecomail_list_campaigns`: List campaigns. List campaigns with optional filters: title, subject, status, id, updated date and date range.
- `ecomail_get_campaign`: Get a campaign. Show one campaign: its settings and archive URL. For a sent campaign, the response also includes its statistics.
- `ecomail_get_campaign_stats`: Get campaign stats. Get aggregate stats (opens, clicks, bounces, unsubscribes) of one campaign for an optional date range.
- `ecomail_list_automations`: List automations. List all automations (pipelines) in the account.
- `ecomail_get_automation_stats`: Get automation stats. Get aggregate stats of one automation for an optional date range.
- `ecomail_list_templates`: List templates. List the email templates in the account.
- `ecomail_get_template`: Get a template. Get one email template with its HTML.
- `ecomail_list_domains`: List sending domains. List the sending domains of the account.
- `ecomail_get_transactional_stats`: Get transactional email stats. Get stats of transactional emails for the last six months.
- `ecomail_list_transactions`: List e-commerce transactions. List e-commerce transactions (orders tracked with the Ecomail tracker), with optional shop, email and date filters.
- `ecomail_get_webhook_url`: Get the campaign stats webhook. Get the webhook URL that receives campaign stats, if one is set.

### Changes data (5)

- `ecomail_subscribe_contact`: Add or update a subscriber in a list. Add a subscriber to a list. Unless skip\_confirmation is true, Ecomail sends a double opt-in email. trigger\_notification sends the list's new-subscriber notice. trigger\_autoresponders starts the automations that match a new subscriber. To restore an unsubscribed contact, set resubscribe true with subscriber\_data.status 1 or no status; another status is rejected. Use ecomail\_unsubscribe\_contact to unsubscribe.
- `ecomail_update_subscriber`: Update a subscriber's profile in a list. Change the profile fields of a subscriber in one list. The email identifies the subscriber. This tool does not change subscription status: use ecomail\_unsubscribe\_contact to unsubscribe, or ecomail\_subscribe\_contact with resubscribe true to restore.
- `ecomail_unsubscribe_contact`: Unsubscribe a subscriber from a list. Unsubscribe one email address from one list. The subscriber keeps the record with status unsubscribed.
- `ecomail_create_draft_campaign`: Create a draft campaign. Create a campaign as a draft. This does not send it: sending is not offered by this server. recepient\_lists takes list ids or a segment object. smart\_delivery sets the sending policy.
- `ecomail_track_event`: Track a subscriber event. Record a custom event for an existing subscriber (for example a product view). The subscriber must already exist. Limits: category, action and label 255 bytes; property 300 bytes; value 20,000 characters.

### Your UsefulAPI plan (4)

- `ecomail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `ecomail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Ecomail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `ecomail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Ecomail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `ecomail_cancel_subscription`: Cancel the paid plan. Cancel every paid Ecomail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run ecomail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Ecomail in Claude or ChatGPT?

Compare the results of recent campaigns. Check the size of each subscriber list. Look up a contact and its activity. Review the automations and their results. Add a subscriber without a double opt-in email. Create a draft campaign for a list. See [what you can do](https://usefulapi.io/ecomail/#uses) for the details.

### Is this an official Ecomail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Ecomail. The server calls the Ecomail API with your own Ecomail access, so it sees only the data that your account can see.

### How do I connect Ecomail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Ecomail by UsefulAPI** and the URL `https://ecomail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Ecomail API key**. Then turn on **Ecomail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http ecomail https://ecomail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/ecomail/#connect).

### How do I connect Ecomail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Ecomail by UsefulAPI** and the URL `https://ecomail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Ecomail API key**. Then install **Ecomail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Ecomail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Ecomail API key**. See [Before you connect](https://usefulapi.io/ecomail/#setup) for where to find it.

### Do I put my Ecomail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Ecomail API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Ecomail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Ecomail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Ecomail.

### Can the AI change my Ecomail data?

Yes, if you approve it. 5 of the 24 Ecomail tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`ecomail_usage_status` is free). They do not change the limits of the Ecomail API, which still apply. Each subscription covers this Ecomail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `ecomail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `ecomail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `ecomail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Ecomail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `ecomail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Ecomail MCP server page](https://usefulapi.io/ecomail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
