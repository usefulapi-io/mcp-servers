# Breeze ChMS MCP server

> Manage Breeze ChMS people, tags, events, check-ins, volunteers and contributions. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Breeze ChMS).

- Server URL: https://breeze-chms.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/breeze-chms/

## Connect Breeze ChMS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Breeze ChMS by UsefulAPI, URL https://breeze-chms.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Breeze%20ChMS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbreeze-chms.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http breeze-chms https://breeze-chms.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install breeze-chms@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Breeze ChMS by UsefulAPI' https://breeze-chms.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add breeze-chms --url https://breeze-chms.usefulapi.io/mcp`, then `codex mcp login breeze-chms`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Breeze ChMS by UsefulAPI, URL https://breeze-chms.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Breeze ChMS by UsefulAPI, URL https://breeze-chms.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://breeze-chms.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Breeze subdomain** and **Breeze API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before `.breezechms.com` in your Breeze web address. Find the API key in Breeze → **Extensions → API** (API access comes with a paid Breeze subscription). Your key is used only to call the Breeze API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- How many people attended last Sunday's service?
- Show the total giving for the past month by fund.
- Who is scheduled to volunteer at this Sunday's service?
- Add a new person named John Brown to the church database.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Breeze ChMS server only.

## Tools (28)

### Read only (16)

