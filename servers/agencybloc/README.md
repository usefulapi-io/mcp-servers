# AgencyBloc MCP server

> Read and update AgencyBloc individuals, groups, policies and agents; log activities and notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by AgencyBloc).

- Server URL: https://agencybloc.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/agencybloc/

## Connect AgencyBloc to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name AgencyBloc by UsefulAPI, URL https://agencybloc.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=AgencyBloc%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fagencybloc.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http agencybloc https://agencybloc.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install agencybloc@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'AgencyBloc by UsefulAPI' https://agencybloc.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add agencybloc --url https://agencybloc.usefulapi.io/mcp`, then `codex mcp login agencybloc`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name AgencyBloc by UsefulAPI, URL https://agencybloc.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name AgencyBloc by UsefulAPI, URL https://agencybloc.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://agencybloc.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyBloc API SID** and **AgencyBloc API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

AgencyBloc support issues the SID and key (phone 866-338-7075, or ask in the help center); the API is a paid add-on of your AMS+ account. The key has full access to the account, so treat it like a password. Your credentials are used only to call the AgencyBloc API on your behalf; they are never shown to anyone. SSNs and other national ids are removed from everything this server returns.

## Example requests

- Find the individual named Maria Lopez and show her policies.
- Which policies were submitted in the last 14 days and what are their carriers?
- Show the coverages on policy 48213, then set its carrier product to Health Plus for the existing carrier if it has only one coverage.
- List the open activities on group 48213 and add a note that the renewal quote was sent.
- Create a new individual for John Smith, cell 555-0100, and log a Phone activity that I called him today.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this AgencyBloc server only.

## Tools (26)

### Read only (14)

