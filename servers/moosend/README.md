# Moosend MCP server

> Inspect Moosend lists, subscribers, segments and campaign stats, and add or unsubscribe subscribers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Moosend).

- Server URL: https://moosend.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/moosend/

## Connect Moosend to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Moosend by UsefulAPI, URL https://moosend.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Moosend%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmoosend.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http moosend https://moosend.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install moosend@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Moosend by UsefulAPI' https://moosend.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add moosend --url https://moosend.usefulapi.io/mcp`, then `codex mcp login moosend`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Moosend by UsefulAPI, URL https://moosend.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Moosend by UsefulAPI, URL https://moosend.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://moosend.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Moosend API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Moosend → **More → Settings → API key**. API access requires a paid plan (or the free trial), and the key can reach what its user's role allows. Your key is used only to call the Moosend API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How did my last email campaign do on opens and clicks?
- How many active subscribers are on each of my mailing lists?
- Which links got the most clicks in my latest campaign?
- Add jane@example.com as a subscriber to my newsletter list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Moosend server only.

## Tools (24)

### Read only (15)

- `moosend_list_mailing_lists`: List mailing lists. List the active email (mailing) lists in the account with member counts (active, bounced, removed, unsubscribed), custom field definitions and preferences, plus paging info. A cheap way to confirm the API key works and to find list IDs.
- `moosend_get_mailing_list`: Get mailing list details. Get one mailing list: name, member counts, status, custom field definitions (id, name, type, required), preferences and the latest import operation.
- `moosend_list_subscribers`: List subscribers in a list. List the subscribers of one mailing list filtered by status (Subscribed, Unsubscribed, Bounced or Removed), with name, email, custom fields, tags, preferences and dates. Paged.
- `moosend_get_subscriber_by_email`: Find subscriber by email. Look up a subscriber in one mailing list by email address: ID, name, status (SubscribeType 1 subscribed, 2 unsubscribed, 3 bounced, 4 removed), custom fields, tags and preferences.
- `moosend_get_subscriber`: Get subscriber by ID. Get one subscriber in a mailing list by subscriber ID.
- `moosend_list_segments`: List segments of a list. List the segments of one mailing list, including their criteria, match type (0 all / 1 any) and a readable description.
- `moosend_get_segment`: Get segment details. Get one segment's details and criteria (not its members).
- `moosend_list_segment_subscribers`: List segment subscribers. List the subscribers that currently match one segment's criteria.
- `moosend_list_campaigns`: List campaigns. List campaigns with status (0 draft, 1 queued, 3 sent, 5 awaiting delivery, 6 sending, ...), delivery/schedule dates, target lists and headline stats (sent, opens, clicks, bounces, unsubscribes, complaints). Paged, up to 1000 per page.
- `moosend_get_campaign`: Get campaign details. Get one campaign's details: subject, sender and reply-to, HTML and plain content, target lists/segments, schedule, status and A/B data. No statistics (use moosend\_get\_campaign\_summary).
- `moosend_get_campaign_summary`: Get campaign summary. Get a sent campaign's results to date: sent, total/unique opens, total/unique link clicks, bounces, complaints, forwards and unsubscribes.
- `moosend_get_campaign_activity`: Get campaign recipient activity. Per-recipient activity for a campaign by type: Sent, Opened, LinkClicked, Unsubscribed, Bounced, Complained, or Activity (all). Paged (default 50, max 1000) and filterable by date. NOTE: Moosend rate-limits this endpoint to 2 calls per 60 seconds per API key.
- `moosend_get_campaign_link_activity`: Get campaign link clicks. List every link in a campaign with its total and unique click counts.
- `moosend_get_campaign_activity_by_location`: Get campaign opens by country. A campaign's total and unique opens broken down by country code.
- `moosend_list_senders`: List campaign senders. List the account's campaign senders (name, email, enabled, SPF/DKIM verification). A draft campaign's sender and reply-to must be one of these.

### Changes data (5)

- `moosend_create_mailing_list`: Create a mailing list. WRITE: create a new, empty mailing list. Returns the new list's ID.
- `moosend_add_subscriber`: Add or update a subscriber. WRITE: add one subscriber to a mailing list. If the email already exists in the list, that subscriber is UPDATED instead (and custom fields you omit are cleared). A previously unsubscribed address is re-subscribed. Rate limit 10 calls / 10 s. Moosend: POST /subscribers/{MailingListID}/subscribe.json.
- `moosend_update_subscriber`: Update a subscriber. WRITE: update one subscriber (by ID) in a mailing list — email, name, custom fields, tags, preferences. Include every custom field you want to keep.
- `moosend_unsubscribe_subscriber`: Unsubscribe from a list. WRITE: unsubscribe one email address from one mailing list (not account-wide). Undo by adding the subscriber again with moosend\_add\_subscriber.
- `moosend_create_draft_campaign`: Create a draft campaign. WRITE: create a regular (non-A/B) DRAFT campaign. It is NOT sent — sending stays a human action in Moosend. Give the content as html\_content or a web\_location URL. sender\_email and reply\_to\_email must be senders in the account (see moosend\_list\_senders). Returns the new campaign's ID.

### Your UsefulAPI plan (4)

- `moosend_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `moosend_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Moosend tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `moosend_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Moosend (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `moosend_cancel_subscription`: Cancel the paid plan. Cancel every paid Moosend subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run moosend\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Moosend in Claude or ChatGPT?

Check how a campaign did. Find which links and countries got the most response. Count subscribers per list and find one by email. Read segments and who matches them. Create lists and add, update or unsubscribe subscribers. See [what you can do](https://usefulapi.io/moosend/#uses) for the details.

### Is this an official Moosend product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Moosend. The server calls the Moosend API with your own Moosend access, so it sees only the data that your account can see.

### How do I connect Moosend to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Moosend by UsefulAPI** and the URL `https://moosend.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Moosend API key**. Then turn on **Moosend by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http moosend https://moosend.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/moosend/#connect).

### How do I connect Moosend to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Moosend by UsefulAPI** and the URL `https://moosend.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Moosend API key**. Then install **Moosend by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Moosend MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Moosend API key**. See [Before you connect](https://usefulapi.io/moosend/#setup) for where to find it.

### Do I put my Moosend key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Moosend API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Moosend credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Moosend API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Moosend.

### Can the AI change my Moosend data?

Yes, if you approve it. 5 of the 20 Moosend tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`moosend_usage_status` is free). They do not change the limits of the Moosend API, which still apply. Each subscription covers this Moosend server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `moosend_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `moosend_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `moosend_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Moosend tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `moosend_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Moosend MCP server page](https://usefulapi.io/moosend/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
