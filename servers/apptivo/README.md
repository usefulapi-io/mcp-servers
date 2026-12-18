# Apptivo MCP server

> Search customers, leads and records; create or update records and delete customers in Apptivo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Apptivo).

- Server URL: https://apptivo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/apptivo/

## Connect Apptivo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Apptivo by UsefulAPI, URL https://apptivo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Apptivo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fapptivo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http apptivo https://apptivo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install apptivo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Apptivo by UsefulAPI' https://apptivo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add apptivo --url https://apptivo.usefulapi.io/mcp`, then `codex mcp login apptivo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Apptivo by UsefulAPI, URL https://apptivo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Apptivo by UsefulAPI, URL https://apptivo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://apptivo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Apptivo API key** and **Apptivo access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in Apptivo → **Business Settings → API Access** (Premium or Ultimate plan). Regenerating the keys there stops this connection until you connect again. Your keys are used only to call the Apptivo API on your behalf; they are never shown to anyone.

## Example requests

- Find the customer named Acme Corporation.
- Which leads have the email address jane@example.com?
- Show the 20 newest customers.
- Update the phone number of this customer record to +1 555 0100.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Apptivo server only.

## Tools (12)

### Read only (5)

- `apptivo_get_config`: Get app configuration. Configuration of one Apptivo app: statuses, types, priorities, sources, assignees, phone/email/address types and the field layout (webLayout). Read this BEFORE creating or updating a record: the ids and names in a record come from here. Large parts are listed by name and size; ask for one with `part`. getConfigData.
- `apptivo_list_customers`: List customers. List customers (accounts), sorted by name, a page at a time. Optionally only names that start with one letter. getAll on the customers app.
- `apptivo_search_customers`: Search customers by text. Global text search over customers (accounts). For field-specific filters use apptivo\_search\_records. getAllBySearchText on the customers app.
- `apptivo_search_records`: Search records by fields. Advanced search in customers, contacts, leads or opportunities. `search_data` is a JSON object of field filters, for example {"customerName":"ABC"} (customers), {"lastName":"Smith"} (contacts), {"opportunityName":"Renewal"} (opportunities). Field names come from apptivo\_get\_config (webLayout). An empty object lists records without a filter. getAllByAdvancedSearch.
- `apptivo_find_leads_by_email`: Find leads by email. Find leads that have an email address (the vendor's documented "Search Leads by Email ID"). getAllByAdvancedSearch on the leads app.

### Changes data (3)

- `apptivo_create_record`: Create a record. Create ONE new record in customers, contacts, leads, opportunities or cases. NOT idempotent: a second call creates a duplicate, so do not repeat it, and if the reply is an error or unclear, search first. `data` is the record JSON in the shape Apptivo documents for the app; take names and ids (status, type, assignee) from apptivo\_get\_config. Ask the user before creating. save.
- `apptivo_update_record`: Update a record. Update ONE existing record in customers, contacts, leads, opportunities or cases. CHANGES DATA that cannot be restored by this server. `data` is the record JSON with the new values (take the record from a search reply and change fields in it); `attribute_names` lists the fields that changed. Do not repeat the call if the reply is unclear: search for the record first. Ask the user before updating. update.
- `apptivo_delete_customer`: Delete a customer. DELETE ONE customer (account) by id. IRREVERSIBLE: this server cannot restore it, and it may remove related data. Do not repeat the call. Ask the user to confirm the customer's name and id first (find it with apptivo\_search\_customers). Returns numRowsDeleted. delete on the customers app.

### Your UsefulAPI plan (4)

- `apptivo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `apptivo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Apptivo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `apptivo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Apptivo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `apptivo_cancel_subscription`: Cancel the paid plan. Cancel every paid Apptivo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run apptivo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Apptivo in Claude or ChatGPT?

Find a customer or a lead by name or email. List customers in alphabetical order. Create a new lead or opportunity. Update the details of a customer record. Delete a duplicate customer. See [what you can do](https://usefulapi.io/apptivo/#uses) for the details.

### Is this an official Apptivo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Apptivo. The server calls the Apptivo API with your own Apptivo access, so it sees only the data that your account can see.

### How do I connect Apptivo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Apptivo by UsefulAPI** and the URL `https://apptivo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Apptivo API key** and **Apptivo access key**. Then turn on **Apptivo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http apptivo https://apptivo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/apptivo/#connect).

### How do I connect Apptivo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Apptivo by UsefulAPI** and the URL `https://apptivo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Apptivo API key** and **Apptivo access key**. Then install **Apptivo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Apptivo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Apptivo API key** and **Apptivo access key**. See [Before you connect](https://usefulapi.io/apptivo/#setup) for where to find them.

### Do I put my Apptivo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Apptivo API key** and **Apptivo access key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Apptivo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Apptivo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Apptivo.

### Can the AI change my Apptivo data?

Yes, if you approve it. 3 of the 8 Apptivo tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`apptivo_usage_status` is free). They do not change the limits of the Apptivo API, which still apply. Each subscription covers this Apptivo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `apptivo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `apptivo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `apptivo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Apptivo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `apptivo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Apptivo MCP server page](https://usefulapi.io/apptivo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
