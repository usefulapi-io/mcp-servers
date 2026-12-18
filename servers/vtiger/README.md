# Vtiger MCP server

> Search, read, create and update Vtiger CRM leads, contacts, deals, cases and more; tag records. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vtiger).

- Server URL: https://vtiger.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vtiger/

## Connect Vtiger to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vtiger by UsefulAPI, URL https://vtiger.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vtiger%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvtiger.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vtiger https://vtiger.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vtiger@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vtiger by UsefulAPI' https://vtiger.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vtiger --url https://vtiger.usefulapi.io/mcp`, then `codex mcp login vtiger`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vtiger by UsefulAPI, URL https://vtiger.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vtiger by UsefulAPI, URL https://vtiger.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vtiger.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vtiger CRM address**, **Username** and **Access Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The address is the one in your browser when you use the CRM, for example **acme.od2.vtiger.com** (Vtiger Cloud). In the CRM open your profile menu → **My Preferences** and copy the **Access Key**. The key acts with that user's permissions and record visibility. Your credentials are used only to call the Vtiger API on your behalf; they are never shown to anyone.

## Example requests

- Which leads are marked Hot and who owns them?
- Find the contact with the email jane@example.com and show her open deals.
- How many open cases do we have for Acme Corp?
- Create a lead for John Smith at Globex and tag it webinar-2026.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Vtiger server only.

## Tools (17)

### Read only (10)

- `vtiger_get_me`: Get the connected user. The Vtiger user the credentials belong to (id, user name, name, email).
- `vtiger_list_modules`: List modules. The CRM modules this user can access (Leads, Contacts, Accounts, Potentials, Cases, ...) with label and whether each holds records.
- `vtiger_describe_module`: Describe a module. A module's fields (name, label, type, mandatory, editable, reference targets, picklist values) and whether it can be created, updated or deleted. Read this before creating or filtering.
- `vtiger_list_records`: List or search records. Records of one module, optionally filtered (all filters AND-ed), sorted and paged. Builds a SELECT for GET /query. The vendor returns at most 100 records per call; pass next\_offset as offset for the next page. Name the fields you need: a full record has 100+ fields.
- `vtiger_count_records`: Count records. How many records of a module match the filters (same filters as vtiger\_list\_records). GET /query with count(\*).
- `vtiger_query`: Run a SELECT query. Run your own read-only query: SELECT \<fields|\*|count(\*)\> FROM \<Module\> \[WHERE ...\] \[ORDER BY ...\] \[LIMIT offset,count\]. One module only, no joins, no grouping brackets; at most 100 records per call. Only SELECT is accepted.
- `vtiger_get_record`: Get a record. One record with all its fields, by id (for example 4x2063).
- `vtiger_lookup`: Find records by email or phone. Find records in one or more modules by an exact email address or phone number.
- `vtiger_list_related_modules`: List related modules. The modules a module can be related to (for example Accounts relate to Contacts, Potentials, Cases, Documents).
- `vtiger_get_tags`: Get a record's tags. The tags on one record.

### Changes data (3)

- `vtiger_create_record`: Create a record. WRITE: create one record in a module (a lead, contact, account, deal, case, ...). Send every mandatory field (vtiger\_describe\_module lists them; assigned\_user\_id is usually mandatory, use the id from vtiger\_get\_me). Returns the new record. POST /create. Not retried.
- `vtiger_update_record`: Update fields of a record. WRITE: change only the named fields of an existing record (the vendor's revise call; other fields stay as they are). Returns the updated record. POST /revise. Not retried.
- `vtiger_add_tags`: Add tags to a record. WRITE: add tags to one record (existing tags stay). POST /tags\_add. Not retried.

### Your UsefulAPI plan (4)

- `vtiger_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vtiger_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vtiger tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vtiger_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vtiger (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vtiger_cancel_subscription`: Cancel the paid plan. Cancel every paid Vtiger subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vtiger\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vtiger in Claude or ChatGPT?

Review leads by rating or owner. Find a customer by email or phone. Report on open deals and cases. Add a lead and tag it. Update records after a call. See [what you can do](https://usefulapi.io/vtiger/#uses) for the details.

### Is this an official Vtiger product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vtiger. The server calls the Vtiger API with your own Vtiger access, so it sees only the data that your account can see.

### How do I connect Vtiger to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vtiger by UsefulAPI** and the URL `https://vtiger.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vtiger CRM address**, **Username** and **Access Key**. Then turn on **Vtiger by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vtiger https://vtiger.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vtiger/#connect).

### How do I connect Vtiger to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vtiger by UsefulAPI** and the URL `https://vtiger.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vtiger CRM address**, **Username** and **Access Key**. Then install **Vtiger by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vtiger MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vtiger CRM address**, **Username** and **Access Key**. See [Before you connect](https://usefulapi.io/vtiger/#setup) for where to find them.

### Do I put my Vtiger key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vtiger CRM address**, **Username** and **Access Key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vtiger credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vtiger API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vtiger.

### Can the AI change my Vtiger data?

Yes, if you approve it. 3 of the 13 Vtiger tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vtiger_usage_status` is free). They do not change the limits of the Vtiger API, which still apply. Each subscription covers this Vtiger server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vtiger_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vtiger_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vtiger_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vtiger tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vtiger_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vtiger MCP server page](https://usefulapi.io/vtiger/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
