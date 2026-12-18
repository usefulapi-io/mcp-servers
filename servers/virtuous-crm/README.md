# Virtuous MCP server

> Search donors and contacts, giving history, notes and projects, and log notes, tags and gifts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Virtuous).

- Server URL: https://virtuous-crm.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/virtuous-crm/

## Connect Virtuous to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Virtuous by UsefulAPI, URL https://virtuous-crm.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Virtuous%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvirtuous-crm.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http virtuous-crm https://virtuous-crm.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install virtuous-crm@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Virtuous by UsefulAPI' https://virtuous-crm.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add virtuous-crm --url https://virtuous-crm.usefulapi.io/mcp`, then `codex mcp login virtuous-crm`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Virtuous by UsefulAPI, URL https://virtuous-crm.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Virtuous by UsefulAPI, URL https://virtuous-crm.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://virtuous-crm.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Virtuous API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create one in Virtuous → **Settings → API Keys** (the key acts with the permission group you assign it). Your key is used only to call the Virtuous API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Find the contact record for jane.smith@example.com and show her giving history.
- What gifts has the Smith household given us, and when?
- Which of our upcoming events have the most RSVPs?
- Add a note to Jane Smith's record: called to thank her for her gift.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Virtuous server only.

## Tools (27)

### Read only (18)

- `virtuous_get_current_organization`: Get the current organization. Fetch the Virtuous organization this API key acts in — its name, time zone and culture, and whether the key's user is an administrator. A cheap way to confirm the key works.
- `virtuous_search`: Global search. Full-text search across contacts, individuals and entities (campaigns, projects, segments, tags) — the same search as the Virtuous search bar. Returns hits with highlights, grouped by kind.
- `virtuous_search_contacts`: Search contacts. Find contacts whose name, email, phone or address fully or partially matches a search string. Returns id, name, contact type, email, phone and address per match.
- `virtuous_get_contact`: Get a contact. Fetch one contact (household, organization, foundation ...) with its address, giving summary (life-to-date, year-to-date, last gift), individuals and their contact methods, and custom fields.
- `virtuous_find_contact`: Find a contact by email or reference. Look up a single contact by email address, or by an external reference (reference source + id, e.g. Stripe customer id). Give either email, or both reference\_source and reference\_id; if both are given Virtuous prioritises the reference.
- `virtuous_list_contact_individuals`: List a contact's individuals. List the individuals (people) that belong to a contact/household, with names, birth dates, and their emails and phones (contact methods).
- `virtuous_list_contact_notes`: List a contact's notes. List the notes logged on a contact — calls, meetings, emails and other touchpoints — with type, date, text and author.
- `virtuous_list_contact_note_types`: List contact note types. List the note types this organization accepts on a contact note (e.g. Call, Email, Visit; admins can add custom ones). Call it before virtuous\_create\_contact\_note and pass one of these names as its type.
- `virtuous_list_task_types`: List task types. List the task types this organization accepts on a task (e.g. General, Call, Meeting). Call it before virtuous\_create\_task and pass one of these names as its task\_type.
- `virtuous_list_contact_tags`: List a contact's tags. List the tags applied to a contact (contactTagId, tagId, name).
- `virtuous_list_contact_gifts`: List a contact's gifts. List a contact's giving history: gift id, type, date, amount, segment and batch. Use virtuous\_get\_gift for designations and full detail.
- `virtuous_get_gift`: Get a gift. Fetch one gift in full: contact, type, date, amount and currency, batch, segment, grant, tribute, receipt date, designations to projects, premiums and custom fields.
- `virtuous_list_tags`: List tags. List the organization's tags (id, name, tag group). Use this to find a tagId before virtuous\_add\_contact\_tag.
- `virtuous_search_projects`: Search projects. Find projects (funds / designations gifts are given to) by name or code, with their balances, financial need and life-to-date giving.
- `virtuous_get_project`: Get a project. Fetch one project: code, type, status, balances, financial need, date range, life-to-date and calendar-year giving and gift/giver counts.
- `virtuous_list_events`: List events. List the organization's events: name, type, location, start/end, invite and RSVP counts, attendance and total giving.
- `virtuous_get_query_options`: Get query options. List the parameters, their types, allowed operators and value options that virtuous\_query accepts for one record type. Call this BEFORE building a query. Paged client-side over options (each carries its value options): use limit and offset, the reply carries total, returned and next\_offset.
- `virtuous_query`: Query records. Run a Virtuous query-builder query against one record type (contacts, gifts, campaigns, projects, tasks, grants, pledges, recurring gifts, events ...). Conditions use parameter/operator names from virtuous\_get\_query\_options. Returns { list, total }. For Contact and Gift, full\_details returns full records instead of the abbreviated view.

