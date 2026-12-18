# Insightly MCP server

> Read and write Insightly contacts, organisations, leads, opportunities, tasks and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Insightly).

- Server URL: https://insightly.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/insightly/

## Connect Insightly to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Insightly by UsefulAPI, URL https://insightly.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Insightly%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finsightly.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http insightly https://insightly.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install insightly@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Insightly by UsefulAPI' https://insightly.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add insightly --url https://insightly.usefulapi.io/mcp`, then `codex mcp login insightly`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Insightly by UsefulAPI, URL https://insightly.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Insightly by UsefulAPI, URL https://insightly.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://insightly.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Insightly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Both are in Insightly → your avatar → **User Settings → API**: copy the **API key**, and read the pod from the **API URL** shown there (e.g. `https://api.**eu1**.insightly.com` → `eu1`). Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which opportunities are open and what are they worth in total?
- Show the leads that have been updated since the start of this month.
- Show the notes and tasks on the organisation Acme Ltd.
- Create a task 'Follow up with Acme Ltd' for the owner.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Insightly server only.

## Tools (25)

### Read only (10)

- `insightly_get_current_user`: Get the current user. Fetch the user the API key belongs to (USER\_ID, name, email, admin flag). A cheap way to confirm the key and pod are right, and to get your own id for owner fields.
- `insightly_list_users`: List users. List the users in the Insightly instance — needed to resolve OWNER\_USER\_ID / RESPONSIBLE\_USER\_ID.
- `insightly_list_records`: List or search records. List records of one type — Contacts, Organisations, Leads, Opportunities, Projects, Tasks, Events or Notes — optionally filtered by one field value and/or last-updated time. With field\_name + field\_value (both required together) or updated\_after\_utc this uses GET /\<Object\>/Search; otherwise GET /\<Object\>. Field names are Insightly's UPPER\_SNAKE names, e.g. EMAIL\_ADDRESS, LAST\_NAME, ORGANISATION\_NAME, OPPORTUNITY\_STATE, LEAD\_RATING, or a custom field such as Industry\_\_c.
- `insightly_get_record`: Get one record. Fetch a single Contact, Organisation, Lead, Opportunity, Project, Task, Event or Note by id, with its custom fields, tags and links.
- `insightly_list_record_activity`: List a record's notes, tasks or events. List the Notes, Tasks or Events attached to one Contact, Organisation, Lead, Opportunity or Project — the activity history of that record. Insightly: GET /\<Object\>/{id}/Notes | Tasks | Events.
- `insightly_search_by_tag`: Find records by tag. List Contacts, Organisations, Leads, Opportunities or Projects carrying a tag.
- `insightly_list_pipelines`: List pipelines. List the sales and project pipelines (PIPELINE\_ID, name, whether for opportunities or projects).
- `insightly_list_pipeline_stages`: List pipeline stages. List every pipeline stage (STAGE\_ID, PIPELINE\_ID, name, order) — map an opportunity's or project's STAGE\_ID to a stage name.
- `insightly_list_lead_statuses`: List lead statuses. List the lead statuses defined in the instance (LEAD\_STATUS\_ID, name, type).
- `insightly_list_lead_sources`: List lead sources. List the lead sources defined in the instance (LEAD\_SOURCE\_ID, name).

### Changes data (11)

- `insightly_create_contact`: Create a contact. Create a contact (first\_name is required).
- `insightly_update_contact`: Update a contact. Update a contact. Only the fields you pass are changed (v3.1 partial update). Insightly: PUT /Contacts with CONTACT\_ID.
- `insightly_create_organisation`: Create an organisation. Create an organisation (company).
- `insightly_update_organisation`: Update an organisation. Update an organisation. Only the fields you pass are changed. Insightly: PUT /Organisations with ORGANISATION\_ID.
- `insightly_create_lead`: Create a lead. Create a lead (last\_name is required). Insightly's schema also marks lead\_status\_id and lead\_source\_id as required — get valid ids from insightly\_list\_lead\_statuses / insightly\_list\_lead\_sources.
- `insightly_update_lead`: Update a lead. Update a lead. Only the fields you pass are changed. Insightly: PUT /Leads with LEAD\_ID.
- `insightly_create_opportunity`: Create an opportunity. Create a sales opportunity (opportunity\_name is required).
- `insightly_update_opportunity`: Update an opportunity. Update an opportunity's value, probability, dates, owner or details. Only the fields you pass are changed. Insightly: PUT /Opportunities with OPPORTUNITY\_ID.
- `insightly_create_task`: Create a task. Create a task (title is required). Insightly requires OWNER\_USER\_ID and COMPLETED on a task: if owner\_user\_id is omitted it is filled with the API key's own user (via GET /Users/Me), and completed defaults to false.
- `insightly_update_task`: Update a task. Update a task — mark it completed, change due date, status, assignee or details. Only the fields you pass are changed. Insightly: PUT /Tasks with TASK\_ID.
- `insightly_add_note`: Add a note to a record. Add a note (title + body) to a Contact, Organisation, Lead, Opportunity or Project.

### Your UsefulAPI plan (4)

- `insightly_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `insightly_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Insightly tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `insightly_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Insightly (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `insightly_cancel_subscription`: Cancel the paid plan. Cancel every paid Insightly subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run insightly\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Insightly in Claude or ChatGPT?

List open opportunities and their total value. Find leads updated since a date. Review a record's notes, tasks and events. Find records by tag. Add a lead or a contact. Create a task or note, or update a deal. See [what you can do](https://usefulapi.io/insightly/#uses) for the details.

### Is this an official Insightly product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Insightly. The server calls the Insightly API with your own Insightly access, so it sees only the data that your account can see.

### How do I connect Insightly to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Insightly by UsefulAPI** and the URL `https://insightly.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Insightly API key**. Then turn on **Insightly by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http insightly https://insightly.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/insightly/#connect).

### How do I connect Insightly to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Insightly by UsefulAPI** and the URL `https://insightly.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Insightly API key**. Then install **Insightly by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Insightly MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Insightly API key**. See [Before you connect](https://usefulapi.io/insightly/#setup) for where to find it.

### Do I put my Insightly key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Insightly API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Insightly credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Insightly API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Insightly.

### Can the AI change my Insightly data?

Yes, if you approve it. 11 of the 21 Insightly tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`insightly_usage_status` is free). They do not change the limits of the Insightly API, which still apply. Each subscription covers this Insightly server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `insightly_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `insightly_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `insightly_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Insightly tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `insightly_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Insightly MCP server page](https://usefulapi.io/insightly/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
