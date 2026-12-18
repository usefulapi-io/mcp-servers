# Selzy MCP server

> Read lists, contacts and campaigns; add or unsubscribe contacts in Selzy. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Selzy).

- Server URL: https://selzy.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/selzy/

## Connect Selzy to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Selzy by UsefulAPI, URL https://selzy.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Selzy%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fselzy.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http selzy https://selzy.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install selzy@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Selzy by UsefulAPI' https://selzy.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add selzy --url https://selzy.usefulapi.io/mcp`, then `codex mcp login selzy`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Selzy by UsefulAPI, URL https://selzy.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Selzy by UsefulAPI, URL https://selzy.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://selzy.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Selzy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Selzy → **Settings → Integration and API** → API Access → **Show Full**. Your key is used only to call the Selzy API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my contact lists are there, and how many contacts does each have?
- Is jane@example.com in our VIP list?
- Show the campaigns that started in the last 30 days.
- Add ana@example.com to the newsletter list with the tag 'webinar'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Selzy server only.

## Tools (14)

### Read only (8)

- `selzy_get_lists`: List contact lists. Get all contact lists in the account (id and title). Use the ids in other tools. Selzy method: getLists.
- `selzy_get_fields`: List custom fields. Get the contact fields of the account (name, type, visibility). Selzy method: getFields.
- `selzy_get_tags`: List tags. Get the contact tags of the account (id and name). Selzy method: getTags.
- `selzy_get_contact`: Get a contact. Get one contact by email: status (new, invited, active, inactive, excluded, unsubscribed), added date, and optionally its lists, custom fields and details. Selzy method: getContact.
- `selzy_get_contact_count`: Count contacts in a list. Count the contacts in one list, optionally filtered by tag id, contact type (address or phone) and a substring of the email or phone. Selzy method: getContactCount.
- `selzy_is_contact_in_lists`: Check contact list membership. Check whether a contact is in some or all of the given lists. condition 'or' = in at least one list; 'and' = in all lists. Selzy method: isContactInLists.
- `selzy_list_campaigns`: List campaigns. List campaigns that started in a time window (UTC), for reporting. Returns at most 10,000 per call; use offset to page. Selzy method: getCampaigns.
- `selzy_get_message`: Get a message. Get one email or SMS message by id: sender, subject and statistics fields that the account returns. Selzy method: getMessage.

### Changes data (2)

- `selzy_subscribe`: Add a contact to lists. Add a contact (email and/or phone) to one or more lists, with optional tags and custom fields. For an email contact, Selzy sends a confirmation email first (double opt-in), so the contact must confirm. Selzy method: subscribe.
- `selzy_unsubscribe`: Unsubscribe a contact. Mark an email contact as unsubscribed from some or all lists. Only the contact can make it active again (by its own confirmation link). Selzy method: unsubscribe.

### Your UsefulAPI plan (4)

- `selzy_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `selzy_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Selzy tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `selzy_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Selzy (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `selzy_cancel_subscription`: Cancel the paid plan. Cancel every paid Selzy subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run selzy\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Selzy in Claude or ChatGPT?

Count contacts in each list. Check one contact and its list membership. Review campaigns that started in a window. Add a contact to lists. Unsubscribe a contact from lists. See [what you can do](https://usefulapi.io/selzy/#uses) for the details.

### Is this an official Selzy product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Selzy. The server calls the Selzy API with your own Selzy access, so it sees only the data that your account can see.

### How do I connect Selzy to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Selzy by UsefulAPI** and the URL `https://selzy.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Selzy API key**. Then turn on **Selzy by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http selzy https://selzy.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/selzy/#connect).

### How do I connect Selzy to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Selzy by UsefulAPI** and the URL `https://selzy.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Selzy API key**. Then install **Selzy by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Selzy MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Selzy API key**. See [Before you connect](https://usefulapi.io/selzy/#setup) for where to find it.

### Do I put my Selzy key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Selzy API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Selzy credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Selzy API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Selzy.

### Can the AI change my Selzy data?

Yes, if you approve it. 2 of the 10 Selzy tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`selzy_usage_status` is free). They do not change the limits of the Selzy API, which still apply. Each subscription covers this Selzy server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `selzy_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `selzy_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `selzy_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Selzy tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `selzy_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Selzy MCP server page](https://usefulapi.io/selzy/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