### Changes data (5)

- `virtuous_create_contact_note`: Log a note on a contact. Add a note to a contact's timeline — a call, meeting, visit or other touchpoint. Writes to the donor record. Get the valid type names from virtuous\_list\_contact\_note\_types first.
- `virtuous_add_contact_tag`: Tag a contact. Apply an existing tag to a contact (find the tagId with virtuous\_list\_tags).
- `virtuous_create_task`: Create a task. WRITE: Create a reminder task with a due date, optionally tied to a contact. Ask the user before creating it. Get the valid task types from virtuous\_list\_task\_types first.
- `virtuous_create_contact_transaction`: Submit a contact for import. Submit a new or updated contact through Virtuous's import pipeline (the recommended way to add contacts). It is matched against existing contacts by name, email, phone, address and reference, bundled into an import at midnight, and only committed when a user reviews the import and clicks Run — so nothing is created in real time and no duplicates are forced.
- `virtuous_create_gift_transaction`: Submit a gift for import. Record a gift (donation already received) through Virtuous's gift import pipeline — the method Virtuous recommends. The gift is matched to a contact, recurring gift or pledge, held until the nightly import, and only created when a user reviews the import and clicks Run. This records a gift; it does NOT charge anyone. Identify the donor with contact.id, contact.referenceId, or name/email details.

### Your UsefulAPI plan (4)

- `virtuous_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `virtuous_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Virtuous tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `virtuous_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Virtuous (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `virtuous_cancel_subscription`: Cancel the paid plan. Cancel every paid Virtuous subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run virtuous\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Virtuous in Claude or ChatGPT?

Find a donor and read their giving history. Check projects and their giving. Compare events by RSVPs and giving. Run a query over gifts, contacts or other records. Log a note or apply a tag on a donor record. Submit a gift or a contact for import. See [what you can do](https://usefulapi.io/virtuous-crm/#uses) for the details.

### Is this an official Virtuous product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Virtuous. The server calls the Virtuous API with your own Virtuous access, so it sees only the data that your account can see.

### How do I connect Virtuous to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Virtuous by UsefulAPI** and the URL `https://virtuous-crm.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Virtuous API key**. Then turn on **Virtuous by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http virtuous-crm https://virtuous-crm.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/virtuous-crm/#connect).

### How do I connect Virtuous to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Virtuous by UsefulAPI** and the URL `https://virtuous-crm.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Virtuous API key**. Then install **Virtuous by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Virtuous MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Virtuous API key**. See [Before you connect](https://usefulapi.io/virtuous-crm/#setup) for where to find it.

### Do I put my Virtuous key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Virtuous API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Virtuous credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Virtuous API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Virtuous.

### Can the AI change my Virtuous data?

Yes, if you approve it. 5 of the 23 Virtuous tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`virtuous_usage_status` is free). They do not change the limits of the Virtuous API, which still apply. Each subscription covers this Virtuous server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `virtuous_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `virtuous_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `virtuous_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Virtuous tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `virtuous_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Virtuous MCP server page](https://usefulapi.io/virtuous-crm/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
