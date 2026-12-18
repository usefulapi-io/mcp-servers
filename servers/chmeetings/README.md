# ChMeetings MCP server

> Read people, groups, events and giving; add notes, group members and follow-ups in ChMeetings. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ChMeetings).

- Server URL: https://chmeetings.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/chmeetings/

## Connect ChMeetings to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ChMeetings by UsefulAPI, URL https://chmeetings.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ChMeetings%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchmeetings.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http chmeetings https://chmeetings.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install chmeetings@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ChMeetings by UsefulAPI' https://chmeetings.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add chmeetings --url https://chmeetings.usefulapi.io/mcp`, then `codex mcp login chmeetings`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ChMeetings by UsefulAPI, URL https://chmeetings.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ChMeetings by UsefulAPI, URL https://chmeetings.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://chmeetings.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChMeetings API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in ChMeetings → **Settings → Integrations → Manage API Keys** (Owners and Admins only). Use the Master key, or a scoped key with Read access to the modules you need. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which people are in the youth group, and who has no group yet?
- Show me the follow-ups that are still pending this week.
- What was the attendance for last Sunday's 10:00 service?
- Add a note to Jane Smith's profile that she asked for a home visit.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ChMeetings server only.

## Tools (30)

### Read only (22)

- `chmeetings_list_people`: List people. List people (members and attendees) with optional filters on name, email, mobile, groups, gender, family role, creation date and contact preferences.
- `chmeetings_get_person`: Get a person. Get one person by id, with profile details.
- `chmeetings_list_person_fields`: List member fields. List the custom member fields defined for the account.
- `chmeetings_list_person_notes`: List member notes. List the notes on one person.
- `chmeetings_list_groups`: List groups. List groups (ministries, teams, small groups).
- `chmeetings_get_group`: Get a group. Get one group by id.
- `chmeetings_list_group_people`: List people in groups. List the members of one or more groups (the union of their members).
- `chmeetings_list_families`: List families. List families with optional name search and paging.
- `chmeetings_get_family`: Get a family. Get one family and its members by id.
- `chmeetings_list_events`: List events. List events that fall within a date range (maximum 366 days).
- `chmeetings_get_event`: Get an event. Get one event by id.
- `chmeetings_list_event_occurrences`: List event occurrences. List the dated occurrences of one event within a date range (maximum 366 days).
- `chmeetings_get_occurrence`: Get an occurrence. Get one dated occurrence by id.
- `chmeetings_get_attendance_summary`: Get attendance summary. Get the attendance totals for one occurrence.
- `chmeetings_list_attendance`: List attendance. List the people for one occurrence with attended or absent status (paged).
- `chmeetings_list_follow_ups`: List follow-ups. List follow-ups (pastoral and visitor follow-up tasks) with filters on status, type, person, assignee, action and scheduled date.
- `chmeetings_list_follow_up_actions`: List follow-up actions. List the follow-up action types defined for the account.
- `chmeetings_list_contributions`: List contributions. List giving records (contributions) with filters on person, date range, batch and reference. Financial data: read-only.
- `chmeetings_list_contribution_funds`: List contribution funds. List giving funds, with an optional tax-deductible filter.
- `chmeetings_list_campaigns`: List campaigns. List giving campaigns (pledge drives).
- `chmeetings_list_campaign_pledges`: List campaign pledges. List the pledges made to one campaign.
- `chmeetings_list_organizations`: List organizations. List the organizations (churches or sites) the API key can see.

### Changes data (4)

- `chmeetings_create_person_note`: Add a note to a person. WRITE: add a new note to one person's profile. Existing notes are not changed.
- `chmeetings_add_person_to_group`: Add a person to a group. WRITE: add one person to a group.
- `chmeetings_create_follow_up`: Create a follow-up. WRITE: create a follow-up task for one person, assigned to at least one assignee (ids from the assignable-members list). Assignees with a user account are notified while it is pending.
- `chmeetings_update_follow_up`: Update a follow-up. WRITE: update one follow-up (for example, set status to done). The API replaces the fields it receives, so pass person\_id and assignee\_ids again.

### Your UsefulAPI plan (4)

- `chmeetings_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `chmeetings_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ChMeetings tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `chmeetings_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ChMeetings (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `chmeetings_cancel_subscription`: Cancel the paid plan. Cancel every paid ChMeetings subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run chmeetings\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ChMeetings in Claude or ChatGPT?

Find people who have no group yet. Review pending follow-ups for the week. Check attendance for one service. Assign a follow-up to a leader. Add a note to a member profile. Review giving by campaign. See [what you can do](https://usefulapi.io/chmeetings/#uses) for the details.

### Is this an official ChMeetings product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ChMeetings. The server calls the ChMeetings API with your own ChMeetings access, so it sees only the data that your account can see.

### How do I connect ChMeetings to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ChMeetings by UsefulAPI** and the URL `https://chmeetings.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ChMeetings API key**. Then turn on **ChMeetings by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http chmeetings https://chmeetings.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/chmeetings/#connect).

### How do I connect ChMeetings to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ChMeetings by UsefulAPI** and the URL `https://chmeetings.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ChMeetings API key**. Then install **ChMeetings by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ChMeetings MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ChMeetings API key**. See [Before you connect](https://usefulapi.io/chmeetings/#setup) for where to find it.

### Do I put my ChMeetings key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChMeetings API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ChMeetings credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ChMeetings API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ChMeetings.

### Can the AI change my ChMeetings data?

Yes, if you approve it. 4 of the 26 ChMeetings tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`chmeetings_usage_status` is free). They do not change the limits of the ChMeetings API, which still apply. Each subscription covers this ChMeetings server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `chmeetings_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `chmeetings_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `chmeetings_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ChMeetings tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `chmeetings_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ChMeetings MCP server page](https://usefulapi.io/chmeetings/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
