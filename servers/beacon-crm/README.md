# Beacon CRM MCP server

> Read and filter Beacon CRM records of any type; create, update, upsert, delete records; run exports. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Beacon CRM).

- Server URL: https://beacon-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/beacon-crm/

## Connect Beacon CRM to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Beacon CRM by UsefulAPI, URL https://beacon-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Beacon%20CRM%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbeacon-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http beacon-crm https://beacon-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install beacon-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Beacon CRM by UsefulAPI' https://beacon-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add beacon-crm --url https://beacon-crm.usefulapi.io/mcp`, then `codex mcp login beacon-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Beacon CRM by UsefulAPI, URL https://beacon-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Beacon CRM by UsefulAPI, URL https://beacon-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://beacon-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beacon account id** and **Beacon API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Beacon → **Settings → API keys → Create API key** (admins only; the API needs the Standard, Premium or Ultimate plan). The key is shown once. The account id is the number in the Beacon address bar after you log in. The key acts with your account's access, so changes it makes are real changes to your database. Your key is used only to call the Beacon API on your behalf; it is never shown to anyone.

## Example requests

- Which types of records do I have in my CRM?
- Find all people records added in the last 30 days.
- Show me the donations (payments) recorded this month.
- Add a new person called Jane Smith with the email jane.smith@example.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Beacon CRM server only.

## Tools (15)

### Read only (6)

- `beaconcrm_list_record_types`: List record types and fields. List the record types of this Beacon account (people, organisations, payments, custom types, ...) with their fields (keys, types, options). Call this first: the keys are what the other tools take as `entity` and as field names.
- `beaconcrm_list_users`: List account users. List the users of the Beacon account (id, role, name, email). Use the inner user.id for 'link to a user' fields.
- `beaconcrm_list_records`: List records. List records of one type (for example person, organization, payment), one page at a time. Use beaconcrm\_filter\_records to search by field values.
- `beaconcrm_get_record`: Get record. One record by type and id, with all its fields.
- `beaconcrm_filter_records`: Filter records. Search records of one type with Beacon filter conditions (read-only; it uses POST because the filter is a body). Each condition is {"field", "operator", "value"}. Operators by field type: text == != starts\_with ends\_with contains not\_contains null not\_null; select (value is an array) contains not\_contains in not\_in null not\_null; number == != \> \< null not\_null; date date\_on date\_after date\_before date\_between (value e.g. "2026-01-01", "last\_month", or \["2026-01-01","2026-06-01"\]); checkbox == true; point-to-record (value is an array of ids) contains not\_contains. Location parts: address.city etc.; emails: emails.email. Conditions can nest as {"filter\_conditions": \[...\], "filter\_strictness": "all"|"any"}. Example: \[{"field":"emails.email","operator":"==","value":"a@b.org"}\].
- `beaconcrm_list_exports`: List exports. List recent export jobs with status, progress (100 = complete) and, when complete, a signed download url. Pass entity\_export\_id to check one job started by beaconcrm\_trigger\_export.

### Changes data (5)

- `beaconcrm_create_record`: Create record. WRITE: create ONE new record of the given type in the live Beacon database. Not idempotent: calling it twice creates two records (use beaconcrm\_upsert\_record to avoid duplicates). Beacon workflows may run as a result. Invalid field values are rejected with the rule that failed.
- `beaconcrm_update_record`: Update record. WRITE: change fields of ONE existing record. Only the fields you pass are changed; a select or reference field passed as an empty array \[\] is CLEARED, removing its existing values. The previous values are not kept by this tool. Beacon workflows may run as a result.
- `beaconcrm_upsert_record`: Create or update record by key field. WRITE: create a record, or update the existing one whose key field matches. `primary_field_key` names the field used to find the match (for example "emails" for a person, or "external\_id"); `fields` must contain a value for it. If a record matches it is UPDATED with the given fields (an empty array leaves an existing value untouched on upsert); otherwise a new record is created. Beacon workflows may run as a result.
- `beaconcrm_delete_record`: Delete record. WRITE, DESTRUCTIVE: delete ONE record. Beacon keeps deleted records as 'archived' (listable with archived=true), but this server has no restore tool, so treat the deletion as irreversible. Related data that depends on the record may be affected. It is sent once and never retried.
- `beaconcrm_trigger_export`: Start an export. WRITE: start an export job from an existing export template (created in Beacon). Returns the new export's id with status in\_progress; then poll beaconcrm\_list\_exports with that id until progress is 100 and it carries a download url. Each call starts another job.

### Your UsefulAPI plan (4)

- `beaconcrm_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `beaconcrm_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Beacon CRM tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `beaconcrm_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Beacon CRM (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `beaconcrm_cancel_subscription`: Cancel the paid plan. Cancel every paid Beacon CRM subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run beaconcrm\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Beacon CRM in Claude or ChatGPT?

Find supporters or payments that match conditions. Read a person, organisation or payment record. Add or update records, matching by a key field. Delete a record. Run an export and get its download link. See [what you can do](https://usefulapi.io/beacon-crm/#uses) for the details.

### Is this an official Beacon CRM product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Beacon CRM. The server calls the Beacon CRM API with your own Beacon CRM access, so it sees only the data that your account can see.

### How do I connect Beacon CRM to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Beacon CRM by UsefulAPI** and the URL `https://beacon-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Beacon account id** and **Beacon API key**. Then turn on **Beacon CRM by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http beacon-crm https://beacon-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/beacon-crm/#connect).

### How do I connect Beacon CRM to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Beacon CRM by UsefulAPI** and the URL `https://beacon-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Beacon account id** and **Beacon API key**. Then install **Beacon CRM by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Beacon CRM MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Beacon account id** and **Beacon API key**. See [Before you connect](https://usefulapi.io/beacon-crm/#setup) for where to find them.

### Do I put my Beacon CRM key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Beacon account id** and **Beacon API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Beacon CRM credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Beacon CRM API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Beacon CRM.

### Can the AI change my Beacon CRM data?

Yes, if you approve it. 5 of the 11 Beacon CRM tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`beaconcrm_usage_status` is free). They do not change the limits of the Beacon CRM API, which still apply. Each subscription covers this Beacon CRM server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `beaconcrm_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `beaconcrm_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `beaconcrm_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Beacon CRM tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `beaconcrm_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Beacon CRM MCP server page](https://usefulapi.io/beacon-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
