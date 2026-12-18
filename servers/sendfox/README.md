# SendFox MCP server

> Read contacts, lists and campaigns; add contacts, attach tags, draft and test campaigns in SendFox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SendFox).

- Server URL: https://sendfox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sendfox/

## Connect SendFox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SendFox by UsefulAPI, URL https://sendfox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SendFox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsendfox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sendfox https://sendfox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sendfox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SendFox by UsefulAPI' https://sendfox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sendfox --url https://sendfox.usefulapi.io/mcp`, then `codex mcp login sendfox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SendFox by UsefulAPI, URL https://sendfox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SendFox by UsefulAPI, URL https://sendfox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sendfox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendFox personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in SendFox → **Settings → Connections → API tokens** (Create New Token). Copy it right away: SendFox shows it only once. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of my email campaigns had the best open rate last month?
- Add jane@example.com to my customers list and tag her as a VIP.
- How many contacts unsubscribed this week, and from which list?
- Create a draft campaign for our spring sale with this HTML and send myself a test.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SendFox server only.

## Tools (38)

### Read only (24)

- `sendfox_get_me`: Get my account. Get the signed-in SendFox user and account details. Good first call to check the connection.
- `sendfox_list_contacts`: List contacts. List contacts, optionally searched by text or email, or filtered by status. Returns one page; per\_page sets its size. The API reference has no page selector.
- `sendfox_get_contact`: Get a contact. Get one contact by id, with status and custom fields.
- `sendfox_get_contact_activity`: Get contact activity. Get the email activity (sends, opens, clicks) for one contact.
- `sendfox_list_unsubscribed_contacts`: List unsubscribed contacts. List contacts who unsubscribed from all email.
- `sendfox_list_contact_tags`: List contact tags. List the contact tags in the account, with their ids.
- `sendfox_get_contact_tags`: Get a contact's tags. List the tags attached to one contact.
- `sendfox_list_lists`: List contact lists. List the contact lists in the account, with their ids and sizes.
- `sendfox_get_list`: Get a contact list. Get one contact list by id.
- `sendfox_list_list_contacts`: List contacts in a list. List the contacts in one list, filtered by subscribed or unsubscribed.
- `sendfox_list_list_unsubscribes`: List who stopped a list. List everyone who stopped receiving one list, with when they stopped.
- `sendfox_list_campaigns`: List campaigns. List email campaigns, optionally only those sent to one list.
- `sendfox_get_campaign`: Get a campaign. Get one campaign by id, with its subject, audience and status.
- `sendfox_get_campaign_stats`: Get campaign statistics. Get the performance statistics of one campaign, optionally with link clicks.
- `sendfox_get_campaigns_stats`: Compare campaign statistics. Get the statistics of several campaigns in one call.
- `sendfox_list_campaign_engagement`: List campaign engagement. List the contacts behind one campaign's openers, clickers, non-openers, bounces or unsubscribes. Returns one page; per\_page sets its size. The API reference has no page selector.
- `sendfox_list_campaign_templates`: List campaign templates. List the saved campaign templates in the library.
- `sendfox_list_automations`: List automations. List the automations (email sequences) in the account.
- `sendfox_get_automation`: Get an automation. Get one automation by id, with its emails and their waits.
- `sendfox_list_forms`: List forms. List the signup forms and landing pages in the account.
- `sendfox_list_contact_fields`: List custom contact fields. List the custom contact fields defined in the account.
- `sendfox_list_domains`: List sender domains. List the sender domains and their DNS status.
- `sendfox_list_transactional_emails`: List transactional emails. List the transactional emails sent through the API, filterable by status, recipient or tag.
- `sendfox_get_transactional_email`: Get a transactional email. Get one transactional email and its delivery timeline.

### Changes data (10)

- `sendfox_create_contact`: Create or update a contact. Create a contact, or update the existing one with the same email, and add it to lists or tags. It never resubscribes an unsubscribed contact. If an automation starts on one of these lists or tags, it can email the contact.
- `sendfox_add_contact_to_list`: Add a contact to a list. Add an existing contact to a list. If an automation starts on this list, it can email the contact.
- `sendfox_remove_contact_from_list`: Remove a contact from a list. Remove a contact from one list. The contact keeps its other lists.
- `sendfox_attach_tag_to_contact`: Tag a contact. Attach a contact tag to one contact. If an automation starts on this tag, it can email the contact.
- `sendfox_remove_tag_from_contact`: Remove a tag from a contact. Remove a contact tag from one contact.
- `sendfox_unsubscribe_contact_from_list`: Unsubscribe a contact from one list. Stop sending one list to a contact. The contact's other lists and account status stay as they are.
- `sendfox_unsubscribe_contact`: Unsubscribe a contact from all email. Stop all email from the account to one contact. Use it only when the person asks to stop.
- `sendfox_create_list`: Create a contact list. Create a new contact list with a name.
- `sendfox_create_campaign_draft`: Create a campaign draft. Create a draft email campaign. It is not sent: the user sends it in SendFox.
- `sendfox_send_campaign_test`: Send a campaign test. Send a test of a draft campaign to up to 30 addresses. The campaign stays a draft. Test sends share the daily limit of 30.

### Your UsefulAPI plan (4)

- `sendfox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sendfox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SendFox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sendfox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SendFox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sendfox_cancel_subscription`: Cancel the paid plan. Cancel every paid SendFox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sendfox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SendFox in Claude or ChatGPT?

Compare how recent campaigns performed. Find who did not open a campaign. Check a contact before a send. Add a new contact to a list with a tag. Prepare a campaign draft and send a test. See [what you can do](https://usefulapi.io/sendfox/#uses) for the details.

### Is this an official SendFox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SendFox. The server calls the SendFox API with your own SendFox access, so it sees only the data that your account can see.

### How do I connect SendFox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SendFox by UsefulAPI** and the URL `https://sendfox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SendFox personal access token**. Then turn on **SendFox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sendfox https://sendfox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sendfox/#connect).

### How do I connect SendFox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SendFox by UsefulAPI** and the URL `https://sendfox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SendFox personal access token**. Then install **SendFox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SendFox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SendFox personal access token**. See [Before you connect](https://usefulapi.io/sendfox/#setup) for where to find it.

### Do I put my SendFox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SendFox personal access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SendFox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SendFox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SendFox.

### Can the AI change my SendFox data?

Yes, if you approve it. 10 of the 34 SendFox tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sendfox_usage_status` is free). They do not change the limits of the SendFox API, which still apply. Each subscription covers this SendFox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sendfox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sendfox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sendfox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SendFox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sendfox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SendFox MCP server page](https://usefulapi.io/sendfox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
