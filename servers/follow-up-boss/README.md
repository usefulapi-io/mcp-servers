# Follow Up Boss MCP server

> Search Follow Up Boss leads, review calls and deals, and add notes, tasks and deal updates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Follow Up Boss).

- Server URL: https://follow-up-boss.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/follow-up-boss/

## Connect Follow Up Boss to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Follow Up Boss by UsefulAPI, URL https://follow-up-boss.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Follow%20Up%20Boss%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffollow-up-boss.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http follow-up-boss https://follow-up-boss.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install follow-up-boss@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Follow Up Boss by UsefulAPI' https://follow-up-boss.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add follow-up-boss --url https://follow-up-boss.usefulapi.io/mcp`, then `codex mcp login follow-up-boss`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Follow Up Boss by UsefulAPI, URL https://follow-up-boss.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Follow Up Boss by UsefulAPI, URL https://follow-up-boss.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://follow-up-boss.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Follow Up Boss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Follow Up Boss → **Admin → API**. Every user has their own key, with exactly the permissions of that user (an agent key sees only that agent’s contacts; a broker or owner key sees the whole account). Your key is used only to call the Follow Up Boss API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which leads came in this week and where did they come from?
- Which of my tasks are overdue right now?
- Which of my leads are on an action plan right now?
- Add a note to Jane Smith saying she wants showings on Saturday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Follow Up Boss server only.

## Tools (64)

### Read only (38)

