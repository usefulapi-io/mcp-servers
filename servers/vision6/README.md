# Vision6 MCP server

> Read Vision6 lists, contacts, messages and reports; update contacts; send transactional email/SMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vision6).

- Server URL: https://vision6.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vision6/

## Connect Vision6 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vision6 by UsefulAPI, URL https://vision6.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vision6%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvision6.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vision6 https://vision6.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vision6@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vision6 by UsefulAPI' https://vision6.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vision6 --url https://vision6.usefulapi.io/mcp`, then `codex mcp login vision6`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vision6 by UsefulAPI, URL https://vision6.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vision6 by UsefulAPI, URL https://vision6.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vision6.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **REST API endpoint** and **Vision6 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Vision6 open **Integrations → API Keys**, create a REST-compatible key (choose the lowest access level that covers what you need) and copy the key plus the **REST API Endpoint** shown there (like https://au1.api.vision6.com/v1/). Your key is used only to call the Vision6 API on your behalf; it is never shown to anyone.

## Example requests

- Which of my last 5 email campaigns had the best open rate?
- Show the contacts who joined my Newsletter list this week.
- Add jo@example.com to my Customers list with first name Jo.
- Unsubscribe the contact with email sam@example.com from my main list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vision6 server only.

## Tools (27)

### Read only (15)

- `vision6_get_account`: Get API key details. Details of the API key this server uses: the scopes it grants (e.g. list.view, contact.create, message.edit, report.view) and its creation/expiry time. Use it to see why a request is refused.
- `vision6_list_lists`: List contact lists. List the account's contact lists with id, name, creation/modification time and notification settings. Filter by exact name.
- `vision6_get_list`: Get a contact list. One contact list by id.
- `vision6_list_list_fields`: List a list's fields. The fields (columns) of a contact list: label, type (email, mobile, text, dropdown, date ...), allowed values and whether they are mandatory. The lowercase underscore form of a label is the key used for contact values and filters.
- `vision6_list_folders`: List folders. List the account's folders (list folders and message folders) with id, name, type and size. Needed for the folder id when creating a list or message.
- `vision6_list_contacts`: List contacts. List the contacts of one list: email, mobile, subscribed/blocked status, active flag, double opt-in and the list's custom fields. Filter by email, mobile, active flag, creation/modification time or any custom field (`filters`, e.g. {"city":"Brisbane"} or {"source:ne":"promo"}).
- `vision6_get_contact`: Get a contact. One contact by id within a list, with all fields.
- `vision6_list_messages`: List messages. List saved email and SMS messages (templates and campaigns) with id, type, name, subject and sender. Filter by type or exact name/subject.
- `vision6_get_message`: Get a message. One message by id. With include\_content=true the HTML and plain-text body is included.
- `vision6_get_message_sender_defaults`: Get default sender details. The account's default from name, from address and reply-to, applied to new email messages when you omit them.
- `vision6_list_reports`: List send reports. Send reports for campaigns, newest first: message name, type, sent, bounced, opened, unique clicks, unsubscribes, complaints, total recipients and last sent time. Filter by message, type, test sends or creation time. Click and domain breakdowns are only returned when requested via `fields`.
- `vision6_get_report`: Get a send report. One send report by id with all delivery and engagement counts, per-link click counts and recipient domain distribution. Optionally includes A/B test results and social click/share statistics.
- `vision6_list_sent_contacts`: List contacts a message was sent to. The contacts one message was sent to, with send time, first/last open time and open type (html, text, sms or not\_opened). Use it to see who opened a campaign.
- `vision6_list_transactional_groups`: List transactional groups. Transactional send groups (one per group name used with vision6\_send\_transactional) with sent, failed, bounced, delivered, opened, clicked and unsubscribed counts.
- `vision6_get_transactional_group`: Get a transactional group. One transactional group by id with its delivery statistics.

### Changes data (8)

