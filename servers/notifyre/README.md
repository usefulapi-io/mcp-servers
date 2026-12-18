# Notifyre MCP server

> Read Notifyre SMS, replies, faxes, numbers, prices and contacts; send SMS to up to 10 numbers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Notifyre).

- Server URL: https://notifyre.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/notifyre/

## Connect Notifyre to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Notifyre by UsefulAPI, URL https://notifyre.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Notifyre%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnotifyre.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http notifyre https://notifyre.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install notifyre@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Notifyre by UsefulAPI' https://notifyre.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add notifyre --url https://notifyre.usefulapi.io/mcp`, then `codex mcp login notifyre`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Notifyre by UsefulAPI, URL https://notifyre.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Notifyre by UsefulAPI, URL https://notifyre.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://notifyre.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Notifyre API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in the Notifyre dashboard under **Settings \> Developer** \> **New**. The token acts with its role's permissions; use a role that can send and receive, not the Developer role. Sending SMS through this server spends the prepaid balance of your account. Your token is used only to call the Notifyre API on your behalf; it is never shown to anyone.

## Example requests

- How many texts did we send this week, and were they delivered?
- Show the replies we received to our texts today.
- Which faxes did we receive this week, and from which numbers?
- Add Jane Smith, mobile +61400000000, to my address book.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API token, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API token, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API token, 1,000,000 tool calls / month

Each paid plan covers this Notifyre server only.

## Tools (25)

### Read only (17)

- `notifyre_list_sent_sms`: List sent SMS. List SMS messages sent from the account, newest first by default, with recipient, status and cost. Without from\_date the window is the last 30 days. Filter by status (processing, submitted, sent, failed), numbers, or a message id in search. Page with skip = next\_skip.
- `notifyre_get_sent_sms`: Get a sent SMS. Get one sent SMS message with every recipient: status, delivery status, message parts, cost. Use the id from notifyre\_list\_sent\_sms or notifyre\_send\_sms.
- `notifyre_get_sms_recipient`: Get an SMS recipient message. Get the text and delivery details of one recipient of a sent SMS (status, parts, cost).
- `notifyre_list_sms_replies`: List SMS replies. List SMS replies received on the account's numbers. Without from\_date the window is the last 30 days. from\_number and to\_number must be given together. include\_reply\_content adds the reply texts (then at most 20 per page). Page with skip = next\_skip.
- `notifyre_get_sms_reply`: Get an SMS reply. Get one received SMS reply with its text, sender and receiving number. Use the replyID from notifyre\_list\_sms\_replies.
- `notifyre_list_sms_numbers`: List SMS numbers and sender IDs. List the account's SMS numbers (E.164, status, 10DLC campaign) and approved alphanumeric sender IDs. Use one of them as `from` when sending.
- `notifyre_list_sms_prices`: List SMS prices. List the price of one SMS per destination country (country code, calling prefix, price, currency). Check it before sending: the cost of a send is price x message parts x recipients.
- `notifyre_list_sent_faxes`: List sent faxes. List faxes sent from the account (recipient, pages, quality, status, failure reason). Without from\_date the window is the last 30 days. Filter by status (accepted, successful, in\_progress, failed, queued). Page with skip = next\_skip.
- `notifyre_list_received_faxes`: List received faxes. List faxes received on the account's fax numbers (sender, number, time, pages, duration, read flag). The fax documents are not downloaded. Without from\_date the window is the last 30 days. Page with skip = next\_skip.
- `notifyre_list_fax_numbers`: List fax numbers. List the account's fax numbers (E.164, region, status).
- `notifyre_list_fax_prices`: List fax prices. List the price of sending a fax per destination country (country code, calling prefix, price, currency).
- `notifyre_list_fax_cover_pages`: List fax cover pages. List the fax cover page templates of the account (name and whether it is the default). The HTML of each template is left out.
- `notifyre_list_contacts`: List address book contacts. Search the address book. search\_query matches the name; type FaxNumber or MobileNumber keeps contacts that have that number; group\_ids limits to groups. Page numbers start at 0. Contacts that unsubscribed are left out unless include\_unsubscribed is true. The unsubscribe key of a contact is never shown. Notifyre API: POST /addressbook/contacts/search (a read).
- `notifyre_get_contact`: Get an address book contact. Get one contact: names, organization, email, fax and mobile number, groups, custom fields, unsubscribed flag.
- `notifyre_list_groups`: List address book groups. List the address book groups with their contact counts.
- `notifyre_list_brands`: List 10DLC brands. List the account's registered 10DLC brands (US SMS sender registration).
- `notifyre_list_campaigns`: List 10DLC campaigns. List the account's 10DLC campaigns (US SMS use-case registrations) and their status.