- `fub_get_identity`: Get identity. Who the credential belongs to: the account (id, domain, owner) and the authenticated user. A cheap way to confirm the API key works.
- `fub_search_people`: Search people (contacts/leads). Search contacts and leads. Criteria combine with AND. Tips: new leads nobody worked = contacted false + createdAfter; gone-quiet leads = lastActivityBefore + stage; a Smart List = smartListId. Name filters are partial matches. Newest first by default. People in the Trash stage are excluded unless includeTrash is true. Not every field is returned by default — pass `fields` (e.g. "allFields" or a comma list) for more.
- `fub_get_person`: Get one person. Fetch one contact by id. Pass fields="allFields" to include custom fields and everything else.
- `fub_check_duplicate_person`: Check whether a person exists. Check if a contact with this email or phone already exists anywhere in the account (even ones this user cannot see) and who it is assigned to. Use before adding a lead.
- `fub_list_events`: List lead events. Lead activity: registrations, inquiries, viewed/saved properties, website visits, etc. Filter by person or type. Some events are only visible in the FUB app.
- `fub_list_calls`: List calls. Logged phone calls with outcome, direction and duration. Filter by person or number.
- `fub_list_text_messages`: List text messages. Text messages for a person or a phone number. FUB requires a filter: pass personId, phone or toNumber (find the person with fub\_search\_people first). fromNumber only narrows one of them. Message bodies may be hidden by FUB for privacy.
- `fub_list_tasks`: List tasks. Tasks (follow-ups, calls, showings…). Filter by person, assignee, type, completion, or due window (due="today"|"overdue"|"upcoming").
- `fub_list_appointments`: List appointments. Calendar appointments with invitees, type and outcome. Filter by person, user, or a start+end window (both required together).
- `fub_list_deals`: List deals. Deals (transactions) with stage, price, people, agents and commission. Filter by pipeline, user, person or status. The response metadata includes totalByStageId.
- `fub_list_pipelines`: List deal pipelines. Deal pipelines with their stages (the stage ids that fub\_create\_deal / fub\_update\_deal take).
- `fub_list_stages`: List contact stages. Contact lifecycle stages (Lead, Nurture, Past Client, Trash…) with people counts — the names fub\_search\_people and fub\_update\_person take as "stage".
- `fub_list_users`: List users (agents). Users in the account (agents, brokers, lenders) — the ids to assign people, tasks and deals to.
- `fub_list_custom_fields`: List custom fields. The account's contact custom fields: label, API name (customXxx), type and dropdown choices. Use the name as a key in customFields.
- `fub_list_action_plans`: List action plans. The account's action plans (drip campaigns): id, name and status. Gives the names for the actionPlanId values of fub\_list\_person\_action\_plans.
- `fub_list_person_action_plans`: List action plans applied to people. Which people are on which action plan, with the status of each assignment (e.g. "Running", "Paused"). Give personId for one contact's plans, or actionPlanId for everyone on one plan. For many contacts, list each active plan's people (limit 100; page with offset until \_metadata.total is covered) instead of one call per contact. Shows classic action plans only; Automations 2.0 are in fub\_list\_person\_automations when that tool is listed.
- `fub_lead_source_report`: Lead source report by agent. Count leads from lead sources (e.g. Zillow) per assigned agent, how many reached the closed stage(s) (conversion rate), and leads per lender user (e.g. Zillow Home Loans loan officers). Use it to count instead of paging through fub\_search\_people. The numbers approximate FUB's in-app Lead Source report, which has no API, not the Zillow Preferred or Zillow Home Loans dashboard metrics (including pre-approvals), which are not exposed by the public API, and cover only the people the API key can see (use an owner, admin or broker key for the whole account). At most 100 FUB requests per call (one per count). FUB: GET /v1/people totals, GET /v1/users. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `fub_get_note`: Get one note. Read one note by id, optionally with its threaded replies and reactions. Notes that came from email or restricted systems answer 404 for privacy.
- `fub_get_task`: Get one task. Read one task by id.
- `fub_get_deal`: Get one deal. Read one deal by id with its people, users, stage and custom fields.
- `fub_get_appointment`: Get one appointment. Read one appointment by id with its invitees, type and outcome.
- `fub_list_appointment_types`: List appointment types. Appointment types (Showing, Listing appointment ...) with the ids fub\_create\_appointment takes as typeId.
- `fub_list_appointment_outcomes`: List appointment outcomes. Appointment outcomes (Met, No show ...) with the ids fub\_update\_appointment takes as outcomeId.
- `fub_list_smart_lists`: List Smart Lists. The account's Smart Lists with ids. To read the people in one, call fub\_search\_people with smartListId.
- `fub_get_smart_list`: Get one Smart List. One Smart List's details (id and name).
- `fub_list_ponds`: List ponds. Lead ponds: name, pond lead agent (userId) and members (userIds). People in a pond have fub\_search\_people assignedPondId.
- `fub_list_teams`: List teams. Teams with their leaders and members (empty on plans without teams; team 1 is the whole company).
- `fub_list_groups`: List lead routing groups. Agent and lender groups used for lead routing (round robin, first to claim).
- `fub_list_timeframes`: List timeframes. Buying/selling timeframes (0-3 months ...) with the ids fub\_update\_person takes as timeframeId.
- `fub_list_deal_custom_fields`: List deal custom fields. Deal custom fields: label, API name, type and choices.
- `fub_list_email_templates`: List email templates. Email templates with subject and body (merge fields like %contact\_name%).
- `fub_list_text_templates`: List text templates. Text message templates with their text.
- `fub_merge_email_template`: Fill an email template for a contact. Fill an email template's merge fields for one contact and get the final subject and body to review or copy. Nothing is sent and nothing changes.
- `fub_merge_text_template`: Fill a text template for a contact. Fill a text message template's merge fields for one contact and get the final text to review or copy. Nothing is sent and nothing changes.
- `fub_list_relationships`: List contact relationships. A contact's relationships (spouse, co-buyer ...) with their emails and phones.
- `fub_list_unclaimed_leads`: List leads I can claim. New leads offered to this user through First to Claim that nobody claimed yet. Offers pass to a fallback agent after a short time (default 15 minutes), so the list is often empty. Claim one with fub\_claim\_lead.
- `fub_daily_brief`: My daily brief. One user's day in one call: today's appointments, tasks due today, overdue tasks, and new leads nobody has contacted yet. Default: the API key's own user, today in timeZone. FUB: GET /v1/appointments, /v1/tasks, /v1/people. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `fub_team_follow_up_report`: Team follow-up report. Per agent: overdue tasks, tasks due today, new leads and new leads not yet contacted, sorted by most work waiting. Use it to see who needs help or which leads wait. At most 100 FUB requests (4 per agent). FUB: GET /v1/tasks and /v1/people totals. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (22)

