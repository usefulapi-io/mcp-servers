# Trumpia MCP server

> Read Trumpia lists, subscribers, keywords and reports; add contacts and send SMS or email campaigns. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Trumpia).

- Server URL: https://trumpia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/trumpia/

## Connect Trumpia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Trumpia by UsefulAPI, URL https://trumpia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trumpia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftrumpia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http trumpia https://trumpia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install trumpia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Trumpia by UsefulAPI' https://trumpia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add trumpia --url https://trumpia.usefulapi.io/mcp`, then `codex mcp login trumpia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Trumpia by UsefulAPI, URL https://trumpia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Trumpia by UsefulAPI, URL https://trumpia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://trumpia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trumpia username** and **Trumpia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are in Trumpia under **Settings → Account Settings** (username) and **Settings → Account Settings → API Settings** (API key). The API must be enabled for your plan. Your key is used only to call the Trumpia API on your behalf; it is never shown to anyone.

## Example requests

- How many text credits do I have left?
- Show my distribution lists and how many subscribers each has.
- Find the contact with the email jane@example.com and show which lists they are on.
- Send a text to my VIP list: 'Doors open at 6pm tonight'. Show me the text first.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key, 1,000,000 tool calls / month

Each paid plan covers this Trumpia server only.

## Tools (26)

### Read only (15)

- `trumpia_get_credit_balance`: Get credit balance. The account's remaining domestic and international text credits.
- `trumpia_get_request_report`: Get request status report. The outcome of an earlier write request (list/contact/message changes are processed asynchronously). Pass the request\_id that the write tool returned; the reply holds the result (for example the new list\_id) or says it is still processing or failed.
- `trumpia_list_lists`: List distribution lists. All distribution lists (id and name). Lists group subscriptions for targeted messages.
- `trumpia_get_list`: Get distribution list. One distribution list: display name, description, message frequency and subscription / mobile / email counts.
- `trumpia_list_subscriptions`: List subscription ids. Subscription (contact) ids, newest first. Returns ids only; use trumpia\_get\_subscription for the details. Pages of 100-10000 ids; next\_page is set when a full page came back.
- `trumpia_get_subscription`: Get subscription. One subscription (contact): name, email, mobile and landline (with verified flags), list ids, created date and custom data. Contains personal data.
- `trumpia_search_subscriptions`: Search subscriptions. Find subscription ids by email, mobile number, landline, country code, created date, first name or last name; optionally within one list. search\_data 'all' returns every subscription that has data of that type. Returns ids; use trumpia\_get\_subscription for details.
- `trumpia_list_custom_fields`: List custom data fields. All custom data fields (id and name) that can be stored on subscriptions and used as mail-merge values.
- `trumpia_get_custom_field`: Get custom data field. One custom data field: type, options (allowed values, max length), whether required, and its mail-merge text.
- `trumpia_list_keywords`: List keywords. All mobile keywords with id, keyword and the short or long code.
- `trumpia_get_keyword`: Get keyword. One mobile keyword in detail: auto-response message, code, alternative messages.
- `trumpia_list_org_names`: List organization names. Registered organization names as { org\_names: \[ { org\_name\_id, name, default } \] } (Trumpia returns a bare array; it is wrapped). The id can be set as org\_name\_id on messages.
- `trumpia_list_email_senders`: List email sender addresses. Registered email sender addresses (the From / Reply-To addresses allowed for email messages) as { senders: \[ { sender\_id, address, default } \] } (Trumpia returns a bare array; it is wrapped).
- `trumpia_get_message`: Get message statistics. Delivery statistics of a message sent with trumpia\_send\_message: status (sent / scheduled / canceled), totals, sent and failed counts per channel and credits used.
- `trumpia_list_scheduled_messages`: List scheduled messages. Messages that are scheduled and not yet sent (id, description, scheduled time, recipient counts). Use offset and limit to page; total\_count says how many exist.

### Changes data (7)

- `trumpia_create_list`: Create distribution list. WRITE: create a distribution list. Trumpia requires disclosing how often subscribers get messages and what for. Returns request\_id and list\_id. The list name must not contain spaces or special characters.
- `trumpia_update_list`: Update distribution list. WRITE: change a distribution list's name, display name, frequency or description. Only the fields you pass change.
- `trumpia_add_subscriptions`: Add subscriptions. WRITE: add contacts to one or more distribution lists (comma-separated list names that already exist). Each contact needs a mobile number, an email or a landline. Only add people who gave express consent to receive messages (TCPA, CAN-SPAM, CTIA rules apply); Trumpia may require a submitted API contract. Returns a request\_id; check trumpia\_get\_request\_report.
- `trumpia_update_subscription`: Update subscription. WRITE: change a contact's name, email, mobile, landline, custom data or list membership. Only the fields you pass change. Returns a request\_id.
- `trumpia_send_message`: Send message. WRITE, SENDS REAL MESSAGES that spend credits and cannot be recalled once sent: send an SMS and/or an email to distribution lists or specific subscriptions, now or scheduled (a scheduled one can be cancelled with trumpia\_cancel\_scheduled\_message). Subscribers must have opted in (TCPA, CAN-SPAM, CTIA). Confirm the recipients and text with the user first. Mail merge tokens: \[$FirstName\], \[$LastName\], \[$FullName\], \[$CustomData-NAME\]. Returns request\_id and message\_id.
- `trumpia_send_sms`: Send direct SMS. WRITE, SENDS A REAL TEXT that spends a credit and cannot be recalled: one SMS to one mobile number without adding the contact first. The recipient must have consented; Trumpia may require API Certification for contacts that have not opted in. Confirm number and text with the user first. Returns request\_id and sms\_id.
- `trumpia_cancel_scheduled_message`: Cancel scheduled message. WRITE: cancel a message that is scheduled and has not been sent yet (see trumpia\_list\_scheduled\_messages). Does nothing for a message already sent.

### Your UsefulAPI plan (4)

- `trumpia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `trumpia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Trumpia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `trumpia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Trumpia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `trumpia_cancel_subscription`: Cancel the paid plan. Cancel every paid Trumpia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run trumpia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Trumpia in Claude or ChatGPT?

Check text credits and scheduled messages. Review your lists and keywords. Find a contact and see which lists they are on. See how a message performed. Add or update contacts and lists. Send a message or cancel a scheduled one. See [what you can do](https://usefulapi.io/trumpia/#uses) for the details.

### Is this an official Trumpia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Trumpia. The server calls the Trumpia API with your own Trumpia access, so it sees only the data that your account can see.

### How do I connect Trumpia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Trumpia by UsefulAPI** and the URL `https://trumpia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Trumpia username** and **Trumpia API key**. Then turn on **Trumpia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http trumpia https://trumpia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/trumpia/#connect).

### How do I connect Trumpia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Trumpia by UsefulAPI** and the URL `https://trumpia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Trumpia username** and **Trumpia API key**. Then install **Trumpia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Trumpia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Trumpia username** and **Trumpia API key**. See [Before you connect](https://usefulapi.io/trumpia/#setup) for where to find them.

### Do I put my Trumpia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Trumpia username** and **Trumpia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Trumpia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Trumpia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Trumpia.

### Can the AI change my Trumpia data?

Yes, if you approve it. 7 of the 22 Trumpia tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`trumpia_usage_status` is free). They do not change the limits of the Trumpia API, which still apply. Each subscription covers this Trumpia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `trumpia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `trumpia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `trumpia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Trumpia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `trumpia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Trumpia MCP server page](https://usefulapi.io/trumpia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
