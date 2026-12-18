# Deskpro MCP server

> Search tickets, people, organizations and KB articles in Deskpro, and create tickets and replies. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Deskpro).

- Server URL: https://deskpro.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/deskpro/

## Connect Deskpro to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Deskpro by UsefulAPI, URL https://deskpro.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Deskpro%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdeskpro.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http deskpro https://deskpro.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install deskpro@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Deskpro by UsefulAPI' https://deskpro.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add deskpro --url https://deskpro.usefulapi.io/mcp`, then `codex mcp login deskpro`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Deskpro by UsefulAPI, URL https://deskpro.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Deskpro by UsefulAPI, URL https://deskpro.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://deskpro.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpdesk URL** and **Deskpro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

**Helpdesk URL:** your Deskpro Cloud subdomain (`acme` for acme.deskpro.com) or your helpdesk's https address (custom domain or self-hosted). **API key:** a helpdesk admin creates it in Deskpro → **Admin → Apps & Integrations → API Keys**; paste the full `<id>:<code>` value. The key acts with the permissions of the agent it is bound to. It is used only to call your helpdesk on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which support tickets are still open and who is assigned to each?
- Show me the full conversation on my oldest open ticket.
- How many tickets has Acme Ltd raised, and what are they about?
- Add an internal note to my latest ticket saying I called the customer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Deskpro server only.

## Tools (24)

### Read only (16)

- `deskpro_get_me`: Get the authenticated agent. Return who the API key acts as — the auth method, the bound person id and their profile. A cheap way to confirm the helpdesk URL and key are right.
- `deskpro_list_tickets`: List tickets. List tickets, filtered by status, assigned agent, requester, organization, department or labels, and sorted. Returns ticket objects (id, ref, subject, ticket\_status, agent, person, department, urgency, labels, dates) plus pagination meta.
- `deskpro_get_ticket`: Get one ticket. Fetch a single ticket by id, with its subject, status, assignment, requester, labels, custom fields, SLA state and timing. A merged ticket redirects to the ticket it was merged into.
- `deskpro_list_ticket_messages`: List a ticket's messages. List the conversation on one ticket — every reply and agent note, with its author, date, is\_agent\_note flag and HTML body.
- `deskpro_list_people`: List people. List people (end users and agents), searchable by name and filterable by email, organization or agent flag.
- `deskpro_get_person`: Get one person. Fetch a single person by id — name, emails, phone numbers, organization, labels, custom fields and ticket count.
- `deskpro_list_person_tickets`: List a person's tickets. List the tickets raised by one person — their support history.
- `deskpro_list_organizations`: List organizations. List customer organizations, filterable by name or labels.
- `deskpro_get_organization`: Get one organization. Fetch a single organization by id — name, summary, email domains, labels, custom fields and ticket count.
- `deskpro_list_organization_tickets`: List an organization's tickets. List the tickets belonging to one organization.
- `deskpro_list_articles`: List knowledgebase articles. List knowledgebase articles, filterable by category, status and author.
- `deskpro_get_article`: Get one article. Fetch a single knowledgebase article by id — title, content, status, categories and labels.
- `deskpro_list_departments`: List ticket departments. List the ticket departments (id, title, parent, whether tickets/chat are enabled) — needed to route a new ticket.
- `deskpro_list_agents`: List agents. List the helpdesk's agents (id, name, email, online state) — needed to assign a ticket.
- `deskpro_list_ticket_statuses`: List ticket statuses. List the ticket statuses and custom sub-statuses (status\_type, status\_code, title) configured on the helpdesk.
- `deskpro_search`: Search the helpdesk. Quick search across tickets, people, organizations, articles, news, downloads, community topics and chats; results are grouped by type.

### Changes data (4)

- `deskpro_create_ticket`: Create a ticket. Open a new ticket for a requester (by person id, or by email — Deskpro creates the person if the email is new) with a first message. Depending on the helpdesk's triggers this may email the requester. Returns the created ticket.
- `deskpro_update_ticket`: Update a ticket. Change a ticket's subject, status, assignment, department, organization, urgency, hold state or labels. Only the fields you pass are sent. Reversible by updating again. Cannot set the hidden (deleted/spam) status.
- `deskpro_add_ticket_message`: Reply to a ticket or add a note. Add a message to a ticket as the key's agent. With is\_note=true it is an internal agent note (not shown to the requester); with is\_note=false it is a REPLY that the helpdesk emails to the requester — that cannot be unsent.
- `deskpro_create_organization`: Create an organization. Create a customer organization. Email domains auto-associate people with matching addresses.

### Your UsefulAPI plan (4)

- `deskpro_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `deskpro_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Deskpro tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `deskpro_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Deskpro (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `deskpro_cancel_subscription`: Cancel the paid plan. Cancel every paid Deskpro subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run deskpro\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Deskpro in Claude or ChatGPT?

List open tickets and who they are assigned to. Read the full conversation of a ticket. Review the ticket history of a person or organization. Search the helpdesk and read knowledgebase articles. Open a ticket or change an existing one. Add an internal note or reply to a ticket. See [what you can do](https://usefulapi.io/deskpro/#uses) for the details.

### Is this an official Deskpro product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Deskpro. The server calls the Deskpro API with your own Deskpro access, so it sees only the data that your account can see.

### How do I connect Deskpro to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Deskpro by UsefulAPI** and the URL `https://deskpro.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Helpdesk URL** and **Deskpro API key**. Then turn on **Deskpro by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http deskpro https://deskpro.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/deskpro/#connect).

### How do I connect Deskpro to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Deskpro by UsefulAPI** and the URL `https://deskpro.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Helpdesk URL** and **Deskpro API key**. Then install **Deskpro by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Deskpro MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Helpdesk URL** and **Deskpro API key**. See [Before you connect](https://usefulapi.io/deskpro/#setup) for where to find them.

### Do I put my Deskpro key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Helpdesk URL** and **Deskpro API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Deskpro credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Deskpro API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Deskpro.

### Can the AI change my Deskpro data?

Yes, if you approve it. 4 of the 20 Deskpro tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`deskpro_usage_status` is free). They do not change the limits of the Deskpro API, which still apply. Each subscription covers this Deskpro server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `deskpro_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `deskpro_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `deskpro_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Deskpro tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `deskpro_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Deskpro MCP server page](https://usefulapi.io/deskpro/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
