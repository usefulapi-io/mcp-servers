# eDesk MCP server

> Work with eDesk support tickets, replies, internal notes, contacts and sales orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by eDesk).

- Server URL: https://edesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/edesk/

## Connect eDesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name eDesk by UsefulAPI, URL https://edesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eDesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fedesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http edesk https://edesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install edesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'eDesk by UsefulAPI' https://edesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add edesk --url https://edesk.usefulapi.io/mcp`, then `codex mcp login edesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name eDesk by UsefulAPI, URL https://edesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name eDesk by UsefulAPI, URL https://edesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://edesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eDesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it at **dashboard.edesk.com/api-token**. The eDesk API is part of the Enterprise plan. The token acts with the permissions of the user who created it. Your token is used only to call the eDesk API on your behalf; it is never shown to anyone.

## Example requests

- List open support tickets and the owner assigned to each one.
- What are the latest tickets from my marketplace channels about?
- Find the order for customer Jane Smith and tell me its tracking code.
- Add an internal note on Jane Smith's latest ticket saying the refund was approved.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this eDesk server only.

## Tools (26)

### Read only (16)

- `edesk_whoami`: Who am I. The eDesk user the API token belongs to: id, name, email, username, role and active flag.
- `edesk_list_users`: List users (agents). List the eDesk users (support agents) with id, name, email, username, role and active flag. Use the ids as ticket owners.
- `edesk_list_channels`: List channels. List the sales channels connected to eDesk (Amazon, eBay, Shopify, email, ...) with id, type, name, country and currency. Use the ids to filter tickets and orders.
- `edesk_list_tag_groups`: List tag groups. List the tag groups that organize ticket tags.
- `edesk_list_tags`: List tags. List ticket tags with id, name, color, active flag and tag group id. Use the ids in edesk\_update\_ticket (tag\_ids).
- `edesk_list_templates`: List reply templates. List saved reply templates (id, name, subject, body text, channels, usage). Default 10 per page; follow next\_page for more. If a page is too big for one result, long texts are cut first to keep every template (a cut text ends with …\[cut\]; read one whole with edesk\_get\_template).
- `edesk_get_template`: Get reply template. One reply template by id.
- `edesk_list_tickets`: List tickets. List support tickets from all channels with subject, type, status, channel, owner, contact, linked sales order id, tag ids, message ids, reply count and AI classification. Filter by status, type, channel, contact, owner, sales order, seller (marketplace) order id, tags, ticket ids, created time, last-updated time and reply deadline (eDesk's Time left). Time filters take a date or an exact date-time. For an hourly sync, use order\_by last\_updated\_at and order\_direction asc, and set updated\_after to the smaller of the last run's largest last\_updated\_at and that run's start time (a ticket can carry a future last update), minus a few minutes, with Z. Default 10 tickets per page. Follow next\_cursor (pass it as cursor with the same filters) to reach every ticket; page reaches only the first 10,000. If a page is too big for one result, long texts are cut first to keep every ticket (a cut text ends with …\[cut\]; read one whole with edesk\_get\_ticket); if a result still says it was shortened and names the exact next call (\_continue\_with), use that; otherwise do not follow its next\_cursor: repeat the request with a smaller items\_per\_page from the same cursor (or from page 1, not a later page) and continue with the next\_cursor of that reply. eDesk keeps no status history: it has no time when a ticket entered Pending; reply\_by is the reply deadline. Read the messages of a ticket with edesk\_list\_ticket\_messages.
- `edesk_get_ticket`: Get ticket. One ticket by id with its status, owner, tags, custom fields, linked sales order and the ids of its messages (read them all at once with edesk\_list\_ticket\_messages).
- `edesk_list_ticket_messages`: List ticket messages. All messages and internal notes of one ticket in one call, oldest first (ordered by id; created\_at can be out of order for a message eDesk imported later): full body, direction, type (Message or Note), author, timestamps and attachments, each as edesk\_get\_message returns it. If a page is too big for one result, long texts are cut first to keep every message; a cut text ends with …\[cut\] (read the message whole with edesk\_get\_message); if a result still says it was shortened, take the message ids from edesk\_get\_ticket and read the missing messages with edesk\_get\_message. Up to 100 per page (default 100, enough for almost every ticket); follow next\_page while it is not null.
- `edesk_get_message`: Get message. One ticket message or internal note by id (from a ticket's message ids): body, direction, type (Message or Note), author and attachments. For all messages of a ticket use edesk\_list\_ticket\_messages (one call).
- `edesk_list_contacts`: List contacts. Search the contacts (customers) of the helpdesk by free text, email, name, phone number or consumer id. Returns id, channel, full name, email and phone.
- `edesk_list_sales_orders`: List sales orders. List the marketplace/store orders that eDesk holds, with status, items, amounts, addresses, tracking codes and the linked ticket id. Filter by status, channel, contact, marketplace order id, id range and created/updated dates.
- `edesk_get_sales_order`: Get sales order. One sales order by id with items, amounts, ship-to and bill-to addresses, tracking codes, delivery dates, the linked ticket id and order note ids.
- `edesk_list_order_tracking_links`: List order tracking links. Read parcel tracking links and carrier names for an eDesk sales order.
- `edesk_list_order_notes`: List order notes. List the internal notes attached to sales orders (id, sales order id, author, text, attachments).

### Changes data (6)

- `edesk_add_order_tracking_link`: Add order tracking link. WRITE: attach one parcel's tracking link to an eDesk sales order. Ask the user to confirm the order and link before calling. An identical link already on the order is left alone. If the write fails in transit, check the order's tracking links before trying again.
- `edesk_update_ticket`: Update ticket. WRITE: change a ticket's status, owner (assignee), tags or subject. Only the fields you pass are sent. tag\_ids is sent as given: read the ticket first (tags\_ids) and include the tags to keep. Nothing is sent to the customer.
- `edesk_bulk_update_tickets`: Update many tickets. WRITE, BULK: change the status, owner (assignee) or tags of 2 to 15 tickets in one call. Tags are added or removed; each ticket keeps its other tags. The server reads each ticket first and changes only what differs; the result lists the updated tickets and any that failed. Nothing is sent to customers. For one ticket, or to change a subject, use edesk\_update\_ticket. PUT /tickets/{id} per ticket. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).
- `edesk_add_ticket_note`: Add internal ticket note. WRITE: add an internal note to a ticket. The note is for the team only and is never sent to the customer. POST /messages with type Note.
- `edesk_reply_to_ticket`: Reply to customer. WRITE, CUSTOMER-VISIBLE: send a reply on a ticket. eDesk queues it for delivery to the marketplace or email channel, so it cannot be recalled once queued. This API cannot choose recipients: on a Mirakl channel connected with OAuth the audience is the channel's "Default messages recipients" setting (customer, operator or both; unset = eDesk error 4024), and an older Mirakl channel connected with an API key always writes to the customer. Use the eDesk reply box when recipients matter. On a Full access connection, only call this when the user has approved the exact text and audience. On an Autonomous access connection, the account's action settings decide instead (edesk\_autonomy\_status): a reply may need a person's confirmation, must answer the newest customer message, and may be limited to chosen templates. Pass in\_reply\_to\_message\_id (the incoming customer message you answer) to have the server check, right before sending, that the customer has not written again and that no reply or automatic reply follows that message; the check is best effort, not a guarantee against duplicates. A generic receipt acknowledgement (type AutoReply, such as 'we received your message') also blocks, unless you read it and name its id in acknowledged\_auto\_reply\_ids; AI auto-replies and substantive or unclear automatic replies must never be named. If the call fails in transit, the reply may still be queued: check the ticket before retrying. Use edesk\_add\_ticket\_note for an internal note. POST /messages with type Message.
- `edesk_add_order_note`: Add order note. WRITE: add an internal note to a sales order (never sent to the customer).

### Your UsefulAPI plan (4)

- `edesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `edesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the eDesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `edesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for eDesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `edesk_cancel_subscription`: Cancel the paid plan. Cancel every paid eDesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run edesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with eDesk in Claude or ChatGPT?

List open tickets and who owns them. Read the messages and notes of a ticket. Find a customer's order and tracking code. Send a reply on a ticket. Add an internal note to a ticket or an order. Change a ticket's status, owner or tags. See [what you can do](https://usefulapi.io/edesk/#uses) for the details.

### Is this an official eDesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by eDesk. The server calls the eDesk API with your own eDesk access, so it sees only the data that your account can see.

### How do I connect eDesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **eDesk by UsefulAPI** and the URL `https://edesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **eDesk API token**. Then turn on **eDesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http edesk https://edesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/edesk/#connect).

### How do I connect eDesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **eDesk by UsefulAPI** and the URL `https://edesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **eDesk API token**. Then install **eDesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted eDesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **eDesk API token**. See [Before you connect](https://usefulapi.io/edesk/#setup) for where to find it.

### Do I put my eDesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eDesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my eDesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the eDesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in eDesk.

### Can the AI change my eDesk data?

Yes, if you approve it. 6 of the 22 eDesk tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`edesk_usage_status` is free). They do not change the limits of the eDesk API, which still apply. Each subscription covers this eDesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `edesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `edesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `edesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a eDesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `edesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [eDesk MCP server page](https://usefulapi.io/edesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
