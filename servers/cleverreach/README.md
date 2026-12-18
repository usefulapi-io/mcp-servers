# CleverReach MCP server

> Read groups, receivers, mailings and reports; create groups and blacklist addresses in CleverReach. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CleverReach).

- Server URL: https://cleverreach.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/cleverreach/

## Connect CleverReach to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CleverReach by UsefulAPI, URL https://cleverreach.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CleverReach%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcleverreach.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http cleverreach https://cleverreach.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install cleverreach@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CleverReach by UsefulAPI' https://cleverreach.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add cleverreach --url https://cleverreach.usefulapi.io/mcp`, then `codex mcp login cleverreach`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CleverReach by UsefulAPI, URL https://cleverreach.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CleverReach by UsefulAPI, URL https://cleverreach.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://cleverreach.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your CleverReach account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your recipient groups, receivers (email addresses and attributes), segments, tags, forms, mailings and reports. It can create a recipient group and add an address to your blacklist when you ask it to. It cannot send mailings and cannot add or change recipients. You can disconnect this server from CleverReach at any time.

## Example requests

- Which of my recipient groups have the most active receivers?
- Show the statistics of my newsletter group.
- Which recent mailings had the highest click rate?
- Add this address to the blacklist because it asked not to be contacted.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CleverReach server only.

## Tools (22)

### Read only (16)

- `cleverreach_list_groups`: List recipient groups. List the account's recipient groups (lists) with their names and receiver counts. Good first call to find a group id.
- `cleverreach_get_group`: Get recipient group. Get one recipient group by id: name, notes and settings.
- `cleverreach_get_group_stats`: Get group statistics. Get the subscriber statistics of one recipient group (counts of active, inactive, bounced and similar receivers).
- `cleverreach_list_receivers`: List receivers in a group. List the recipients (receivers) of one group, with their email, active state and attributes when detail is 1. Returns email addresses, which are the account owner's own subscriber data.
- `cleverreach_get_receiver`: Get receiver. Get one receiver of a group by its pool id: email, active state, source and attribute values.
- `cleverreach_list_blacklist`: List blacklisted emails. List the account-wide blacklist: addresses that never receive mail from this account. Optional search by part of an address.
- `cleverreach_list_attributes`: List attributes. List the account-wide receiver attributes (custom data fields such as first name or city).
- `cleverreach_list_group_attributes`: List group attributes. List the attributes that belong to one recipient group.
- `cleverreach_list_filters`: List segments (filters). List the saved segments (filters) of one recipient group.
- `cleverreach_count_segment_receivers`: Count receivers in a segment. Count the receivers that match one saved segment (filter) of a group.
- `cleverreach_list_tags`: List tags. List the receiver tags of the account, optionally for one group.
- `cleverreach_list_forms`: List sign-up forms. List the account's sign-up forms and their status.
- `cleverreach_list_mailings`: List mailings. List the account's mailings (campaigns) with their names, subjects and states. Optionally filter by state.
- `cleverreach_get_mailing`: Get mailing. Get one mailing by id: name, subject, sender, state and target groups.
- `cleverreach_list_reports`: List reports. List the campaign reports (statistics per sent mailing), optionally for one group or date range.
- `cleverreach_get_report`: Get report. Get one campaign report by id: sent, delivered, opened, clicked and bounced figures.

### Changes data (2)

- `cleverreach_create_group`: Create recipient group. Create a new recipient group (list) with a name and optional notes. Creates data in the account; it does not add any recipients.
- `cleverreach_add_blacklist_entry`: Add blacklist entry. Add an email address to the account-wide blacklist, so no mail is sent to it. This blocks mail and never removes data.

### Your UsefulAPI plan (4)

- `cleverreach_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `cleverreach_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CleverReach tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `cleverreach_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CleverReach (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `cleverreach_cancel_subscription`: Cancel the paid plan. Cancel every paid CleverReach subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run cleverreach\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CleverReach in Claude or ChatGPT?

Compare the size of recipient groups. Review how recent mailings performed. Count receivers in a saved segment. Look up one receiver in a group. Blacklist an address that asked not to be contacted. Create a recipient group for a new list. See [what you can do](https://usefulapi.io/cleverreach/#uses) for the details.

### Is this an official CleverReach product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CleverReach. The server calls the CleverReach API with your own CleverReach access, so it sees only the data that your account can see.

### How do I connect CleverReach to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CleverReach by UsefulAPI** and the URL `https://cleverreach.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **CleverReach** login page: sign in and approve the access. Then turn on **CleverReach by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http cleverreach https://cleverreach.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/cleverreach/#connect).

### How do I connect CleverReach to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CleverReach by UsefulAPI** and the URL `https://cleverreach.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **CleverReach** login page: sign in and approve the access. Then install **CleverReach by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CleverReach MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A CleverReach account. You sign in to CleverReach and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your CleverReach account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CleverReach credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CleverReach API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in CleverReach at any time.

### Can the AI change my CleverReach data?

Yes, if you approve it. 2 of the 18 CleverReach tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`cleverreach_usage_status` is free). They do not change the limits of the CleverReach API, which still apply. Each subscription covers this CleverReach server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `cleverreach_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `cleverreach_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `cleverreach_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CleverReach tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `cleverreach_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CleverReach MCP server page](https://usefulapi.io/cleverreach/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
