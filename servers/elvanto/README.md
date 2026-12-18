# Elvanto MCP server

> Look up people, groups, service rosters, songs, follow-up flows and giving in Elvanto. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Elvanto).

- Server URL: https://elvanto.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/elvanto/

## Connect Elvanto to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Elvanto by UsefulAPI, URL https://elvanto.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Elvanto%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Felvanto.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http elvanto https://elvanto.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install elvanto@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Elvanto by UsefulAPI' https://elvanto.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add elvanto --url https://elvanto.usefulapi.io/mcp`, then `codex mcp login elvanto`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Elvanto by UsefulAPI, URL https://elvanto.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Elvanto by UsefulAPI, URL https://elvanto.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://elvanto.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elvanto API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Elvanto → **Settings → Account Settings → API** → **API Key** (administrators only). The key has admin-level access to your account; it is used only to call the Elvanto API on your behalf and to derive a private account id, and is never shown to anyone.

## Example requests

- Who is rostered as a volunteer for this Sunday's service?
- Who is currently in the first-time guest follow-up flow, and at which step?
- How much giving did we receive last month?
- What small groups do we have, and when does each one meet?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Elvanto server only.

## Tools (27)

### Read only (18)

- `elvanto_list_people`: List people. List people in the church database, optionally filtered by category and by suspended / contact / archived status. Paginated (the response carries page, per\_page, total). Elvanto: people/getAll.
- `elvanto_search_people`: Search people. Find people matching field values, e.g. {"email":"john@example.com"} or {"lastname":"Smith","volunteer":"yes"}. Searchable keys: firstname, preferred\_name, lastname, email, phone, mobile, category\_id, archived, contact, deceased, volunteer, gender, birthday, anniversary, marital\_status, school\_grade, security\_code, receipt\_name, giving\_number, groups, date\_added / date\_modified / last\_login (UTC, yyyy-mm-dd or yyyy-mm-dd hh:mm:ss; matched as on-or-after), and custom\_\<field id\>. Use only one of archived / contact / deceased at a time. Elvanto: people/search.
- `elvanto_get_person`: Get one person. Fetch one person by id, optionally with extra fields (birthday, addresses, departments, locations, family, custom fields...). Elvanto: people/getInfo.
- `elvanto_list_people_categories`: List people categories. List the people categories (e.g. New People, Church Members, Inactive) with their ids. Elvanto: people/categories/getAll.
- `elvanto_list_custom_fields`: List custom person fields. List the church's custom person fields (id, name, type and allowed values). Use the id as custom\_\<id\> in fields / search. Elvanto: people/customFields/getAll.
- `elvanto_list_groups`: List groups. List small groups / ministries with meeting day, time, place and frequency; add fields=\["people"\] to include members and leaders. Elvanto: groups/getAll.
- `elvanto_get_group`: Get one group. Fetch one group by id, optionally with its members (fields=\["people"\]). Elvanto: groups/getInfo.
- `elvanto_list_services`: List services. List services (upcoming by default). Add fields such as volunteers (the roster), plans (order of service) and songs to answer 'who is serving Sunday?' or 'what are we singing?'. Elvanto: services/getAll.
- `elvanto_get_service`: Get one service. Fetch one service by id with optional detail: service/rehearsal times, plan (order of service), volunteers roster, songs, files, notes. Elvanto: services/getInfo.
- `elvanto_list_songs`: List songs. List or search the song library by title, artist or lyrics (with CCLI number, categories and locations). Elvanto: songs/getAll.
- `elvanto_list_song_arrangements`: List a song's arrangements. List the arrangements of one song — sequence, BPM, keys, lyrics and chord chart (optionally transposed). Elvanto: songs/arrangements/getAll.
- `elvanto_list_calendars`: List calendars. List the church's calendars with their ids. Elvanto: calendar/getAll.
- `elvanto_list_calendar_events`: List calendar events. List calendar events between two dates, optionally for specific calendars (use "services" as a calendar to include services). At most 100 events per page; fields without a value (null or empty) are left out of each event. Elvanto: calendar/events/getAll.
- `elvanto_list_people_flows`: List people flows. List people flows — the church's follow-up pipelines (e.g. First Time Guest Follow Up) — with their steps and admins. Elvanto: peopleFlows/getAll.
- `elvanto_list_people_flow_steps`: List a people flow's steps. List the steps of one people flow with descriptions, instructions, due rules and admins. Elvanto: peopleFlows/steps/getAll.
- `elvanto_list_people_flow_step_people`: List people in a flow step. List the people currently in one people-flow step, with status, due date and assigned admin — e.g. who still needs a follow-up call. Not paginated. Elvanto: peopleFlows/steps/people.
- `elvanto_list_financial_categories`: List financial categories. List giving / chart-of-accounts categories (funds) with ids; status 1 = active, 0 = archived. Elvanto: financial/categories/getAll.
- `elvanto_list_transactions`: List giving transactions. List giving transactions between two dates, optionally for one fund — donor, date, method, batch and per-fund amounts. Read-only: this server never writes financial records. Elvanto: financial/transactions/getAll.

