# Mail Blaze MCP server

> Manage Mail Blaze lists, subscribers, templates, campaigns and reports; send transactional email. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Mail Blaze).

- Server URL: https://mailblaze.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/mailblaze/

## Connect Mail Blaze to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Mail Blaze by UsefulAPI, URL https://mailblaze.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Mail%20Blaze%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmailblaze.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http mailblaze https://mailblaze.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install mailblaze@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Mail Blaze by UsefulAPI' https://mailblaze.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add mailblaze --url https://mailblaze.usefulapi.io/mcp`, then `codex mcp login mailblaze`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Mail Blaze by UsefulAPI, URL https://mailblaze.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Mail Blaze by UsefulAPI, URL https://mailblaze.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://mailblaze.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mail Blaze API public key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Mail Blaze → your **Profile menu → API Keys**: create a key and copy the **Public key**. The key acts with full access to your account; you can revoke it there at any time. Your key is used only to call the Mail Blaze API on your behalf; it is never shown to anyone.

## Example requests

- How many subscribers are on each of my mailing lists?
- Show the open and click rates of my last five campaigns.
- Add jane@example.com to my newsletter list as Jane Smith.
- Is anna@example.com subscribed, and what did she open recently?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Mail Blaze server only.

## Tools (30)

### Read only (18)

- `mailblaze_list_lists`: List mailing lists. List the account's mailing lists (name, uid, subscriber counts, defaults). Use the list uid in the other tools. Paged: page + per\_page.
- `mailblaze_get_list`: Get a mailing list. Get one mailing list by its uid: general settings, default sender, company details and counts.
- `mailblaze_list_list_fields`: List a list's custom fields. List the fields of a mailing list (label, tag, type, required). The tags (EMAIL, FNAME, LNAME, custom ones) are the keys used when adding or updating subscribers.
- `mailblaze_list_segments`: List a list's segments. List the segments defined on a mailing list (uid, name). A segment uid can be used when creating a campaign.
- `mailblaze_list_subscribers`: List subscribers. List the subscribers of a mailing list (sets of 10 per page; use page to go on). Contains personal data (emails, names).
- `mailblaze_get_subscriber`: Get a subscriber. Get one subscriber of a list by subscriber uid (status, fields, dates).
- `mailblaze_find_subscriber_by_email`: Find a subscriber by email. Look up a subscriber in one list by email address. Returns the subscriber (with its uid) or a not-found error.
- `mailblaze_list_templates`: List email templates. List the account's email templates (uid, name). A template uid is needed to create a campaign.
- `mailblaze_get_template`: Get an email template. Get one email template by uid (name and content).
- `mailblaze_list_campaigns`: List campaigns. List the account's email campaigns (uid, name, status, dates). Use the campaign uid for details and reports.
- `mailblaze_get_campaign`: Get a campaign. Get one campaign by uid: sender, subject, list, template, status and schedule.
- `mailblaze_get_campaign_summaries`: Get campaign report summaries. Bulk report summary (sent, opens, clicks, bounces, unsubscribes) for up to 50 campaigns in one call. Read-only (it is a POST in the API only because of the id list).
- `mailblaze_get_campaign_inbox_breakdown`: Get a campaign's inbox breakdown. Inbox-provider breakdown (e.g. Gmail, Outlook, Yahoo) of a campaign's delivery.
- `mailblaze_list_campaign_events`: List a campaign's opens, clicks, bounces or unsubscribes. List the individual events of a campaign by kind: opens, clicks, bounces or unsubscribes. Cursor-paged: pass the reply's next\_cursor back until it is null. For very large campaigns Mail Blaze answers 202 with a job\_id; check it with mailblaze\_get\_report\_job.
- `mailblaze_get_subscriber_activity`: Get a subscriber's activity. Email activity (sends, opens, clicks, bounces) of one subscriber by email address, optionally limited to one list. Cursor-paged.
- `mailblaze_get_report_job`: Get a report job's status. Status (and result when finished) of an asynchronous report job, as returned in a 202 reply with a job\_id.
- `mailblaze_list_transactional_emails`: List transactional emails. List the transactional emails sent through the account (uid, recipient, subject, status). Paged.
- `mailblaze_get_transactional_email`: Get a transactional email. Get one transactional email by uid: recipient, subject, status and timestamps.

### Changes data (8)

