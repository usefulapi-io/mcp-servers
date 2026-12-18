# SuperPhone MCP server

> Contacts, conversations, tags and consent-based text messages. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SuperPhone).

- Server URL: https://superphone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/superphone/

## Connect SuperPhone to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SuperPhone by UsefulAPI, URL https://superphone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SuperPhone%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsuperphone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http superphone https://superphone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install superphone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SuperPhone by UsefulAPI' https://superphone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add superphone --url https://superphone.usefulapi.io/mcp`, then `codex mcp login superphone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SuperPhone by UsefulAPI, URL https://superphone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SuperPhone by UsefulAPI, URL https://superphone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://superphone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Superphone API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Superphone -\> **Settings -\> Public API key** (app.superphone.io/settings/public-api-key); generate one there if you have none. The key can read your contacts and conversations and send texts from your number, so only share it with assistants you trust. Requested contacts, conversations and message content passes to your chosen AI client and its LLM provider. Six write tools create/update contacts, add/remove tags, record purchases, or send a text from your number; recording a purchase does not charge a card. Send texts only to recipients who have consented and inspect current opt-out flags first. Updating a contact reads then writes it and may race with other edits; review changes in SuperPhone. Regenerate the key in SuperPhone to stop vendor access. Billing follows the verified user ID and survives key rotation.

## Example requests

- Who texted us back today, and what did they say?
- How many contacts do we have, and which ones are tagged VIP?
- Find the contact with mobile +12132679977 and show their conversation history.
- Add the tag 'october-sale' to Maria Lopez.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per verified SuperPhone user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per verified SuperPhone user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per verified SuperPhone user, 1,000,000 tool calls / month

Each paid plan covers this SuperPhone server only.

## Tools (21)

### Read only (11)

- `superphone_get_account`: Get account. The Superphone account behind the API key: user id, email, name, the business phone numbers (number, default/active flags, short code) and notification preferences. GraphQL query `me`.
- `superphone_list_contacts`: List contacts. List the SMS contacts (the subscriber list) with name, mobile, email, company, VIP/hidden/archived/unsubscribed/opted-out flags, total spent, creation date and tags (up to 20). Oldest first; page with next\_cursor. `total` is the size of the whole list. GraphQL query `contacts`.
- `superphone_get_contact`: Get contact. One contact by id with every profile field, tags, custom contributions (recorded purchases) and its latest 10 conversations (ids to read with superphone\_get\_conversation). GraphQL query `contact`.
- `superphone_find_contact`: Find contact by mobile or email. Find one contact by exact mobile number or email address (give at least one; E.164 such as +12132679977 is best). Returns the full contact or null when none matches. GraphQL query `contactByIdentifier`.
- `superphone_list_conversations`: List conversations. List text conversations (the inbox): id, participant number, platform (TWILIO = SMS, FACEBOOK = Messenger), hidden/archived flags, creation date and the contact. Page with next\_cursor. Read the messages of one with superphone\_get\_conversation. GraphQL query `conversations`.
- `superphone_get_conversation`: Get conversation messages. One conversation with its most recent messages (default 20, newest last): body, from/to, direction (INCOMING\_TEXT, OUTGOING\_TEXT, SYSTEM, calls), delivery status, errors and media. To read older messages pass `before` = the previous reply's previous\_cursor. GraphQL query `conversation`.
- `superphone_get_message`: Get message. One message by id: body, from/to, direction, delivery status, error and media. GraphQL query `message`.
- `superphone_list_forms`: List sign-up forms. List the sign-up (opt-in) forms: id, public hashId, domain, titles, opt-in text flag, optional fields, redirect URL, default and enabled flags. GraphQL query `forms`.
- `superphone_get_form`: Get sign-up form. One sign-up form by id, or the account's default form when form\_id is omitted. GraphQL queries `form` / `defaultForm`.
- `superphone_list_webhooks`: List webhooks. List the configured webhooks: id, destination URL, active flag and subscribed events (CONTACT\_ADDED, CONTACT\_UPDATED, CONTACT\_TAGS\_CHANGED, MESSAGE\_RECEIVED, MESSAGE\_SENT, MESSAGE\_STATUS\_UPDATED). GraphQL query `webhooks`.
- `superphone_search_numbers`: Search available phone numbers. Search phone numbers that could be bought for the account, optionally starting with some digits (for example an area code), with their price. Read-only: this tool never buys a number. GraphQL query `searchNumbers`.

