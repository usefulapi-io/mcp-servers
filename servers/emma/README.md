# Emma MCP server

> Read audiences, groups, mailings and campaign results without sending email or changing contacts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Emma).

- Server URL: https://emma.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/emma/

## Connect Emma to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Emma by UsefulAPI, URL https://emma.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Emma%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Femma.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http emma https://emma.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install emma@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Emma by UsefulAPI' https://emma.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add emma --url https://emma.usefulapi.io/mcp`, then `codex mcp login emma`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Emma by UsefulAPI, URL https://emma.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Emma by UsefulAPI, URL https://emma.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://emma.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Emma account id**, **Public API key** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Emma open **Account settings → API Key** and click **Generate API Key**: that page shows the account id, public key and private key (agency accounts: Menu → Accounts → the account's settings → API key, and use that sub-account's own id). See the [Emma API documentation](https://api.myemma.com/). Your keys are used only to call the Emma API on your behalf; they are never shown to anyone.

## Example requests

- Show me my Emma groups and how many active members each has.
- How did last month's mailings perform? Opens, clicks and opt-outs.
- Is jane@example.com in my audience? Which groups is she in?
- Show the links with the most clicks in my latest mailing.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per connected account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per connected account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per connected account, 1,000,000 tool calls / month

Each paid plan covers this Emma server only.

## Tools (23)

### Read only (19)

- `emma_list_groups`: List groups. List the member groups (audience lists) of the Emma account with their active, opted-out and error member counts. Defaults to normal groups; group\_types can add test and hidden groups.
- `emma_get_group`: Get a group. Get one member group with its member counts (active, opted-out, error).
- `emma_list_group_members`: List group members. List the members of one group (email, status, custom fields). Paged: use next\_start for more.
- `emma_list_members`: List members. List the members (contacts) of the whole audience: id, email, status (a active, o opted out, e error), custom fields, bounce count. Paged: use next\_start for more. With count\_only the reply is just the number of members.
- `emma_get_member`: Get a member. Get one member by id, with all custom fields, status, SMS status and bounce count.
- `emma_find_member_by_email`: Find a member by email. Find one member by email address, with all custom fields and status. A 404 means the address is not in the audience.
- `emma_get_member_groups`: Get a member's groups. List the groups one member belongs to.
- `emma_get_member_mailings`: Get a member's mailing history. The mailing history of one member: which mailings they were sent and what they did with them.
- `emma_list_fields`: List member fields. List the custom member fields of the account (shortcut names, display names, types).
- `emma_get_import`: Get an import. Status and results of one bulk member import (by import id), or, without an id, the list of all imports of the account.
- `emma_list_mailings`: List mailings. List mailings (campaigns): id, name, subject, sender, status (p pending, a paused, i injecting, s sending, x canceled, c complete, w waiting, u unapproved, f failed), type, recipient count, scheduled time. Defaults to standard and test mailings in all statuses, newest first. Paged: use next\_start.
- `emma_get_mailing`: Get a mailing. Get one mailing in full: content (HTML and plain text), recipients (groups, searches, segments), links, schedule, status.
- `emma_list_mailing_members`: List a mailing's members. List the individual members a mailing was sent to (not groups or searches). Paged: use next\_start.
- `emma_get_response_summary`: Account response summary. Month-by-month response statistics for the whole account: mailings, sent, delivered, bounced, opened, clicked, forwarded, opt-outs, sign-ups (test mailings excluded).
- `emma_get_mailing_response`: Get a mailing's response. Response summary of one mailing: recipients, sent, delivered, bounced, opened, clicked (unique and total), forwarded, opt-outs, sign-ups.
- `emma_list_mailing_links`: List a mailing's link clicks. The links of one mailing with their unique and total clicks.
- `emma_list_mailing_activity`: List mailing activity. Who did what with one mailing: members it was sent to (sends), still in the queue (in\_progress), delivered or bounced (deliveries), opened (opens), clicked (clicks), forwarded, opted out (optouts) or signed up (signups). Each row has the member's email and timestamp. Paged: use next\_start.
- `emma_list_searches`: List saved searches. List the saved searches (dynamic segments) of the account, with their criteria.
- `emma_get_search_members`: List a search's members. The members that currently match a saved search. Paged: use next\_start.

### Your UsefulAPI plan (4)

- `emma_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `emma_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Emma tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `emma_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Emma (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `emma_cancel_subscription`: Cancel the paid plan. Cancel every paid Emma subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run emma\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Emma in Claude or ChatGPT?

Review audience groups and membership. Compare email campaign results. Inspect link clicks and recipient activity. See [what you can do](https://usefulapi.io/emma/#uses) for the details.

### Is this an official Emma product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Emma. The server calls the Emma API with your own Emma access, so it sees only the data that your account can see.

### How do I connect Emma to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Emma by UsefulAPI** and the URL `https://emma.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Emma account id**, **Public API key** and **Private API key**. Then turn on **Emma by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http emma https://emma.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/emma/#connect).

### How do I connect Emma to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Emma by UsefulAPI** and the URL `https://emma.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Emma account id**, **Public API key** and **Private API key**. Then install **Emma by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Emma MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Emma account id**, **Public API key** and **Private API key**. See [Before you connect](https://usefulapi.io/emma/#setup) for where to find them.

### Do I put my Emma key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Emma account id**, **Public API key** and **Private API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Emma credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Emma API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Emma.

### Can the AI change my Emma data?

All 19 Emma tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`emma_usage_status` is free). They do not change the limits of the Emma API, which still apply. Each subscription covers this Emma server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `emma_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `emma_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `emma_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Emma tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `emma_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Emma MCP server page](https://usefulapi.io/emma/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