### Changes data (4)

- `notifyre_send_sms`: Send SMS. WRITE: SENDS REAL SMS to real people and SPENDS the prepaid balance of the user's Notifyre account; it cannot be undone or recalled and is never retried. One text to 1 to 10 mobile numbers in international format with "+" (e.g. +61412345678); no contacts, no groups, no scheduling. Cost = price per message part (see notifyre\_list\_sms\_prices; it depends on the destination country) x number of parts x number of recipients; the text may be up to 640 characters (160 per part, 70 with emoji or non-GSM characters, a little less per part when it is longer). Only send what the user explicitly asked for: confirm the exact text, the recipients and the sender first. Recipients must have agreed to receive messages. A commercial SMS needs an opt-out (Australia: Spam Act 2003; Notifyre Terms and Conditions 13.5): set add\_unsubscribe\_link true to append Notifyre's opt-out link, or put your own opt-out instruction in the text. The default is false, so the requirement is yours to meet. US numbers need a registered 10DLC campaign. Omit `from` to send from a Notifyre shared number. An unclear result (timeout, HTTP 5xx) means the message may still have been sent: check notifyre\_list\_sent\_sms before trying again.
- `notifyre_create_contact`: Create a contact. WRITE: adds one contact to the Notifyre address book. Give at least a name or a number. Numbers in international format (e.g. +61412345678). groups takes existing group ids; group\_name puts the contact in that group and CREATES the group if it does not exist. Creating the same contact twice may make a duplicate.
- `notifyre_create_group`: Create a contact group. WRITE: creates one address book group with the given name.
- `notifyre_add_contacts_to_groups`: Add contacts to groups. WRITE: adds existing contacts to existing groups (up to 100 contacts and 20 groups). Contacts keep their other groups. Adding a contact to a group does not send anything, but a later send to that group reaches it.

### Your UsefulAPI plan (4)

- `notifyre_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `notifyre_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Notifyre tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `notifyre_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Notifyre (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `notifyre_cancel_subscription`: Cancel the paid plan. Cancel every paid Notifyre subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run notifyre\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Notifyre in Claude or ChatGPT?

Check which texts were sent and if they were delivered. Read the replies to your texts. See sent and received faxes. Check SMS prices, numbers and sender IDs before sending. Send an SMS to up to 10 numbers. Add contacts and groups to the address book. See [what you can do](https://usefulapi.io/notifyre/#uses) for the details.

### Is this an official Notifyre product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Notifyre. The server calls the Notifyre API with your own Notifyre access, so it sees only the data that your account can see.

### How do I connect Notifyre to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Notifyre by UsefulAPI** and the URL `https://notifyre.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Notifyre API token**. Then turn on **Notifyre by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http notifyre https://notifyre.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/notifyre/#connect).

### How do I connect Notifyre to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Notifyre by UsefulAPI** and the URL `https://notifyre.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Notifyre API token**. Then install **Notifyre by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Notifyre MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Notifyre API token**. See [Before you connect](https://usefulapi.io/notifyre/#setup) for where to find it.

### Do I put my Notifyre key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Notifyre API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Notifyre credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Notifyre API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Notifyre.

### Can the AI change my Notifyre data?

Yes, if you approve it. 4 of the 21 Notifyre tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`notifyre_usage_status` is free). They do not change the limits of the Notifyre API, which still apply. Each subscription covers this Notifyre server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `notifyre_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `notifyre_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `notifyre_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Notifyre tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `notifyre_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Notifyre MCP server page](https://usefulapi.io/notifyre/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
