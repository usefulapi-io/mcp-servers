# Enchant MCP server

> Work with Enchant help desk tickets: list, read, reply, add notes and labels, manage customers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Enchant).

- Server URL: https://enchant.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/enchant/

## Connect Enchant to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Enchant by UsefulAPI, URL https://enchant.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Enchant%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fenchant.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http enchant https://enchant.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install enchant@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Enchant by UsefulAPI' https://enchant.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add enchant --url https://enchant.usefulapi.io/mcp`, then `codex mcp login enchant`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Enchant by UsefulAPI, URL https://enchant.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Enchant by UsefulAPI, URL https://enchant.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://enchant.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Help desk identifier** and **API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The identifier is the first part of your help desk address: **acme** for acme.enchant.com. For the token, install the **API** app in your help desk **Settings → Apps** and copy its access token. The API is available on paid Enchant plans. The token is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which help desk tickets are open and newest first?
- Show the conversation on the latest open ticket from jane@example.com.
- Which agents are on my help desk team, and what are their email addresses?
- Add an internal note to my newest open ticket: waiting on the supplier.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Enchant server only.

## Tools (20)

### Read only (6)

- `enchant_list_tickets`: List tickets. List and filter tickets (newest first by default). Enchant REST: GET /tickets. Use user\_ids \["null"\] for unassigned tickets. Each result has a short summary; use enchant\_get\_ticket for messages.
- `enchant_get_ticket`: Get ticket. Get one ticket by id. Embed related data with `embed`: messages (the conversation: replies and notes), customer, user, inbox, labels. Each embedded type costs 1 extra rate-limit credit.
- `enchant_list_users`: List users (agents). List the help desk users (agents): id, name, email. Use the ids to assign tickets and to author replies and notes.
- `enchant_list_customers`: List customers. List customers, or find one by contact: set contact\_type and contact\_value (for example email + an address).
- `enchant_get_customer`: Get customer. Get one customer by id, with the contacts (emails, phones, Twitter names).
- `enchant_get_attachment`: Get attachment. Get the metadata of an attachment (name, size, MIME type) by id; attachment ids appear in ticket messages.

### Changes data (10)

- `enchant_create_ticket`: Create ticket. WRITE: create an email ticket. Give customer\_id, or a customer (matched by contact email, created if new). Optionally add the customer's first message with body (needs the customer's email).
- `enchant_update_ticket`: Update ticket. WRITE: change a ticket: state (open, hold, closed), assignee, inbox, subject, spam or trash (not both true). label\_ids REPLACES all labels (empty array clears them); use enchant\_add\_ticket\_labels to keep existing ones.
- `enchant_add_ticket_labels`: Add labels to ticket. WRITE: add one or more labels to a ticket without changing its other labels.
- `enchant_remove_ticket_labels`: Remove labels from ticket. WRITE: remove one or more labels from a ticket; its other labels stay.
- `enchant_reply_to_ticket`: Reply to customer. WRITE: send an outbound reply on a ticket. This SENDS A REAL EMAIL to the customer address in `to`. Use enchant\_add\_note for an internal note. Enchant REST: POST /tickets/{id}/messages (type reply, direction out).
- `enchant_add_note`: Add internal note. WRITE: add an internal note to a ticket (not sent to the customer). Enchant REST: POST /tickets/{id}/messages (type note).
- `enchant_create_customer`: Create customer. WRITE: create a customer with optional contacts (email, twitter, phone).
- `enchant_update_customer`: Update customer. WRITE: update a customer's name or summary. If `contacts` is given, it REPLACES the contact list; use enchant\_add\_customer\_contact to add one.
- `enchant_add_customer_contact`: Add customer contact. WRITE: add one contact (email, twitter or phone) to a customer.
- `enchant_delete_customer_contact`: Delete customer contact. WRITE, DELETES DATA: remove one contact from a customer.

### Your UsefulAPI plan (4)

- `enchant_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `enchant_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Enchant tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `enchant_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Enchant (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `enchant_cancel_subscription`: Cancel the paid plan. Cancel every paid Enchant subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run enchant\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Enchant in Claude or ChatGPT?

Find open or unassigned tickets. Read the conversation on a ticket. Reply to a customer or add an internal note. Change a ticket's state, assignee, inbox or labels. Create a ticket for a customer. Find a customer, or add or update one. See [what you can do](https://usefulapi.io/enchant/#uses) for the details.

### Is this an official Enchant product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Enchant. The server calls the Enchant API with your own Enchant access, so it sees only the data that your account can see.

### How do I connect Enchant to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Enchant by UsefulAPI** and the URL `https://enchant.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Help desk identifier** and **API access token**. Then turn on **Enchant by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http enchant https://enchant.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/enchant/#connect).

### How do I connect Enchant to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Enchant by UsefulAPI** and the URL `https://enchant.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Help desk identifier** and **API access token**. Then install **Enchant by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Enchant MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Help desk identifier** and **API access token**. See [Before you connect](https://usefulapi.io/enchant/#setup) for where to find them.

### Do I put my Enchant key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Help desk identifier** and **API access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Enchant credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Enchant API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Enchant.

### Can the AI change my Enchant data?

Yes, if you approve it. 10 of the 16 Enchant tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`enchant_usage_status` is free). They do not change the limits of the Enchant API, which still apply. Each subscription covers this Enchant server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `enchant_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `enchant_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `enchant_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Enchant tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `enchant_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Enchant MCP server page](https://usefulapi.io/enchant/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