- `vision6_create_contact`: Create a contact. WRITE: add one contact to a list (needs an email and/or mobile that matches a field of the list). May trigger the list's 'contact created' automations and notification emails. Returns the new contact.
- `vision6_add_contacts`: Add several contacts. WRITE: add up to 200 contacts to a list in one request (faster than one by one). Each needs an email and/or mobile. Vision6 returns no contact data (HTTP 204), so use vision6\_list\_contacts to read them back. May trigger automations.
- `vision6_update_contact`: Update a contact. WRITE: change one contact's email, mobile, custom field values, subscription status (email\_subscribed/mobile\_subscribed=false unsubscribes), active flag or double opt-in. Only the fields you pass change. May trigger 'contact updated' automations. Returns the updated contact.
- `vision6_delete_contact`: Delete a contact. WRITE, IRREVERSIBLE: permanently delete one contact from a list (for example for a privacy erasure request). To stop emailing someone but keep the record, use vision6\_update\_contact with email\_subscribed=false instead. Pass confirm=true only after the user agreed to the deletion.
- `vision6_create_list`: Create a contact list. WRITE: create a new, empty contact list inside a list folder (see vision6\_list\_folders with type list). Returns the new list.
- `vision6_create_message`: Create a message (draft). WRITE: save a new email or SMS message in Vision6. This only stores the message; it is NOT sent (use the Vision6 app to send a campaign, or vision6\_send\_transactional for a one-off send). Email needs email\_type, subject and matching body fields (plain: content\_text; html: content\_html; plain-html: both; raw\_html: content\_html or content\_html\_raw). SMS needs content\_sms. The drag-and-drop builder is not supported.
- `vision6_update_message`: Update a message. WRITE: change a saved message's name, subject, sender, folder or body. Only the fields you pass change. It does not send anything.
- `vision6_send_transactional`: Send a transactional email or SMS. WRITE: SENDS REAL EMAIL OR SMS to the recipients immediately (asynchronously) and USES ACCOUNT SENDING CREDITS. It cannot be recalled. Up to 100 recipients per call, each identified by exactly one of contact\_id, email or mobile, plus optional personalisation values (wildcards %%key%% in the body). Either send a saved message (message\_id) or custom content (subject/body\_html/body\_text, and for SMS body\_text + from\_address). Unsubscribed addresses are skipped. Email always needs list\_id. Results appear in the transactional group (vision6\_get\_transactional\_group). The account owner's email must be confirmed in Vision6 first. Pass confirm\_send=true only after the user approved these recipients and this content.

### Your UsefulAPI plan (4)

- `vision6_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vision6_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vision6 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vision6_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vision6 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vision6_cancel_subscription`: Cancel the paid plan. Cancel every paid Vision6 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vision6\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vision6 in Claude or ChatGPT?

Compare the results of your last campaigns. See who opened a message. List the contacts that joined a list. Add, update or unsubscribe contacts. Send a transactional email or SMS. See [what you can do](https://usefulapi.io/vision6/#uses) for the details.

### Is this an official Vision6 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vision6. The server calls the Vision6 API with your own Vision6 access, so it sees only the data that your account can see.

### How do I connect Vision6 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vision6 by UsefulAPI** and the URL `https://vision6.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **REST API endpoint** and **Vision6 API key**. Then turn on **Vision6 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vision6 https://vision6.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vision6/#connect).

### How do I connect Vision6 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vision6 by UsefulAPI** and the URL `https://vision6.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **REST API endpoint** and **Vision6 API key**. Then install **Vision6 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vision6 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **REST API endpoint** and **Vision6 API key**. See [Before you connect](https://usefulapi.io/vision6/#setup) for where to find them.

### Do I put my Vision6 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **REST API endpoint** and **Vision6 API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vision6 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vision6 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vision6.

### Can the AI change my Vision6 data?

Yes, if you approve it. 8 of the 23 Vision6 tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vision6_usage_status` is free). They do not change the limits of the Vision6 API, which still apply. Each subscription covers this Vision6 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vision6_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vision6_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vision6_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vision6 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vision6_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vision6 MCP server page](https://usefulapi.io/vision6/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