- `fub_send_lead_event`: Send in a lead / lead event. Add a new lead or record activity on an existing one — FUB's documented way to create leads. FUB de-duplicates by email/phone (or use person.id to target a contact), routes the lead per Lead Flow, notifies the agent and runs action plans for Registration / Inquiry types. A 204 means the lead flow for this source is archived and the event was ignored.
- `fub_update_person`: Update a person. Update a contact's fields. CAUTION: `tags` REPLACES all tags unless mergeTags is true; `phones` and `emails` REPLACE the full list (send existing ones too). Setting contacted=true pauses action plans. source/sourceUrl cannot be changed after creation.
- `fub_add_note`: Add a note. Add a note to a contact's timeline.
- `fub_log_call`: Log a call. Record a phone call made or received outside FUB, with its outcome. Does not place a call.
- `fub_create_task`: Create a task. Create a task on a contact, assigned to a user (assignedUserId or assignedTo is required).
- `fub_update_task`: Update a task. Update a task — mark it complete, reopen, rename, retype or reassign it. Rescheduling: FUB documents dueDate/dueDateTime only on task create, so the tool sends them and checks the reply; if FUB did not take the new date, the result has a warning.
- `fub_create_deal`: Create a deal. Create a deal in a pipeline stage (stage ids from fub\_list\_pipelines). Include userIds — a deal with no users is invisible to agents.
- `fub_update_deal`: Update a deal. Update a deal — move it to another stage, change price, dates, people or agents. peopleIds/userIds replace the full list.
- `fub_create_person`: Add a contact. Add a contact by hand, e.g. a past client or a sphere contact. This does NOT run lead routing, notifications or action plans: for a new lead from a website, portal or open house use fub\_send\_lead\_event instead. deduplicate (default true) returns the existing contact when the email or phone matches.
- `fub_claim_lead`: Claim a lead. Claim a First to Claim lead from fub\_list\_unclaimed\_leads for this user. A 409 means someone else claimed it first.
- `fub_create_appointment`: Create an appointment. Book an appointment, e.g. a showing or listing appointment, with contacts and/or agents as invitees. Invitations are sent only with sendInvitation true.
- `fub_update_appointment`: Update an appointment. Move, rename or change an appointment, or record its outcome (outcomeId). Fields you leave out keep their value.
- `fub_delete_appointment`: Delete an appointment. Cancel and delete an appointment. This cannot be undone.
- `fub_update_note`: Edit a note. Change a note's subject or text.
- `fub_delete_note`: Delete a note. Delete a note. It cannot be recovered.
- `fub_delete_task`: Delete a task. Delete a task. It cannot be recovered; to finish a task use fub\_update\_task isCompleted instead.
- `fub_delete_deal`: Delete a deal. Delete a deal: it leaves the deal lists (status Deleted; fub\_list\_deals includeDeleted still shows it). Agents can delete only their own deals.
- `fub_create_relationship`: Add a relationship. Add a related person (spouse, co-buyer ...) to a contact.
- `fub_update_relationship`: Update a relationship. Change a relationship's name, type, emails, phones or addresses. A non-empty array REPLACES the existing list; FUB cannot clear a list.
- `fub_apply_action_plan`: Start an action plan for a contact. Put a contact on a classic action plan (drip). Plan ids: fub\_list\_action\_plans.
- `fub_set_action_plan_status`: Pause or resume an action plan. Pause or resume one contact's action plan, e.g. when they ask you to hold off. The id is the assignment id from fub\_list\_person\_action\_plans (not the plan id). Steps already sent cannot be recalled.
- `fub_bulk_update_people`: Update many contacts. Make one change to 2 to 100 contacts: set stage, assigned agent, pond or contacted, and add or remove tags. Each contact is a separate update; the result lists failures and contacts not attempted. Reassigning can notify agents. For one contact use fub\_update\_person. FUB: PUT /v1/people/{id} per contact. Needs an active Pro+ plan (a person confirms each call on a page) or Max (can also run unattended on an Autonomous access connection).

### Your UsefulAPI plan (4)

- `fub_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fub_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Follow Up Boss tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fub_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Follow Up Boss (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fub_cancel_subscription`: Cancel the paid plan. Cancel every paid Follow Up Boss subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fub\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Follow Up Boss in Claude or ChatGPT?

Get your daily brief. See which agents have follow-ups waiting. Review new leads and where they came from. Book, move or cancel an appointment. Tag, restage or reassign many contacts at once. Find, create, complete or reassign tasks. See [what you can do](https://usefulapi.io/follow-up-boss/#uses) for the details.

### Is this an official Follow Up Boss product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Follow Up Boss. The server calls the Follow Up Boss API with your own Follow Up Boss access, so it sees only the data that your account can see.

### How do I connect Follow Up Boss to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Follow Up Boss by UsefulAPI** and the URL `https://follow-up-boss.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Follow Up Boss API key**. Then turn on **Follow Up Boss by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http follow-up-boss https://follow-up-boss.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/follow-up-boss/#connect).

### How do I connect Follow Up Boss to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Follow Up Boss by UsefulAPI** and the URL `https://follow-up-boss.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Follow Up Boss API key**. Then install **Follow Up Boss by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Follow Up Boss MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Follow Up Boss API key**. See [Before you connect](https://usefulapi.io/follow-up-boss/#setup) for where to find it.

### Do I put my Follow Up Boss key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Follow Up Boss API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Follow Up Boss credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Follow Up Boss API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Follow Up Boss.

### Can the AI change my Follow Up Boss data?

Yes, if you approve it. 22 of the 60 Follow Up Boss tools can create or change data. The other 38 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fub_usage_status` is free). They do not change the limits of the Follow Up Boss API, which still apply. Each subscription covers this Follow Up Boss server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fub_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fub_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fub_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Follow Up Boss tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fub_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Follow Up Boss MCP server page](https://usefulapi.io/follow-up-boss/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