- `mailblaze_add_subscriber`: Add a subscriber. WRITE, MAY SEND A CONFIRMATION EMAIL: add one subscriber to a mailing list. Depending on the list's settings Mail Blaze may send the person a confirmation (double opt-in) email. Only add people who agreed to receive your email. An email that is already on the list answers with a conflict error.
- `mailblaze_add_subscribers_bulk`: Add or update subscribers in bulk. WRITE, MAY SEND CONFIRMATION EMAILS: add up to 100 subscribers to a mailing list in one request; an email already on the list is updated instead. Depending on the list's settings Mail Blaze may send confirmation emails. Only add people who agreed to receive your email.
- `mailblaze_update_subscriber`: Update a subscriber. WRITE: update a subscriber's name or custom fields. Pass the subscriber's current email (Mail Blaze requires it) plus only the values to change. Does not change subscription status.
- `mailblaze_unsubscribe_subscriber`: Unsubscribe a subscriber. WRITE: set a subscriber's status to unsubscribed so they receive no more campaigns from this list. By default Mail Blaze also adds the address to the account's local blacklist. Do this only when the person asked to stop (or a data-protection request requires it). The subscriber record is kept.
- `mailblaze_resubscribe_subscriber`: Resubscribe a subscriber. WRITE: set a previously unsubscribed subscriber back to subscribed so campaigns reach them again. Only do this when the person asked to be re-added (consent).
- `mailblaze_create_template`: Create an email template. WRITE: create an email template from HTML (the tool base64-encodes it). Mail Blaze requires the HTML to contain an unsubscribe link. Sends nothing.
- `mailblaze_create_campaign`: Create and schedule a campaign. WRITE, SENDS EMAIL TO PEOPLE: create a campaign for a mailing list (or one of its segments) from an existing template and schedule it for send\_at. Once it goes out it reaches every subscriber of the list or segment, may use sending credit and cannot be recalled. Confirm the list, segment, subject, template and send time with the user before calling. Needs a template uid (mailblaze\_list\_templates) and a list uid (mailblaze\_list\_lists).
- `mailblaze_send_transactional_email`: Send a transactional email. WRITE, SENDS ONE EMAIL NOW: send a single one-to-one email to one recipient through Mail Blaze. It leaves immediately, uses sending credit and cannot be recalled. Give either html (the body) or template\_id (a transactional template, with merge\_tags covering every tag in it), not both. Confirm the recipient and content with the user before calling. Not for bulk or marketing mail; use a campaign for that.

### Your UsefulAPI plan (4)

- `mailblaze_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `mailblaze_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the MailBlaze tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `mailblaze_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for MailBlaze (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `mailblaze_cancel_subscription`: Cancel the paid plan. Cancel every paid MailBlaze subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run mailblaze\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Mail Blaze in Claude or ChatGPT?

Count subscribers on each mailing list. Compare opens, clicks and bounces of campaigns. Check if an address is subscribed and what it opened. Add subscribers or update their details. Unsubscribe or resubscribe a person. Schedule a campaign or send a transactional email. See [what you can do](https://usefulapi.io/mailblaze/#uses) for the details.

### Is this an official Mail Blaze product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Mail Blaze. The server calls the Mail Blaze API with your own Mail Blaze access, so it sees only the data that your account can see.

### How do I connect Mail Blaze to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Mail Blaze by UsefulAPI** and the URL `https://mailblaze.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Mail Blaze API public key**. Then turn on **Mail Blaze by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http mailblaze https://mailblaze.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/mailblaze/#connect).

### How do I connect Mail Blaze to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Mail Blaze by UsefulAPI** and the URL `https://mailblaze.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Mail Blaze API public key**. Then install **Mail Blaze by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Mail Blaze MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Mail Blaze API public key**. See [Before you connect](https://usefulapi.io/mailblaze/#setup) for where to find it.

### Do I put my Mail Blaze key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Mail Blaze API public key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Mail Blaze credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Mail Blaze API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Mail Blaze.

### Can the AI change my Mail Blaze data?

Yes, if you approve it. 8 of the 26 Mail Blaze tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`mailblaze_usage_status` is free). They do not change the limits of the Mail Blaze API, which still apply. Each subscription covers this Mail Blaze server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `mailblaze_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `mailblaze_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `mailblaze_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Mail Blaze tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `mailblaze_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Mail Blaze MCP server page](https://usefulapi.io/mailblaze/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
