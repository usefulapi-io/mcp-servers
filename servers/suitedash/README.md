# SuiteDash MCP server

> Read and update SuiteDash contacts, companies and projects; create leads and clients. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SuiteDash).

- Server URL: https://suitedash.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/suitedash/

## Connect SuiteDash to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SuiteDash by UsefulAPI, URL https://suitedash.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SuiteDash%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsuitedash.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http suitedash https://suitedash.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install suitedash@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SuiteDash by UsefulAPI' https://suitedash.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add suitedash --url https://suitedash.usefulapi.io/mcp`, then `codex mcp login suitedash`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SuiteDash by UsefulAPI, URL https://suitedash.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SuiteDash by UsefulAPI, URL https://suitedash.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://suitedash.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public ID** and **Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An account admin finds both in SuiteDash → **Integrations → Secure API** (create a Secret Key there if you have none). The pair acts with full API access to your account and counts against its monthly API-call quota. Your credentials are used only to call the SuiteDash API on your behalf; they are never shown to anyone.

## Example requests

- List the contacts created in the last 7 days and tell me which ones are still leads.
- Show everything SuiteDash has on the company Acme Corp, including custom fields.
- Create a Lead for Jane Doe (jane@example.com) and tag her 'webinar'.
- Which projects end this month, and what status are they in?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SuiteDash server only.

## Tools (20)

### Read only (10)

- `suitedash_list_contacts`: List contacts. List CRM contacts (leads, prospects, clients) 10 per page: name, emails, phones, role, tags, companies, address and custom fields. Filter by creation time and sort by name or creation date.
- `suitedash_get_contact`: Get contact. One CRM contact by UID or primary email, with companies, tags, address and custom fields.
- `suitedash_get_contact_fields`: Get contact field schema. The contact field schema of this account: every default and custom field with its type, whether it is required, and which actions (read/create/update) allow it. Custom fields appear under their UID: use these UIDs in custom\_fields.
- `suitedash_list_companies`: List companies. List CRM companies 10 per page (idle companies are not available): name, role, category, phones, website, address, tags, primary contact and custom fields. Filter by creation time and sort by name or creation date.
- `suitedash_get_company`: Get company. One CRM company by UID or exact name, with primary contact, category, tags, address and custom fields.
- `suitedash_get_company_fields`: Get company field schema. The company field schema of this account: every default and custom field (public, private and target custom fields under their UIDs) with type, required flag and the actions allowed.
- `suitedash_list_projects`: List projects. List projects 10 per page: name, status, start/end dates, due time. Filter by creation time and sort by name, creation, start or end date. Use suitedash\_get\_project for the client, team and economics.
- `suitedash_get_project`: Get project. One project with its description, client and secondary clients, teammates, team, leader, economics (estimated value, currency, sector) and custom fields. Find it by UID (default), exact name, a name fragment, or the most recent one.
- `suitedash_get_project_fields`: Get project field schema. The project field schema of this account: default and custom fields (under their UIDs) with type, required flag and allowed actions.
- `suitedash_list_worlds`: List worlds. List the account's Worlds (client groupings), 10 per page. Only available with the WORLDS Power-Up; otherwise SuiteDash answers 403.

### Changes data (6)

- `suitedash_create_contact`: Create contact. WRITE: create a CRM contact in SuiteDash. role and names are required; email is required except for a Lead. Optionally link the contact to a company by name (set create\_company\_if\_not\_exists to create it). If send\_welcome\_email is true SuiteDash EMAILS the contact a portal access invitation: leave it false unless the user asked for that.
- `suitedash_update_contact`: Update contact. WRITE: update fields of an existing CRM contact (found by UID or email); only the fields you pass change, and null clears a field. Tags and custom fields passed here replace the current values. If send\_welcome\_email is true SuiteDash EMAILS the contact a portal invitation (only if none was sent before): leave it unset unless the user asked.
- `suitedash_create_company`: Create company. WRITE: create a CRM company (name and role are required) with an optional primary contact. With create\_primary\_contact\_if\_not\_exists the primary contact is created from the given names/email when no contact has that email. If send\_welcome\_email is true SuiteDash EMAILS the primary contact a portal invitation: leave it false unless the user asked.
- `suitedash_update_company`: Update company. WRITE: update fields of an existing CRM company (found by UID or name); only the fields you pass change, and null clears a field. Tags and custom fields passed here replace the current values.
- `suitedash_update_project`: Update project. WRITE: update fields of an existing project (found by UID, name, name fragment or most recent); only the fields you pass change. The status must be one of the account's project statuses (see suitedash\_get\_project\_fields). The description and client text accept HTML.
- `suitedash_subscribe_to_marketing`: Subscribe contacts to marketing audiences. WRITE: subscribe people (by email) to one or more marketing audiences (numeric audience ids from SuiteDash \> Marketing). Unknown emails may be created as marketing contacts. This enrolls real people in email marketing and can start campaigns or automations tied to those audiences: only do it for people who have consented, and only when the user asked. The reply holds the outcome per person.

### Your UsefulAPI plan (4)

- `suitedash_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `suitedash_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SuiteDash tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `suitedash_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SuiteDash (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `suitedash_cancel_subscription`: Cancel the paid plan. Cancel every paid SuiteDash subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run suitedash\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SuiteDash in Claude or ChatGPT?

Find contacts created lately and see who is still a lead. See everything about a company. Check projects, their status and dates. Create a lead, client or company. Update a contact, company or project. Subscribe people to marketing audiences. See [what you can do](https://usefulapi.io/suitedash/#uses) for the details.

### Is this an official SuiteDash product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SuiteDash. The server calls the SuiteDash API with your own SuiteDash access, so it sees only the data that your account can see.

### How do I connect SuiteDash to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SuiteDash by UsefulAPI** and the URL `https://suitedash.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Public ID** and **Secret Key**. Then turn on **SuiteDash by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http suitedash https://suitedash.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/suitedash/#connect).

### How do I connect SuiteDash to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SuiteDash by UsefulAPI** and the URL `https://suitedash.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Public ID** and **Secret Key**. Then install **SuiteDash by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SuiteDash MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Public ID** and **Secret Key**. See [Before you connect](https://usefulapi.io/suitedash/#setup) for where to find them.

### Do I put my SuiteDash key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Public ID** and **Secret Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SuiteDash credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SuiteDash API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SuiteDash.

### Can the AI change my SuiteDash data?

Yes, if you approve it. 6 of the 16 SuiteDash tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`suitedash_usage_status` is free). They do not change the limits of the SuiteDash API, which still apply. Each subscription covers this SuiteDash server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `suitedash_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `suitedash_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `suitedash_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SuiteDash tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `suitedash_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SuiteDash MCP server page](https://usefulapi.io/suitedash/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
