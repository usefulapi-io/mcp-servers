# Kayako MCP server

> Search Kayako cases, replies, customers and help-center articles, and reply to or create cases. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kayako).

- Server URL: https://kayako.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kayako/

## Connect Kayako to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kayako by UsefulAPI, URL https://kayako.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kayako%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkayako.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kayako https://kayako.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kayako@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kayako by UsefulAPI' https://kayako.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kayako --url https://kayako.usefulapi.io/mcp`, then `codex mcp login kayako`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kayako by UsefulAPI, URL https://kayako.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kayako by UsefulAPI, URL https://kayako.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kayako.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kayako instance**, **Agent email** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your email and password are stored **encrypted** in this connection's authorization grant and used **only** to sign in to your Kayako instance and call the Kayako API on your behalf. They are never shown to anyone; the instance and email are also hashed into a private account id for usage metering.

## Example requests

- Which cases are still open and who is assigned to each?
- Show me the full conversation on my most recently updated open case.
- How many cases has Acme Ltd opened and what are they about?
- Add an internal note to my latest case saying I escalated it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kayako server only.

## Tools (25)

### Read only (16)

- `kayako_get_me`: Get the current user. Fetch the Kayako user these credentials belong to (name, role, teams, locale). A cheap way to confirm the subdomain and credentials work.
- `kayako_list_cases`: List cases. List cases (conversations / tickets), newest-updated first. Filter by status type, tags, max priority level, or a requester identity (email, Twitter screen name, Facebook username, phone); or fetch specific ids. Nested resources are references unless `include` expands them.
- `kayako_get_case`: Get a case. Fetch one case (conversation) by id: subject, requester, assignee, status, priority, type, SLA metrics, custom fields, last post preview. Use include (e.g. 'user,case\_status,case\_priority,team') to expand references and fields='+tags' for tags.
- `kayako_list_case_posts`: List a case's posts. Read a case's timeline: customer messages, agent replies and internal notes (newest first). By default activities are excluded; filters='NOTES' for internal notes only, 'MESSAGES' for messages, 'ALL' to include activities. Paginate with before\_id / after\_id (one at a time).
- `kayako_list_channels`: List reply channels. List the channels (MAIL mailbox, TWITTER, FACEBOOK, NOTE) usable for a reply on an existing case (pass case\_id) or for a new case (omit case\_id; optionally pass the requester's user\_id). A channel's account.id is the channel\_id to pass to kayako\_reply\_to\_case / kayako\_create\_case.
- `kayako_list_case_options`: List case statuses, priorities or types. List the instance's case statuses (id, label, type), priorities (id, label, level) or types (id, label, type) — the ids needed for status\_id / priority\_id / type\_id when creating, updating or replying to a case.
- `kayako_search`: Search cases, users and organizations. Unified search across conversations (cases), users and organizations. Returns id, title, snippet, relevance and resource type; pass fields='\*' to get each full resource inline. Max 30 results.
- `kayako_list_users`: List users. List users (customers, collaborators, agents, admins), newest first, optionally by role type or specific ids. To find a user by email or name use kayako\_search.
- `kayako_get_user`: Get a user. Fetch one user by id: name, role, organization, teams, identities (emails, phones, social), custom fields. include='identity\_email,organization' expands references.
- `kayako_list_organizations`: List organizations. List customer organizations (name, domains, phone, custom fields), oldest first. To find one by name use kayako\_search with resources=\['ORGANIZATIONS'\].
- `kayako_list_organization_cases`: List an organization's cases. List the cases (conversations) raised by members of one organization, newest-updated first.
- `kayako_list_teams`: List teams. List agent teams (id, title, member count) — the ids for assigned\_team\_id.
- `kayako_list_roles`: List roles. List user roles (id, title, type OWNER/ADMIN/AGENT/COLLABORATOR/CUSTOMER) — the role\_id needed by kayako\_create\_user.
- `kayako_list_articles`: List help-center articles. List knowledge-base articles, optionally by section, tags, or PUBLISHED / PINNED. Titles and contents are locale references unless include='locale\_field'.
- `kayako_get_article`: Get a help-center article. Fetch one knowledge-base article with its localized titles and contents expanded (include defaults to 'locale\_field'), status, section, tags, votes and help-center URL.
- `kayako_search_help_center`: Search the help center. Search the help center's articles and/or public conversations. Returns references (e.g. {id, resource\_type: 'article'}); read an article with kayako\_get\_article.

### Changes data (5)

- `kayako_create_case`: Create a case. WRITE: open a new case (conversation) for a requester. channel MAIL sends the first message to the customer by email from the mailbox given as channel\_id; channel NOTE creates it with an internal note and emails nobody. Get channel ids from kayako\_list\_channels and status/priority/type ids from kayako\_list\_case\_options.
- `kayako_update_case`: Update a case. WRITE: change a case's subject, requester, assignee (team/agent), status, priority, type, brand, form, tags or custom fields. Sends nothing to the customer. `tags` sets the case's tag list (use kayako\_add\_case\_tags to append). Trashing is deliberately not exposed.
- `kayako_reply_to_case`: Reply to a case or add an internal note. WRITE: add a post to a case. channel NOTE adds an INTERNAL note visible only to agents (no channel\_id needed). channel MAIL/TWITTER/FACEBOOK sends a PUBLIC reply to the customer — get channel\_id from kayako\_list\_channels with case\_id. Can also set status/priority/assignee in the same call.
- `kayako_add_case_tags`: Add tags to a case. WRITE: add tags to a case, keeping its existing tags.
- `kayako_create_user`: Create a user. WRITE: create a user — typically a CUSTOMER to use as requester\_id on a new case. role\_id comes from kayako\_list\_roles. Collaborator/agent/admin roles also require email and team\_ids. No password is set by this tool.

### Your UsefulAPI plan (4)

- `kayako_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kayako_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kayako tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kayako_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kayako (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kayako_cancel_subscription`: Cancel the paid plan. Cancel every paid Kayako subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kayako\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kayako in Claude or ChatGPT?

List open cases and who is assigned to them. Read a case timeline and summarize it. Find all cases of a customer organization. Find help-center articles for an answer. Create a customer user, or create or update a case. Add an internal note or reply, and set status. See [what you can do](https://usefulapi.io/kayako/#uses) for the details.

### Is this an official Kayako product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kayako. The server calls the Kayako API with your own Kayako access, so it sees only the data that your account can see.

### How do I connect Kayako to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kayako by UsefulAPI** and the URL `https://kayako.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kayako instance**, **Agent email** and **Password**. Then turn on **Kayako by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kayako https://kayako.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kayako/#connect).

### How do I connect Kayako to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kayako by UsefulAPI** and the URL `https://kayako.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kayako instance**, **Agent email** and **Password**. Then install **Kayako by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kayako MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kayako instance**, **Agent email** and **Password**. See [Before you connect](https://usefulapi.io/kayako/#setup) for where to find them.

### Do I put my Kayako key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kayako instance**, **Agent email** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kayako credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kayako API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kayako.

### Can the AI change my Kayako data?

Yes, if you approve it. 5 of the 21 Kayako tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kayako_usage_status` is free). They do not change the limits of the Kayako API, which still apply. Each subscription covers this Kayako server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kayako_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kayako_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kayako_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kayako tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kayako_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kayako MCP server page](https://usefulapi.io/kayako/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
