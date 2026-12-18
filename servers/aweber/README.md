# AWeber MCP server

> Read lists, subscribers and broadcasts; add or update one subscriber at a time in AWeber. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AWeber).

- Server URL: https://aweber.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/aweber/

## Connect AWeber to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AWeber by UsefulAPI, URL https://aweber.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AWeber%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Faweber.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http aweber https://aweber.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install aweber@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AWeber by UsefulAPI' https://aweber.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add aweber --url https://aweber.usefulapi.io/mcp`, then `codex mcp login aweber`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AWeber by UsefulAPI, URL https://aweber.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AWeber by UsefulAPI, URL https://aweber.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://aweber.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your AWeber account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your accounts, lists, subscribers, tags and campaign reports. It can add one subscriber or update one subscriber's details or status when you ask it to. It never sends or schedules a broadcast. You can revoke access any time in your AWeber account settings.

## Example requests

- Which lists do I have in AWeber, and how many subscribers does each one hold?
- Is jane@example.com subscribed to my newsletter list?
- Show me my last three sent broadcasts and their subjects.
- Add tag 'webinar-2026' to the subscriber sam@example.com on my main list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AWeber server only.

## Tools (16)

### Read only (10)

- `aweber_list_accounts`: List accounts. List the AWeber accounts this connection can access, with their ids. Start here to find an accountId.
- `aweber_get_account`: Get an account. Get one AWeber account: its name, company and sign-up details.
- `aweber_list_lists`: List lists. List the subscriber lists in an AWeber account, with their subscriber counts. Use the list ids in the other tools.
- `aweber_get_list`: Get a list. Get one subscriber list: its name, total, unsubscribed and unconfirmed counts, and creation date.
- `aweber_list_custom_fields`: List custom fields. List the custom fields defined on one list. Their names are the keys for custom\_fields in the subscriber tools.
- `aweber_list_tags`: List tags. List the tags used on one list.
- `aweber_find_subscribers`: Find subscribers. Find subscribers on one list by exact email, status, or subscribe date range. Matches are exact, not partial.
- `aweber_get_subscriber`: Get a subscriber. Get one subscriber by id: status, subscribe and unsubscribe dates, tags and custom field values.
- `aweber_list_broadcasts`: List broadcasts. List broadcasts on one list by status: draft (API-created drafts only), scheduled, or sent. Read only: nothing is sent.
- `aweber_list_campaigns`: List campaigns. List the follow-up ('f') and broadcast ('b') campaigns on one list, follow-ups first. Read only.

### Changes data (2)

- `aweber_add_subscriber`: Add a subscriber. Add ONE subscriber to a list. Only add an address whose owner asked to join this list; AWeber forbids bought, shared or scraped lists. An existing address returns HTTP 400 unless update\_existing is true.
- `aweber_update_subscriber`: Update a subscriber. Update ONE subscriber on a list, found by email: name, status (subscribed or unsubscribed), misc notes, tags to add or remove, or custom fields. Setting status to unsubscribed removes the address from sends. If custom\_fields is sent, include every field that must keep its value.

### Your UsefulAPI plan (4)

- `aweber_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `aweber_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AWeber tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `aweber_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AWeber (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `aweber_cancel_subscription`: Cancel the paid plan. Cancel every paid AWeber subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run aweber\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AWeber in Claude or ChatGPT?

Map accounts, lists and custom fields. Check whether an address is subscribed. Review broadcasts and follow-up campaigns. Add one subscriber who asked to join. Tag, edit or unsubscribe one subscriber. See [what you can do](https://usefulapi.io/aweber/#uses) for the details.

### Is this an official AWeber product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AWeber. The server calls the AWeber API with your own AWeber access, so it sees only the data that your account can see.

### How do I connect AWeber to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AWeber by UsefulAPI** and the URL `https://aweber.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **AWeber** login page: sign in and approve the access. Then turn on **AWeber by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http aweber https://aweber.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/aweber/#connect).

### How do I connect AWeber to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AWeber by UsefulAPI** and the URL `https://aweber.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **AWeber** login page: sign in and approve the access. Then install **AWeber by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AWeber MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

An AWeber account. You sign in to AWeber and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your AWeber account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AWeber credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AWeber API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in AWeber at any time.

### Can the AI change my AWeber data?

Yes, if you approve it. 2 of the 12 AWeber tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`aweber_usage_status` is free). They do not change the limits of the AWeber API, which still apply. Each subscription covers this AWeber server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `aweber_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `aweber_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `aweber_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AWeber tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `aweber_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AWeber MCP server page](https://usefulapi.io/aweber/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