### Changes data (6)

- `superphone_create_contact`: Create contact. WRITE: create a contact (first name required; add a mobile number or email so it can be reached). Creating a contact does not send it a message. Returns the new contact. GraphQL mutation `createContact`.
- `superphone_update_contact`: Update contact. WRITE: change fields of an existing contact. Only the fields you pass change: the tool first reads the contact and sends the full record back with your changes (the API requires the first name on every update). Pass an empty string to clear a text field. Returns the updated contact. GraphQL mutation `updateContact`.
- `superphone_add_contact_tags`: Add tags to contact. WRITE: apply tags to a contact, by name (a new name creates the tag) or by tag id. Tags can drive automations in Superphone. Returns the contact with its tags. GraphQL mutations `addContactTagsByNames` / `addContactTags`.
- `superphone_remove_contact_tags`: Remove tags from contact. WRITE: remove tags from a contact, by name or by tag id. This can take the contact out of tag-driven segments and automations. Returns the contact with its remaining tags. GraphQL mutations `removeContactTagsByNames` / `removeContactTags`.
- `superphone_add_contribution`: Record a purchase (custom contribution). WRITE: record a purchase or donation against a contact (name, amount, date). It adds to the contact's total spent and cannot be undone with this server. Returns the new contribution. GraphQL mutation `createCustomContribution`.
- `superphone_send_message`: Send a text message. WRITE, IRREVERSIBLE: send a real text message to a customer from the account's number. It is delivered immediately, uses the account's messaging credits and cannot be recalled. Only send what the user explicitly asked for, to the number they named, and never to contacts who unsubscribed or opted out. Give exactly one of conversation\_id (reply in an existing conversation) or mobile (a number, ideally E.164 like +12132679977; without a country code Superphone assumes the US). Returns the new message id. GraphQL mutation `sendMessage`.

### Your UsefulAPI plan (4)

- `superphone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `superphone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Superphone tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `superphone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Superphone (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `superphone_cancel_subscription`: Cancel the paid plan. Cancel every paid Superphone subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run superphone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SuperPhone in Claude or ChatGPT?

Review a customer conversation. Find a customer record. Maintain a customer segment. Send a requested reply. See [what you can do](https://usefulapi.io/superphone/#uses) for the details.

### Is this an official SuperPhone product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SuperPhone. The server calls the SuperPhone API with your own SuperPhone access, so it sees only the data that your account can see.

### How do I connect SuperPhone to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SuperPhone by UsefulAPI** and the URL `https://superphone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Superphone API key**. Then turn on **SuperPhone by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http superphone https://superphone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/superphone/#connect).

### How do I connect SuperPhone to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SuperPhone by UsefulAPI** and the URL `https://superphone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Superphone API key**. Then install **SuperPhone by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SuperPhone MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Superphone API key**. See [Before you connect](https://usefulapi.io/superphone/#setup) for where to find it.

### Do I put my SuperPhone key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Superphone API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SuperPhone credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SuperPhone API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SuperPhone.

### Can the AI change my SuperPhone data?

Yes, if you approve it. 6 of the 17 SuperPhone tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`superphone_usage_status` is free). They do not change the limits of the SuperPhone API, which still apply. Each subscription covers this SuperPhone server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `superphone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `superphone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `superphone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SuperPhone tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `superphone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SuperPhone MCP server page](https://usefulapi.io/superphone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
