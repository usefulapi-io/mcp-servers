# iContact MCP server

> Read iContact contacts, lists, campaigns and message stats; add contacts and manage subscriptions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by iContact).

- Server URL: https://icontact.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/icontact/

## Connect iContact to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name iContact by UsefulAPI, URL https://icontact.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=iContact%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ficontact.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http icontact https://icontact.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install icontact@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'iContact by UsefulAPI' https://icontact.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add icontact --url https://icontact.usefulapi.io/mcp`, then `codex mcp login icontact`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name iContact by UsefulAPI, URL https://icontact.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name iContact by UsefulAPI, URL https://icontact.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://icontact.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application id (API-AppId)**, **iContact username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

iContact API access needs an application id: register one in iContact's developer portal (help.icontact.com, search for "API Developer Portal") and set an API password for it. The API password is the one you choose for the application id, not your iContact login password. The username is the one you log in to iContact with. If your account has several client folders and you want one other than the first, enter its id. Your credentials are used only to call the iContact API on your behalf; they are never shown to anyone.

## Example requests

- How many contacts are on my newsletter list and how many unsubscribed?
- Show the open and click statistics of my latest message.
- Add jane@example.com to the Customers list.
- Which contacts bounced from my last send?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this iContact server only.

## Tools (24)

### Read only (17)

- `icontact_get_account`: Get account. The iContact account behind the credentials (company name, address, plan fields) and its client folders, with the folder this server uses.
- `icontact_list_contacts`: List contacts. List contacts (email, name, address, phone, status, create date). Filter by status, exact email, first/last name or a list the contact belongs to.
- `icontact_get_contact`: Get contact. One contact by id.
- `icontact_list_lists`: List mailing lists. List the account's mailing lists (name, description, welcome-message settings).
- `icontact_get_list`: Get mailing list. One mailing list by id.
- `icontact_list_subscriptions`: List subscriptions. List list memberships (subscriptionId, contactId, listId, status). Filter by list, contact or status.
- `icontact_list_campaigns`: List campaigns. List campaigns (the sender identity and settings that messages belong to).
- `icontact_get_campaign`: Get campaign. One campaign by id.
- `icontact_list_messages`: List messages. List messages (subject, type, campaign, create date, HTML and text bodies). Filter by type or campaign.
- `icontact_get_message`: Get message. One message by id, with subject and HTML/text bodies.
- `icontact_get_message_statistics`: Get message statistics. Delivery statistics of a message (released, bounces, opens, clicks, unsubscribes, complaints, forwards).
- `icontact_list_message_activity`: List message activity. Who opened, clicked, bounced from or unsubscribed after a message: one page of events for one message. GET /messages/{messageId}/opens | clicks | bounces | unsubscribes.
- `icontact_list_sends`: List sends. List sends (a message sent to lists/segments: send id, message id, included/excluded lists, scheduled time, status).
- `icontact_get_send`: Get send. One send by id.
- `icontact_list_segments`: List segments. List saved segments (rule-based groups of contacts).
- `icontact_get_segment`: Get segment. One segment by id.
- `icontact_list_custom_fields`: List custom fields. List the account's custom contact fields (name, type).

### Changes data (3)

- `icontact_create_contact`: Create contact. WRITE: add one contact to the account (it is not added to any list; use icontact\_set\_subscription for that). Not idempotent: an email that already exists is reported by iContact as a warning.
- `icontact_update_contact`: Update contact. WRITE: change fields of one contact; only the fields you pass are sent. Setting status to donotcontact or deleted stops mail to that contact.
- `icontact_set_subscription`: Subscribe or unsubscribe contact. WRITE: put a contact on a list (status normal, or pending to start double opt-in) or unsubscribe it (status unsubscribed). Only for contacts who agreed to receive mail.

### Your UsefulAPI plan (4)

- `icontact_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `icontact_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the iContact tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `icontact_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for iContact (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `icontact_cancel_subscription`: Cancel the paid plan. Cancel every paid iContact subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run icontact\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with iContact in Claude or ChatGPT?

Check the size of our mailing lists and unsubscribes. Check the results of a message. Review sends and saved segments. Look up a contact. Add a contact and subscribe them to a list. Update a contact or unsubscribe them. See [what you can do](https://usefulapi.io/icontact/#uses) for the details.

### Is this an official iContact product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by iContact. The server calls the iContact API with your own iContact access, so it sees only the data that your account can see.

### How do I connect iContact to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **iContact by UsefulAPI** and the URL `https://icontact.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Application id (API-AppId)**, **iContact username** and **API password**. Then turn on **iContact by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http icontact https://icontact.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/icontact/#connect).

### How do I connect iContact to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **iContact by UsefulAPI** and the URL `https://icontact.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Application id (API-AppId)**, **iContact username** and **API password**. Then install **iContact by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted iContact MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Application id (API-AppId)**, **iContact username** and **API password**. See [Before you connect](https://usefulapi.io/icontact/#setup) for where to find them.

### Do I put my iContact key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Application id (API-AppId)**, **iContact username** and **API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my iContact credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the iContact API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in iContact.

### Can the AI change my iContact data?

Yes, if you approve it. 3 of the 20 iContact tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`icontact_usage_status` is free). They do not change the limits of the iContact API, which still apply. Each subscription covers this iContact server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `icontact_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `icontact_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `icontact_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a iContact tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `icontact_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [iContact MCP server page](https://usefulapi.io/icontact/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