### Changes data (5)

- `elvanto_create_person`: Create a person. Add a new person to the church database (e.g. a first-time guest). Returns the new person id and family id. Does not create a login. Elvanto: people/create.
- `elvanto_update_person`: Update a person. Edit an existing person's details — name, contact info, category, flags, family, or extra fields. Only the fields you pass change. Cannot touch username, password or login status. Elvanto: people/edit.
- `elvanto_add_person_to_group`: Add a person to a group. Add a person to a group, optionally as Leader or Assistant Leader. Undoable by removing them from the group in Elvanto. Elvanto: groups/addPerson.
- `elvanto_add_person_to_flow_step`: Add a person to a people-flow step. Put a person into a people-flow step (e.g. start a new guest's follow-up), optionally assigning a step admin. Elvanto: peopleFlows/steps/addPerson.
- `elvanto_create_calendar_event`: Create a calendar event. Create an event on a calendar, optionally repeating. Times are 24-hour GMT. Use status "draft" to stage it unpublished. Elvanto: calendar/events/create.

### Your UsefulAPI plan (4)

- `elvanto_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `elvanto_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Elvanto tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `elvanto_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Elvanto (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `elvanto_cancel_subscription`: Cancel the paid plan. Cancel every paid Elvanto subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run elvanto\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Elvanto in Claude or ChatGPT?

Review service rosters, plans and songs. Find people by name, email or flag. See who is waiting in a follow-up flow. Look up small groups and calendar events. Add a guest to a follow-up flow or small group. Review giving transactions by fund. See [what you can do](https://usefulapi.io/elvanto/#uses) for the details.

### Is this an official Elvanto product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Elvanto. The server calls the Elvanto API with your own Elvanto access, so it sees only the data that your account can see.

### How do I connect Elvanto to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Elvanto by UsefulAPI** and the URL `https://elvanto.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Elvanto API key**. Then turn on **Elvanto by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http elvanto https://elvanto.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/elvanto/#connect).

### How do I connect Elvanto to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Elvanto by UsefulAPI** and the URL `https://elvanto.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Elvanto API key**. Then install **Elvanto by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Elvanto MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Elvanto API key**. See [Before you connect](https://usefulapi.io/elvanto/#setup) for where to find it.

### Do I put my Elvanto key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elvanto API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Elvanto credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Elvanto API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Elvanto.

### Can the AI change my Elvanto data?

Yes, if you approve it. 5 of the 23 Elvanto tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`elvanto_usage_status` is free). They do not change the limits of the Elvanto API, which still apply. Each subscription covers this Elvanto server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `elvanto_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `elvanto_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `elvanto_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Elvanto tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `elvanto_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Elvanto MCP server page](https://usefulapi.io/elvanto/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
