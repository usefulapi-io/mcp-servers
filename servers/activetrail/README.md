# ActiveTrail MCP server

> Read contacts, groups, campaigns and automations; add contacts to groups in ActiveTrail. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ActiveTrail).

- Server URL: https://activetrail.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/activetrail/

## Connect ActiveTrail to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ActiveTrail by UsefulAPI, URL https://activetrail.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ActiveTrail%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Factivetrail.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http activetrail https://activetrail.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install activetrail@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ActiveTrail by UsefulAPI' https://activetrail.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add activetrail --url https://activetrail.usefulapi.io/mcp`, then `codex mcp login activetrail`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ActiveTrail by UsefulAPI, URL https://activetrail.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ActiveTrail by UsefulAPI, URL https://activetrail.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://activetrail.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ActiveTrail API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ActiveTrail → **Settings → API apps → New**. Your token is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- How many email and SMS credits does our ActiveTrail account have left?
- Add jane@example.com to the 'Newsletter' group.
- Show the open and click statistics for our last email campaign.
- Which automations are currently active?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ActiveTrail server only.

## Tools (23)

### Read only (17)

- `activetrail_get_account_balance`: Get account balance. Email and SMS credit balance and the coupon-list balance of the account. Cheapest authenticated call, also used as the login check.
- `activetrail_list_sending_profiles`: List sending profiles. Sender profiles (from name and address) the account can send email campaigns from.
- `activetrail_list_contacts`: List contacts. Search the account's contacts by email or SMS text, optionally by last-updated date range. Paginated.
- `activetrail_get_contact`: Get a contact. One contact by id: email, SMS, name, state, opt-in flag and custom fields (ext1-ext17).
- `activetrail_get_contact_groups`: Get a contact's groups. The groups a contact belongs to.
- `activetrail_get_contact_activity`: Get a contact's activity. The activity log of one contact (sends, opens, clicks and similar events).
- `activetrail_list_groups`: List groups. Contact groups of the account, optionally filtered by name. Paginated.
- `activetrail_get_group`: Get a group. One contact group by id, with its name and member counters.
- `activetrail_list_group_members`: List group members. Contacts in one group, optionally filtered by text or last-updated date range. Paginated.
- `activetrail_list_mailing_lists`: List mailing lists. Mailing lists of the account (id and name).
- `activetrail_list_mailing_list_members`: List mailing list members. Contacts of one mailing list, optionally by last-updated date range. Paginated.
- `activetrail_list_campaigns`: List email campaigns. Email campaigns, optionally filtered by mailing list, category, name, send type or last-updated date range. Paginated.
- `activetrail_get_campaign`: Get an email campaign. One email campaign by id: name, subject, send type, sent state and totals.
- `activetrail_get_campaign_report`: Get an email campaign report. Summary statistics (sent, opens, clicks, rates, conversions) of one email campaign, optionally for a date range.
- `activetrail_list_automations`: List automations. Marketing automations of the account, optionally filtered by state. Paginated.
- `activetrail_get_automation`: Get an automation. One automation by id: template, trigger type, trigger object and how many contacts started it.
- `activetrail_list_signup_forms`: List sign-up forms. Sign-up forms of the account (id and name).

### Changes data (2)

- `activetrail_add_group_member`: Add a contact to a group. Create a contact (by email or SMS) and add it to a group. Adding can start automations that use the group as a trigger. It does not send a campaign.
- `activetrail_create_contact`: Create a contact. Create a contact in the account by email or SMS, with optional name, phone and city. The API rejects a duplicate; check with activetrail\_list\_contacts first.

### Your UsefulAPI plan (4)

- `activetrail_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `activetrail_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ActiveTrail tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `activetrail_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ActiveTrail (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `activetrail_cancel_subscription`: Cancel the paid plan. Cancel every paid ActiveTrail subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run activetrail\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ActiveTrail in Claude or ChatGPT?

Check credits and sending profiles. Review how an email campaign performed. Look up a contact and its activity. Review groups and automations. Add a contact to a group. See [what you can do](https://usefulapi.io/activetrail/#uses) for the details.

### Is this an official ActiveTrail product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ActiveTrail. The server calls the ActiveTrail API with your own ActiveTrail access, so it sees only the data that your account can see.

### How do I connect ActiveTrail to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ActiveTrail by UsefulAPI** and the URL `https://activetrail.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ActiveTrail API token**. Then turn on **ActiveTrail by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http activetrail https://activetrail.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/activetrail/#connect).

### How do I connect ActiveTrail to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ActiveTrail by UsefulAPI** and the URL `https://activetrail.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ActiveTrail API token**. Then install **ActiveTrail by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ActiveTrail MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ActiveTrail API token**. See [Before you connect](https://usefulapi.io/activetrail/#setup) for where to find it.

### Do I put my ActiveTrail key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ActiveTrail API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ActiveTrail credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ActiveTrail API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ActiveTrail.

### Can the AI change my ActiveTrail data?

Yes, if you approve it. 2 of the 19 ActiveTrail tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`activetrail_usage_status` is free). They do not change the limits of the ActiveTrail API, which still apply. Each subscription covers this ActiveTrail server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `activetrail_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `activetrail_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `activetrail_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ActiveTrail tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `activetrail_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ActiveTrail MCP server page](https://usefulapi.io/activetrail/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
