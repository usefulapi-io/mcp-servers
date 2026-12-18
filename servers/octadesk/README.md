# Octadesk MCP server

> Search tickets, read conversations and people; create and update tickets and people in Octadesk. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Octadesk).

- Server URL: https://octadesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/octadesk/

## Connect Octadesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Octadesk by UsefulAPI, URL https://octadesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Octadesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foctadesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http octadesk https://octadesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install octadesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Octadesk by UsefulAPI' https://octadesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add octadesk --url https://octadesk.usefulapi.io/mcp`, then `codex mcp login octadesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Octadesk by UsefulAPI, URL https://octadesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Octadesk by UsefulAPI, URL https://octadesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://octadesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Octadesk subdomain**, **Legacy API token** and **Account e-mail**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in Octadesk → **Settings → API → Token API Octadesk (Legacy)**. Calls act with that account's rights. The token is used only to call the API on your behalf.

## Example requests

- Show the open tickets that are assigned to me and are older than three days.
- What happened in ticket 1024? Show the conversation in order.
- Find the requester with the e-mail anna@example.com and list her tickets.
- Add an internal note to ticket 1024: waiting for the customer's invoice number.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Octadesk server only.

## Tools (17)

### Read only (9)

- `octadesk_search_tickets`: Search tickets. Search tickets with optional filters. Returns the page of tickets plus paging fields (total\_count, search\_id, next\_page\_url). For the next page, pass the same filters with the returned search\_id and page + 1.
- `octadesk_get_ticket`: Get ticket. Get one ticket by its number, with its fields and status.
- `octadesk_get_ticket_interactions`: Get ticket conversation. List the interactions of one ticket: replies, internal notes and property changes, in order.
- `octadesk_list_requester_tickets`: List tickets of a requester. List the tickets of one requester. Pass last\_number to read past the last ticket of the previous page.
- `octadesk_list_custom_ticket_lists`: List custom ticket lists. List the saved custom ticket lists (views) of the account.
- `octadesk_find_person_by_email`: Find person by e-mail. Find one person (requester or agent) by exact e-mail address.
- `octadesk_get_person`: Get person. Get one person by id.
- `octadesk_search_requesters`: Search requesters. Search requesters (customers who open tickets) by e-mail or name.
- `octadesk_search_agents`: Search agents. Search agents (staff who work tickets) by e-mail or name.

### Changes data (4)

- `octadesk_create_ticket`: Create ticket. Create a ticket. Common keys of `ticket`: summary, requester ({ email, name } or { id }), idGroupAssigned, idAssigned, idPriority, idCurrentStatus, idSubject, tags (string array), comments ({ internal: { content } } for an agent-only note, { public: { content } } for a reply the requester can read).
- `octadesk_update_ticket`: Update ticket. Change fields of one ticket, for example status, priority, assignee or group. Send only the fields to change. A `comments.public` entry is e-mailed to the requester.
- `octadesk_create_person`: Create person. Create a person (requester or agent). Send the person fields, for example email and name.
- `octadesk_update_person`: Update person. Change fields of one person. Send only the fields to change.

### Your UsefulAPI plan (4)

- `octadesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `octadesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Octadesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `octadesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Octadesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `octadesk_cancel_subscription`: Cancel the paid plan. Cancel every paid Octadesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run octadesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Octadesk in Claude or ChatGPT?

Search tickets and read one ticket. Read a ticket conversation in order. Find a requester and list their tickets. Open a new ticket for a requester. Change the status, priority or assignee of a ticket. Create or correct a requester or agent record. See [what you can do](https://usefulapi.io/octadesk/#uses) for the details.

### Is this an official Octadesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Octadesk. The server calls the Octadesk API with your own Octadesk access, so it sees only the data that your account can see.

### How do I connect Octadesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Octadesk by UsefulAPI** and the URL `https://octadesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Octadesk subdomain**, **Legacy API token** and **Account e-mail**. Then turn on **Octadesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http octadesk https://octadesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/octadesk/#connect).

### How do I connect Octadesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Octadesk by UsefulAPI** and the URL `https://octadesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Octadesk subdomain**, **Legacy API token** and **Account e-mail**. Then install **Octadesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Octadesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Octadesk subdomain**, **Legacy API token** and **Account e-mail**. See [Before you connect](https://usefulapi.io/octadesk/#setup) for where to find them.

### Do I put my Octadesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Octadesk subdomain**, **Legacy API token** and **Account e-mail**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Octadesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Octadesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Octadesk.

### Can the AI change my Octadesk data?

Yes, if you approve it. 4 of the 13 Octadesk tools can create or change data. The other 9 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`octadesk_usage_status` is free). They do not change the limits of the Octadesk API, which still apply. Each subscription covers this Octadesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `octadesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `octadesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `octadesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Octadesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `octadesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Octadesk MCP server page](https://usefulapi.io/octadesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