- `breeze_get_account_summary`: Get the account summary. The church account this key belongs to: name, subdomain, status, timezone and country/currency. A cheap way to confirm BREEZE\_SUBDOMAIN and BREEZE\_API\_KEY are right.
- `breeze_list_people`: List people. List people in the church database, optionally filtered (by tag, status, gender, etc.) and paginated with limit/offset. Without details you get id, first\_name, last\_name and photo path; with details=true every profile field is returned keyed by field\_id (slower). Filter keys are profile field\_ids (see breeze\_list\_profile\_fields) or special keys, e.g. {"tag\_contains":"y\_16681"} for people in a tag, or {"2000138015":"226-227"} for a Status field matching options 226 or 227.
- `breeze_get_person`: Get a person. Fetch one person's profile by id, including address and — by default — every profile field keyed by field\_id, plus family members. Pair with breeze\_list\_profile\_fields to label the field ids.
- `breeze_list_profile_fields`: List profile fields. The church's profile layout: sections, each with its fields (field\_id, field\_type, name) and, for multiple-choice fields, their options (option\_id, name). Needed to read person details, to build list\_people filters, and to write fields with breeze\_add\_person / breeze\_update\_person.
- `breeze_list_tags`: List tags. List tags (Breeze's groups/lists) with id, name, created\_on and folder\_id, optionally only those in one folder. To list the people in a tag, call breeze\_list\_people with filter {"tag\_contains":"y\_\<tag\_id\>"}.
- `breeze_list_events`: List events. List event instances in a date range (default: the current month), optionally on one calendar. Each row's `id` is the INSTANCE id used by attendance, volunteer and get\_event tools; `event_id` is the series. Responses are cached by Breeze and may lag up to 15 minutes.
- `breeze_get_event`: Get an event instance. Fetch one event instance, optionally with the other instances in its series (then the response is an array of {id, start} only). Cached by Breeze, may lag up to 15 minutes.
- `breeze_list_calendars`: List calendars. List the church's event calendars (id, name, color and iCal feed address). The id is the category\_id for breeze\_list\_events and breeze\_add\_event.
- `breeze_list_attendance`: List attendance. Who checked in to one event instance (person\_id, check-in time created\_on, check\_out), optionally with each person's details, or the anonymous head count instead.
- `breeze_list_forms`: List forms. List the church's online forms (id, name, url\_slug, is\_archived) — active ones by default, or archived ones.
- `breeze_list_form_fields`: List form fields. The fields of one form (field\_id, field\_type, name, options). Form entry responses are keyed by these field\_ids.
- `breeze_list_form_entries`: List form entries. Submissions to one form (id, created\_on, person\_id), and with details=true each entry's responses keyed by form field\_id (see breeze\_list\_form\_fields).
- `breeze_list_volunteers`: List volunteers. Volunteers scheduled for one event instance: person\_id, response, comment, rsvped\_on and role\_ids.
- `breeze_list_account_log`: List the account log. The account's audit log for one action type (e.g. person\_updated, tag\_assign, contribution\_added), optionally within a date range or by one user. Good for 'what changed since…' and incremental sync.
- `breeze_list_funds`: List funds. List giving funds (id, name, tax\_deductible, is\_default), optionally with the total given to each. Legacy endpoint: no longer shown on Breeze's current API reference; churches whose giving runs through Tithely may get an error.
- `breeze_list_contributions`: List contributions. List recorded contributions (gifts) given within a date range, optionally narrowed by giver (with their family), amount, payment method, fund, envelope, batch or form. Read-only: this server never adds, edits or deletes gifts. Legacy endpoint: no longer shown on Breeze's current API reference; churches whose giving runs through Tithely may get an error.

### Changes data (8)

- `breeze_add_person`: Add a person. WRITE: create a new person profile with a first and last name, and optionally set profile fields in the same call (same field shape as breeze\_update\_person). Check breeze\_list\_people first to avoid duplicates. Returns the new profile including its id.
- `breeze_update_person`: Update a person. WRITE: set profile fields on an existing person — email, phone, address, dates, multiple-choice options, family role, and custom fields. Only the fields you pass change; the previous values are overwritten (read them first with breeze\_get\_person if you may need to restore them). field\_id and option ids come from breeze\_list\_profile\_fields.
- `breeze_add_tag`: Create a tag. WRITE: create a new tag, at the top level or inside a folder. Returns the new tag with its id.
- `breeze_assign_tag`: Assign a tag to a person. WRITE: add a tag to one person (e.g. put them in a small group or list). Undo with breeze\_unassign\_tag.
- `breeze_unassign_tag`: Remove a tag from a person. WRITE: remove a tag from one person. The person and the tag both remain; re-assign with breeze\_assign\_tag.
- `breeze_add_event`: Add an event. WRITE: create an event on the church calendar, optionally as another instance of an existing series. Times are Unix timestamps in seconds. This server cannot delete events, so a mistaken event must be removed in the Breeze app.
- `breeze_record_attendance`: Check a person in or out. WRITE: record attendance for one person at one event instance — check them in (default) or check them out (records when they left; checking out someone not checked in creates a record with matching in/out times).
- `breeze_schedule_volunteer`: Schedule a volunteer. WRITE: schedule one person as a volunteer for one event instance.

### Your UsefulAPI plan (4)

- `breeze_chms_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `breeze_chms_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Breeze ChMS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `breeze_chms_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Breeze ChMS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `breeze_chms_cancel_subscription`: Cancel the paid plan. Cancel every paid Breeze ChMS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run breeze\_chms\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Breeze ChMS in Claude or ChatGPT?

Find people by tag, status or profile field. Review who checked in to an event. See who is scheduled to volunteer for an event. Review gifts given in a date range. Add or update a person and tag them. Add an event, record attendance or schedule a volunteer. See [what you can do](https://usefulapi.io/breeze-chms/#uses) for the details.

### Is this an official Breeze ChMS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Breeze ChMS. The server calls the Breeze ChMS API with your own Breeze ChMS access, so it sees only the data that your account can see.

### How do I connect Breeze ChMS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Breeze ChMS by UsefulAPI** and the URL `https://breeze-chms.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Breeze subdomain** and **Breeze API key**. Then turn on **Breeze ChMS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http breeze-chms https://breeze-chms.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/breeze-chms/#connect).

### How do I connect Breeze ChMS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Breeze ChMS by UsefulAPI** and the URL `https://breeze-chms.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Breeze subdomain** and **Breeze API key**. Then install **Breeze ChMS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Breeze ChMS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Breeze subdomain** and **Breeze API key**. See [Before you connect](https://usefulapi.io/breeze-chms/#setup) for where to find them.

### Do I put my Breeze ChMS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Breeze subdomain** and **Breeze API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Breeze ChMS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Breeze ChMS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Breeze ChMS.

### Can the AI change my Breeze ChMS data?

Yes, if you approve it. 8 of the 24 Breeze ChMS tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`breeze_chms_usage_status` is free). They do not change the limits of the Breeze ChMS API, which still apply. Each subscription covers this Breeze ChMS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `breeze_chms_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `breeze_chms_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `breeze_chms_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Breeze ChMS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `breeze_chms_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Breeze ChMS MCP server page](https://usefulapi.io/breeze-chms/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
