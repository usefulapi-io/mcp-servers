# Proposify MCP server

> Read templates and documents, create and edit proposals, clients and companies in Proposify. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Proposify).

- Server URL: https://proposify.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/proposify/

## Connect Proposify to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Proposify by UsefulAPI, URL https://proposify.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Proposify%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fproposify.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http proposify https://proposify.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install proposify@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Proposify by UsefulAPI' https://proposify.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add proposify --url https://proposify.usefulapi.io/mcp`, then `codex mcp login proposify`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Proposify by UsefulAPI, URL https://proposify.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Proposify by UsefulAPI, URL https://proposify.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://proposify.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Proposify app's client ID and secret, then sign in with your Proposify account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the client in Proposify under **Settings \> Connect API** (an account admin; the API is part of the Business plan; one connection per account). Enter the redirect URI **https://proposify.usefulapi.io/callback**. If the form asks for scopes, select all of them. Then enter the client ID and secret on the login page. The secret is stored encrypted and is used only to sign you in and refresh your Proposify access.

This server reads your templates, users, companies, clients and documents. It can create and edit companies, clients and documents, add sections and custom fields, and archive or unarchive documents, when you ask it to. It never deletes anything and never sends a document to a client. It can see only what your Proposify user can see. You can revoke access any time in Proposify.

## Example requests

- List the proposal templates of my Proposify account.
- Which of my documents are archived?
- Create a client Jane Doe at the company Acme Ltd.
- Archive the proposal named Q4 website redesign.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Proposify server only.

## Tools (21)

### Read only (7)

- `proposify_list_templates`: List templates. The account's proposal templates: id and name. Use the id as fromTemplateId in proposify\_create\_document.
- `proposify_list_users`: List users. The users of the account: id, email, first name, last name and title.
- `proposify_list_companies`: List companies. The account's companies (client organisations). Filter by id or name.
- `proposify_list_clients`: List clients. The account's clients (people): id, company, name, email. Filter by id, company, name or email.
- `proposify_list_documents`: List documents or templates. The v3 documents or templates of the account, with their ids, names, status and dates.
- `proposify_get_document`: Get a document. One v3 document by id: name, status, locked flag, dates, creator, last editor and its content data.
- `proposify_list_sections`: List content-library sections. The sections of the content library (reusable blocks): id, name, sort order and path. Use the id as section\_id in proposify\_add\_document\_section.

### Changes data (10)

- `proposify_create_company`: Create a company. WRITE: creates a company (a client organisation) in the account. Creates a record; it does not check for duplicates.
- `proposify_update_company`: Update a company. WRITE: changes a company's name or address. Only the fields you give are sent.
- `proposify_create_client`: Create a client. WRITE: creates a client (a person) in the account, optionally inside a company. Creates a record; it does not check for duplicates.
- `proposify_update_client`: Update a client. WRITE: changes a client's name, contact details, company or address. Only the fields you give are sent.
- `proposify_create_document`: Create a document. WRITE: creates a v3 document (a proposal) with the given name, optionally from a template. It does not send the document to anyone.
- `proposify_update_document`: Update a document. WRITE: changes a v3 document's name, folder or expiry date. It cannot delete or unlock a document. Only the fields you give are sent.
- `proposify_add_document_section`: Add a section to a document. WRITE: adds a content-library section to a document, optionally at a given position.
- `proposify_set_document_custom_fields`: Set a document's custom fields. WRITE: sets or changes custom field values on a document (by field name). Other custom fields are kept.
- `proposify_archive_document`: Archive a document. WRITE: archives a document (it leaves the active list). proposify\_unarchive\_document brings it back.
- `proposify_unarchive_document`: Unarchive a document. WRITE: brings an archived document back to the active list.

### Your UsefulAPI plan (4)

- `proposify_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `proposify_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Proposify tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `proposify_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Proposify (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `proposify_cancel_subscription`: Cancel the paid plan. Cancel every paid Proposify subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run proposify\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Proposify in Claude or ChatGPT?

Start a proposal from a template. Review the documents and their status. Add a client to a company. Add a reusable section to a proposal. Archive a finished proposal. Set custom fields on a document. See [what you can do](https://usefulapi.io/proposify/#uses) for the details.

### Is this an official Proposify product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Proposify. The server calls the Proposify API with your own Proposify access, so it sees only the data that your account can see.

### How do I connect Proposify to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Proposify by UsefulAPI** and the URL `https://proposify.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Proposify** app's client ID and secret, then sign in and approve the access. Then turn on **Proposify by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http proposify https://proposify.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/proposify/#connect).

### How do I connect Proposify to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Proposify by UsefulAPI** and the URL `https://proposify.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Proposify** app's client ID and secret, then sign in and approve the access. Then install **Proposify by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Proposify MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Proposify API app (see [Before you connect](https://usefulapi.io/proposify/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Proposify account with API access and your own Proposify API app (its client ID and secret). See [Before you connect](https://usefulapi.io/proposify/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Proposify app's client ID and secret, then sign in with your Proposify account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Proposify credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Proposify API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Proposify at any time.

### Can the AI change my Proposify data?

Yes, if you approve it. 10 of the 17 Proposify tools can create or change data. The other 7 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`proposify_usage_status` is free). They do not change the limits of the Proposify API, which still apply. Each subscription covers this Proposify server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `proposify_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `proposify_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `proposify_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Proposify tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `proposify_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Proposify MCP server page](https://usefulapi.io/proposify/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
