# Qualio MCP server

> Read documents, quality events, suppliers and training; create and update events in Qualio. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qualio).

- Server URL: https://qualio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qualio/

## Connect Qualio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qualio by UsefulAPI, URL https://qualio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qualio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqualio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qualio https://qualio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qualio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qualio by UsefulAPI' https://qualio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qualio --url https://qualio.usefulapi.io/mcp`, then `codex mcp login qualio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qualio by UsefulAPI, URL https://qualio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qualio by UsefulAPI, URL https://qualio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qualio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qualio Developer API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An admin creates it in Qualio → **Admin settings → Developer API tokens**. The token is used only to call the Qualio API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Show the open CAPAs and nonconformances assigned to me.
- Which documents are waiting for approval right now?
- Who is overdue on training for the current SOP revisions?
- List our approved suppliers and any that are still under review.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qualio server only.

## Tools (31)

### Read only (25)

- `qualio_get_me`: Get the current user. Return the id and name of the user who owns this API token. Call it first to find your own user id for owner filters.
- `qualio_list_users`: List users. List the users in the company.
- `qualio_get_user`: Get a user. Get one user by id.
- `qualio_list_groups`: List user groups. List the user groups in the company.
- `qualio_list_group_users`: List users in a group. List the users in one user group.
- `qualio_query_documents`: Query documents. Find documents by status (required), optionally by tag names or template code prefixes. Use it for 'what is approved', 'what is for review' and similar questions.
- `qualio_get_document`: Get a document. Get one document's metadata (title, status, owners, reviewers, approvers).
- `qualio_get_document_content`: Get document content. Get the sections and text of one document.
- `qualio_list_document_versions`: List document versions. List the versions of one document.
- `qualio_list_document_comments`: List document comments. List the review comments on one document.
- `qualio_list_document_templates`: List document templates. List the document templates the company can use.
- `qualio_query_events`: Query quality events. List quality events (CAPAs, nonconformances, complaints and similar) by status, optionally by owner user id or event template. For 'open CAPAs assigned to me', pass status 'open' and owner\_user\_id from qualio\_get\_me.
- `qualio_get_event`: Get a quality event. Get one quality event by its code (for example 'CAPA-12').
- `qualio_list_event_templates`: List event templates. List the quality event templates (types of events the company runs).
- `qualio_list_change_controls`: List change controls. List change controls, optionally by status.
- `qualio_get_change_control`: Get a change control. Get one change control by id.
- `qualio_list_change_requests`: List change requests. List change requests, optionally by status.
- `qualio_list_suppliers`: List suppliers. List suppliers, optionally by approval status (for example REVIEW\_PENDING or APPROVED).
- `qualio_get_supplier`: Get a supplier. Get one supplier by id.
- `qualio_list_frameworks`: List compliance frameworks. List compliance frameworks (for example ISO 13485 or FDA QMSR), optionally by status.
- `qualio_list_gaps`: List compliance gaps. List compliance gaps, optionally by framework, status (open, resolved, dismissed) or severity (high, medium, low).
- `qualio_query_training`: Query training assignments. List training assignments, optionally by document id, group id or status (due, overdue, complete). Use it for 'who is overdue on SOP X'.
- `qualio_get_training_stats`: Get company training statistics. Get company-wide training statistics over a period in days (-1 for all time).
- `qualio_query_audit_trail`: Query the audit trail. List the company audit trail (who did what, and when), filtered by user id and date range.
- `qualio_list_tags`: List tags. List the tags used to label documents and events.

### Changes data (2)

- `qualio_create_event`: Create a quality event. WRITE: create a new quality event from an event template. Creates a record that others see, so confirm the title and template first.
- `qualio_update_event`: Update a quality event. WRITE: change the title, description, owner, severity or probability of one quality event. Only the fields you pass change.

### Your UsefulAPI plan (4)

- `qualio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qualio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qualio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qualio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qualio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qualio_cancel_subscription`: Cancel the paid plan. Cancel every paid Qualio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qualio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qualio in Claude or ChatGPT?

See which documents wait for review. Track the open quality events you own. Check overdue training on SOP revisions. Review supplier approvals and compliance gaps. Open a quality event from a template. See [what you can do](https://usefulapi.io/qualio/#uses) for the details.

### Is this an official Qualio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qualio. The server calls the Qualio API with your own Qualio access, so it sees only the data that your account can see.

### How do I connect Qualio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qualio by UsefulAPI** and the URL `https://qualio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qualio Developer API token**. Then turn on **Qualio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qualio https://qualio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qualio/#connect).

### How do I connect Qualio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qualio by UsefulAPI** and the URL `https://qualio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qualio Developer API token**. Then install **Qualio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qualio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qualio Developer API token**. See [Before you connect](https://usefulapi.io/qualio/#setup) for where to find it.

### Do I put my Qualio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qualio Developer API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qualio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qualio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qualio.

### Can the AI change my Qualio data?

Yes, if you approve it. 2 of the 27 Qualio tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qualio_usage_status` is free). They do not change the limits of the Qualio API, which still apply. Each subscription covers this Qualio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qualio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qualio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qualio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qualio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qualio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qualio MCP server page](https://usefulapi.io/qualio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
