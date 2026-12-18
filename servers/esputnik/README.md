# eSputnik MCP server

> Read contacts, segments, broadcasts and balances; add or update contacts in eSputnik. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by eSputnik).

- Server URL: https://esputnik.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/esputnik/

## Connect eSputnik to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name eSputnik by UsefulAPI, URL https://esputnik.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eSputnik%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fesputnik.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http esputnik https://esputnik.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install esputnik@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'eSputnik by UsefulAPI' https://esputnik.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add esputnik --url https://esputnik.usefulapi.io/mcp`, then `codex mcp login esputnik`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name eSputnik by UsefulAPI, URL https://esputnik.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name eSputnik by UsefulAPI, URL https://esputnik.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://esputnik.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eSputnik login** and **eSputnik API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API key in your eSputnik account (see the API keys page of the eSputnik developer docs). The key is sent as the password of HTTP Basic authentication. It is used only to call the API on your behalf.

## Example requests

- How many email and SMS credits does our eSputnik account have left?
- Find the contact with the email anna@example.com and show her subscriptions.
- Which messages did this contact receive in the last 30 days?
- List our segments and how many contacts each one has.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this eSputnik server only.

## Tools (26)

### Read only (21)

- `esputnik_get_account_info`: Get account info. Get the eSputnik organisation id, organisation name and the user email of the login. Good first call to confirm which account is connected.
- `esputnik_get_balance`: Get balance. Get the current organisation balance: money, credit limit, currency, reserved sender balances and bonus email and SMS counts.
- `esputnik_get_balance_history`: Get billing history. Get the daily billing costs of the organisation between two dates (yyyy-mm-dd). Defaults: from the beginning of today to now.
- `esputnik_list_subscriptions`: List subscription categories. List the subscription categories of the organisation with their keys, group ids and contact counts.
- `esputnik_search_contacts`: Search contacts. Search contacts by external customer id, email, phone, first or last name. Returns at most 500 contacts per call; use startindex to page.
- `esputnik_get_contact`: Get contact. Get one contact by its eSputnik id: name, channels (email, sms, push), address, custom fields and segment groups.
- `esputnik_get_contact_subscriptions`: Get contact subscriptions. Get the subscription data of one contact, as the vendor returns it (a subscription category object).
- `esputnik_get_contact_activity`: Get contact activity. List message activity per contact (delivered, read, clicked, unsubscribed, spam) between two dates. Dates are yyyy-mm-dd or yyyy-mm-ddTHH:mm.
- `esputnik_get_contact_message_history`: Get contact message history. List the messages sent to one contact between two dates, with channel, status and subject. Identify the contact by email, phone, contact id or your customer id.
- `esputnik_list_segments`: List segments. List the segments (contact groups) of the organisation, optionally filtered by name.
- `esputnik_get_segment_contacts`: Get segment contacts. List the contacts in one segment. Returns at most 500 per call; use startindex to page.
- `esputnik_list_workflows`: List workflows. List the automation workflows of the organisation with their status and tags, optionally filtered by name.
- `esputnik_list_broadcasts`: List broadcasts. List scheduled and sent broadcasts (campaigns) with their title, message, segment and start date.
- `esputnik_get_broadcast`: Get broadcast. Get one broadcast (campaign) by its id: title, message id, segment id, start date and batch settings.
- `esputnik_search_email_messages`: Search email messages. Search the email message templates of the organisation by text. Returns subject, sender and HTML content.
- `esputnik_get_email_message`: Get email message. Get one email message template by id: name, sender, subject, HTML and CSS, and its translations.
- `esputnik_search_sms_messages`: Search SMS messages. Search the SMS message templates of the organisation by text.
- `esputnik_get_message_status`: Get message status. Get the delivery status of one or more sent messages by their comma-separated ids.
- `esputnik_get_import_status`: Get import status. Get the status of a contact import started through the API, by its session id (returned by the import call).
- `esputnik_list_address_books`: List address books. List the address books (contact catalogs) with their field groups.
- `esputnik_list_additional_fields`: List additional fields. List the custom contact fields of the organisation, grouped by field list. Use the field ids in contact writes.

### Changes data (1)

- `esputnik_upsert_contacts`: Add or update contacts. Create or update contacts in bulk. dedupeOn decides which field finds an existing contact; that field is not updated. A contact with externalCustomerId is matched on it and dedupeOn is ignored. Requests above 200 per second get HTTP 429. Changes contact data: confirm with the user first. After an unclear reply, check the contacts before a retry.

### Your UsefulAPI plan (4)

- `esputnik_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `esputnik_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the eSputnik tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `esputnik_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for eSputnik (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `esputnik_cancel_subscription`: Cancel the paid plan. Cancel every paid eSputnik subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run esputnik\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with eSputnik in Claude or ChatGPT?

Check the balance and daily billing costs. Look up a contact and its messages. Review segments and their contacts. Review broadcasts and message delivery. Find email and SMS templates and workflows. Add or update contacts in bulk. See [what you can do](https://usefulapi.io/esputnik/#uses) for the details.

### Is this an official eSputnik product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by eSputnik. The server calls the eSputnik API with your own eSputnik access, so it sees only the data that your account can see.

### How do I connect eSputnik to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **eSputnik by UsefulAPI** and the URL `https://esputnik.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **eSputnik login** and **eSputnik API key**. Then turn on **eSputnik by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http esputnik https://esputnik.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/esputnik/#connect).

### How do I connect eSputnik to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **eSputnik by UsefulAPI** and the URL `https://esputnik.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **eSputnik login** and **eSputnik API key**. Then install **eSputnik by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted eSputnik MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **eSputnik login** and **eSputnik API key**. See [Before you connect](https://usefulapi.io/esputnik/#setup) for where to find them.

### Do I put my eSputnik key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eSputnik login** and **eSputnik API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my eSputnik credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the eSputnik API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in eSputnik.

### Can the AI change my eSputnik data?

Yes, if you approve it. 1 of the 22 eSputnik tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`esputnik_usage_status` is free). They do not change the limits of the eSputnik API, which still apply. Each subscription covers this eSputnik server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `esputnik_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `esputnik_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `esputnik_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a eSputnik tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `esputnik_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [eSputnik MCP server page](https://usefulapi.io/esputnik/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
