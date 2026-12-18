# ManyChat MCP server

> Read subscribers, tags and flows, change tags and fields, and start flows in ManyChat. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ManyChat).

- Server URL: https://manychat.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/manychat/

## Connect ManyChat to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ManyChat by UsefulAPI, URL https://manychat.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ManyChat%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fmanychat.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http manychat https://manychat.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install manychat@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ManyChat by UsefulAPI' https://manychat.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add manychat --url https://manychat.usefulapi.io/mcp`, then `codex mcp login manychat`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ManyChat by UsefulAPI, URL https://manychat.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ManyChat by UsefulAPI, URL https://manychat.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://manychat.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ManyChat Account Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ManyChat → **Settings → API** (Generate your API Key). API access needs a ManyChat plan that includes it. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which tags does our ManyChat page have, and how many subscribers carry the 'vip' tag?
- Find the subscriber named Ana García and show her custom field values.
- Add the 'webinar-2026' tag to subscriber 501.
- Start the 'Welcome' flow for subscriber 501.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ManyChat server only.

## Tools (19)

### Read only (10)

- `manychat_get_page_info`: Get page info. Get the connected ManyChat page (the Facebook or Instagram page the key belongs to): id, name and basic settings. A good first call to confirm the connection.
- `manychat_list_tags`: List tags. List all tags on the page with their ids. Use the ids with the add and remove tag tools.
- `manychat_list_custom_fields`: List custom fields. List the subscriber custom fields on the page with their ids and types.
- `manychat_list_flows`: List flows. List the automations (flows) and their folders. Use a flow's ns with manychat\_send\_flow.
- `manychat_list_bot_fields`: List bot fields. List the page-level bot fields (values shared by all subscribers) with their ids.
- `manychat_get_subscriber`: Get a subscriber. Get one subscriber (contact) by id: name, channel, tags, custom field values and subscription status.
- `manychat_get_subscriber_by_user_ref`: Get a subscriber by user ref. Get one subscriber by its user ref (the channel user id, for example a Messenger user ref).
- `manychat_find_subscribers_by_name`: Find subscribers by name. Find up to 100 subscribers whose name matches. Use the ids with the other subscriber tools.
- `manychat_find_subscribers_by_custom_field`: Find subscribers by custom field. Find up to 100 subscribers whose custom field equals a value.
- `manychat_find_subscriber_by_system_field`: Find a subscriber by email or phone. Find one subscriber by its email or phone number (give at least one).

### Changes data (5)

- `manychat_create_tag`: Create a tag. Create a new tag on the page. Fails if a tag with that name exists.
- `manychat_add_tag_to_subscriber`: Add a tag to a subscriber. Add a tag to one subscriber. Adding a tag twice has no extra effect.
- `manychat_remove_tag_from_subscriber`: Remove a tag from a subscriber. Remove a tag from one subscriber.
- `manychat_set_custom_field`: Set a custom field. Set one custom field value on one subscriber.
- `manychat_send_flow`: Start a flow for a subscriber. Start one automation (flow) for one subscriber. The subscriber then receives the flow's real messages. Use manychat\_list\_flows for the flow ns.

### Your UsefulAPI plan (4)

- `manychat_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `manychat_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ManyChat tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `manychat_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ManyChat (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `manychat_cancel_subscription`: Cancel the paid plan. Cancel every paid ManyChat subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run manychat\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ManyChat in Claude or ChatGPT?

Find a subscriber and read their details. Find subscribers by a custom field. Tag or untag a subscriber. Start a flow for one subscriber. Set a custom field value. See [what you can do](https://usefulapi.io/manychat/#uses) for the details.

### Is this an official ManyChat product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ManyChat. The server calls the ManyChat API with your own ManyChat access, so it sees only the data that your account can see.

### How do I connect ManyChat to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ManyChat by UsefulAPI** and the URL `https://manychat.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ManyChat Account Public API key**. Then turn on **ManyChat by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http manychat https://manychat.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/manychat/#connect).

### How do I connect ManyChat to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ManyChat by UsefulAPI** and the URL `https://manychat.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ManyChat Account Public API key**. Then install **ManyChat by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ManyChat MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ManyChat Account Public API key**. See [Before you connect](https://usefulapi.io/manychat/#setup) for where to find it.

### Do I put my ManyChat key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ManyChat Account Public API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ManyChat credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ManyChat API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ManyChat.

### Can the AI change my ManyChat data?

Yes, if you approve it. 5 of the 15 ManyChat tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`manychat_usage_status` is free). They do not change the limits of the ManyChat API, which still apply. Each subscription covers this ManyChat server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `manychat_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `manychat_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `manychat_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ManyChat tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `manychat_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ManyChat MCP server page](https://usefulapi.io/manychat/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