- `agencybloc_search_individuals`: Search individuals. Search individuals (clients and contacts) in AgencyBloc. All filters are optional and combine; with none you get the first records. Returns id, name, email, birth date, phones and last-updated time (national ids such as SSN are never returned); 25 per call by default (limit up to 500). Use updated\_since to find recently changed people. POST individuals/search.
- `agencybloc_get_individual`: Get individual. One individual by id, with addresses, policies and custom fields (and activities when include\_activities is true). National ids are removed. POST individuals/detail.
- `agencybloc_search_groups`: Search groups. Search groups (employer / business accounts) in AgencyBloc by name, type or phone. Returns id, name, type and phone. POST groups/search.
- `agencybloc_get_group`: Get group. One group by id, with addresses, policies and custom fields (and activities when include\_activities is true). POST groups/detail.
- `agencybloc_search_policies`: Search policies. Search policies by number, coverage type, carrier, holder, servicing agent, application date or last update. Returns id, holder, policy number, carrier, status, coverage type, effective and renewal dates; 25 per call by default (limit up to 500). Use submitted\_after/updated\_since for recent business. POST policies/search.
- `agencybloc_get_policy`: Get policy. One policy by id: holder, agent, carrier, status, dates, premium, coverages and custom fields. The Commission Number is not in this reply (AgencyBloc's REST API does not expose it). POST policies/detail.
- `agencybloc_search_agents`: Search agents. Search agents (producers) by name, email or phone. Returns id, name, email and phones. POST agents/search.
- `agencybloc_get_agent`: Get agent. One agent by id, with agencies, addresses and custom fields (and activities when include\_activities is true). POST agents/detail.
- `agencybloc_search_carriers`: Search carriers. Search insurance carriers by name or phone. Returns id, name, abbreviation and phones. POST carriers/search.
- `agencybloc_list_activities`: List activities of a record. All activities (tasks, calls, renewals) logged on one group, individual, agent, carrier or lead: date, subject, notes, status, type, method, priority and follow-up. There is no paging. notes is ONE text per activity: the API does not return the activity's update thread (earlier appended entries and their authors). An earlier entry that is missing here does NOT mean it was overwritten or deleted (AMS+ activities cannot be altered or deleted, only appended). To read the full thread, open the activity in AMS+. POST activities/list.
- `agencybloc_get_activities`: Get activities by id. Activities by id (1-50 ids), e.g. the ids shown on a policy or individual. notes is ONE text per activity: the API does not return the activity's update thread (earlier appended entries and their authors). An earlier entry that is missing here does NOT mean it was overwritten or deleted (AMS+ activities cannot be altered or deleted, only appended). To read the full thread, open the activity in AMS+. POST activity/list.
- `agencybloc_list_notes`: List notes of a record. Notes (subject, body, author, dates, pinned flag, attachment names) on one agent, group, individual or policy, newest change first. There is no paging. POST notes/list.
- `agencybloc_search_leads_by_phone`: Search sales records (leads) by phone. Find Sales Enablement records (leads) by phone number; the search is by phone only. Only accounts with the Sales Enablement module have them. POST salesEnablement/leads/searchphone.
- `agencybloc_get_lead`: Get sales record (lead). One Sales Enablement record (lead) by record id. POST salesEnablement/Leads/detail.

### Changes data (8)

- `agencybloc_create_individual`: Create individual. WRITE: create a new individual (client or contact) in AgencyBloc. Needs first and last name; everything else is optional. It does not check for duplicates: search first. Returns the new individualID. POST individuals/create.
- `agencybloc_update_individual`: Update individual. WRITE: change fields of an existing individual; fields you leave out are not sent. Tags are replaced (empty string clears them). Addresses are not changed here. Returns the individualID. POST individuals/update.
- `agencybloc_create_group`: Create group. WRITE: create a new group (employer / business account) in AgencyBloc. It does not check for duplicates: search first. Returns the new groupID. POST groups/create.
- `agencybloc_update_group`: Update group. WRITE: change fields of an existing group (including its name); fields you leave out are not sent. Returns the groupID. POST groups/update.
- `agencybloc_create_policy`: Create policy. WRITE: create a policy on an existing group or individual. Needs the holder (entity\_id + entity\_type), coverage type, status and the carrier's full name; unknown coverage types / statuses are created in the account. carrier\_product also creates a coverage (and the carrier product if unknown). effective\_date and premium are policy-level fields, not coverage fields. Returns the new policyID. POST policies/create.
- `agencybloc_update_policy`: Update policy. WRITE: change fields of an existing policy (status, carrier, dates, premium ...); fields you leave out are not sent. carrier\_product requires carrier and first reads the policy: it creates the first coverage or changes the sole existing coverage, but refuses multiple coverages to avoid adding an unintended one. effective\_date and premium remain policy-level fields. clear empties policy\_number or term\_date and reads the policy back to confirm. The Commission Number (policy \> Commissions \> Settings) is not in AgencyBloc's REST API, so no tool can read or set it. Returns the policyID. POST policies/update.
- `agencybloc_create_activity`: Create activity. WRITE: log an activity (call, task, renewal reminder) on a group, individual, agent, carrier or lead. Status, type, method and priority are the text values of the account's dropdowns (My Agency Settings \> Data Administration); unknown values are created. When the status is not Complete the activity is a follow-up: give follow\_up\_user\_id and follow\_up\_date (and start/end times), and AgencyBloc assigns it to that user. Nothing is sent to the customer. Activities cannot be edited or deleted through the API. Returns the new activityID. POST activities/create.
- `agencybloc_create_note`: Add note. WRITE: add one note (subject + body) to an agent, group, individual or policy. AgencyBloc never allows notes to be edited or deleted through the API (audit rule), so the note is permanent. Pinning a note unpins the previously pinned one. Returns the new note id. POST notes/create.

### Your UsefulAPI plan (4)

- `agencybloc_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `agencybloc_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the AgencyBloc tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `agencybloc_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for AgencyBloc (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `agencybloc_cancel_subscription`: Cancel the paid plan. Cancel every paid AgencyBloc subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run agencybloc\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with AgencyBloc in Claude or ChatGPT?

Find an individual or group and see their policies. Search policies by carrier, type or date. List open activities and read notes on a record. Create or update an individual or a policy. Log an activity or add a note to a record. Create or update a group. See [what you can do](https://usefulapi.io/agencybloc/#uses) for the details.

### Is this an official AgencyBloc product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by AgencyBloc. The server calls the AgencyBloc API with your own AgencyBloc access, so it sees only the data that your account can see.

### How do I connect AgencyBloc to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **AgencyBloc by UsefulAPI** and the URL `https://agencybloc.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **AgencyBloc API SID** and **AgencyBloc API key**. Then turn on **AgencyBloc by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http agencybloc https://agencybloc.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/agencybloc/#connect).

### How do I connect AgencyBloc to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **AgencyBloc by UsefulAPI** and the URL `https://agencybloc.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **AgencyBloc API SID** and **AgencyBloc API key**. Then install **AgencyBloc by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted AgencyBloc MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **AgencyBloc API SID** and **AgencyBloc API key**. See [Before you connect](https://usefulapi.io/agencybloc/#setup) for where to find them.

### Do I put my AgencyBloc key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **AgencyBloc API SID** and **AgencyBloc API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my AgencyBloc credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the AgencyBloc API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in AgencyBloc.

### Can the AI change my AgencyBloc data?

Yes, if you approve it. 8 of the 22 AgencyBloc tools can create or change data. The other 14 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`agencybloc_usage_status` is free). They do not change the limits of the AgencyBloc API, which still apply. Each subscription covers this AgencyBloc server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `agencybloc_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `agencybloc_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `agencybloc_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a AgencyBloc tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `agencybloc_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [AgencyBloc MCP server page](https://usefulapi.io/agencybloc/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
