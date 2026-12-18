# Sender.net MCP server

> Manage subscribers and groups, read campaign stats and create draft campaigns in Sender.net. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Sender.net).

- Server URL: https://sender-net.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sender-net/

## Connect Sender.net to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Sender.net by UsefulAPI, URL https://sender-net.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sender.net%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsender-net.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sender-net https://sender-net.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sender-net@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Sender.net by UsefulAPI' https://sender-net.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sender-net --url https://sender-net.usefulapi.io/mcp`, then `codex mcp login sender-net`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Sender.net by UsefulAPI, URL https://sender-net.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Sender.net by UsefulAPI, URL https://sender-net.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sender-net.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sender API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Sender → **Account settings** → auth tokens. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many subscribers are in our 'Newsletter' group, and how many joined this month?
- Show the open and click counts for our last sent campaign.
- Create a draft campaign with the subject 'Our year-end offer' for the VIP group, so I can review it in Sender.
- Add jane@example.com to the 'Webinar 2026' group without starting any automation.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Sender.net server only.

## Tools (23)

### Read only (12)

- `sendernet_list_subscribers`: List subscribers. List subscribers in the account, one page at a time.
- `sendernet_get_subscriber`: Get a subscriber. Get one subscriber by email address, phone number or subscriber id, with status and group data.
- `sendernet_list_groups`: List groups. List subscriber groups with their ids and subscriber counts.
- `sendernet_get_group`: Get a group. Get one subscriber group by id.
- `sendernet_list_group_subscribers`: List subscribers in a group. List the subscribers of one group.
- `sendernet_list_segments`: List segments. List saved subscriber segments (rule-based audiences).
- `sendernet_get_segment`: Get a segment. Get one segment by id.
- `sendernet_list_segment_subscribers`: List subscribers in a segment. List the subscribers that match one segment.
- `sendernet_list_campaigns`: List campaigns. List campaigns, optionally filtered by one status (DRAFT, SCHEDULED, SENDING or SENT).
- `sendernet_get_campaign`: Get a campaign. Get one campaign by id, with its subject, sender and status.
- `sendernet_get_campaign_stats`: Get campaign statistics. Get one campaign's sent emails, opens, clicks or unsubscribes.
- `sendernet_list_fields`: List custom fields. List the custom subscriber fields of the account, with their names.

### Changes data (7)

- `sendernet_add_subscriber`: Add a subscriber. Create a subscriber with an email, optional names, groups, custom fields and phone. Does not send email unless trigger\_automation is true.
- `sendernet_update_subscriber`: Update a subscriber. Change a subscriber's names, groups, custom fields, phone or status (ACTIVE, UNSUBSCRIBED, BOUNCED, SPAM\_REPORTED). Overwrites the fields you pass.
- `sendernet_add_subscribers_to_group`: Add subscribers to a group. Add existing subscribers, by email address, to one group. Does not send email unless trigger\_automation is true.
- `sendernet_remove_subscribers_from_group`: Remove subscribers from a group. Remove subscribers, by email address, from one group. The subscribers stay in the account.
- `sendernet_create_group`: Create a group. Create an empty subscriber group with a name.
- `sendernet_rename_group`: Rename a group. Change the name of one group.
- `sendernet_create_campaign`: Create a draft campaign. Create a DRAFT email campaign with a subject, sender name, reply-to address, HTML or text content and target groups. It is not sent: a person must send it in Sender.

### Your UsefulAPI plan (4)

- `sendernet_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendernet_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Sender.net tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendernet_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Sender.net (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendernet_cancel_subscription`: Cancel the paid plan. Cancel every paid Sender.net subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendernet\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Sender.net in Claude or ChatGPT?

Count the subscribers in a group. Check the results of a sent campaign. Look up one subscriber. Add subscribers to a group without automations. Prepare a draft campaign for review. See [what you can do](https://usefulapi.io/sender-net/#uses) for the details.

### Is this an official Sender.net product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Sender.net. The server calls the Sender.net API with your own Sender.net access, so it sees only the data that your account can see.

### How do I connect Sender.net to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Sender.net by UsefulAPI** and the URL `https://sender-net.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Sender API token**. Then turn on **Sender.net by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sender-net https://sender-net.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sender-net/#connect).

### How do I connect Sender.net to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Sender.net by UsefulAPI** and the URL `https://sender-net.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Sender API token**. Then install **Sender.net by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Sender.net MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Sender API token**. See [Before you connect](https://usefulapi.io/sender-net/#setup) for where to find it.

### Do I put my Sender.net key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Sender API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Sender.net credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Sender.net API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Sender.net.

### Can the AI change my Sender.net data?

Yes, if you approve it. 7 of the 19 Sender.net tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendernet_usage_status` is free). They do not change the limits of the Sender.net API, which still apply. Each subscription covers this Sender.net server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendernet_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendernet_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendernet_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Sender.net tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendernet_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Sender.net MCP server page](https://usefulapi.io/sender-net/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
