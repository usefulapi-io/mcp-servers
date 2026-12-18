# Schedule it MCP server

> Read Schedule it events, resources, groups and labels; create and update events and resources. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Schedule it).

- Server URL: https://schedule-it.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/schedule-it/

## Connect Schedule it to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Schedule it by UsefulAPI, URL https://schedule-it.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Schedule%20it%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fschedule-it.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http schedule-it https://schedule-it.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install schedule-it@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Schedule it by UsefulAPI' https://schedule-it.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add schedule-it --url https://schedule-it.usefulapi.io/mcp`, then `codex mcp login schedule-it`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Schedule it by UsefulAPI, URL https://schedule-it.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Schedule it by UsefulAPI, URL https://schedule-it.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://schedule-it.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account number**, **Login name** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Schedule It's API signs in with a normal account login: the user name is **\<account number\>_\<login name\>** (shown in your Schedule It account settings) and its password. A dedicated login for the AI assistant keeps its activity easy to track and limits what it can see. Your login is used only to call the Schedule It API on your behalf; it is never shown to anyone.

## Example requests

- What is on the schedule this week, and who is it assigned to?
- Create an event 'Site visit - Harper' tomorrow 09:00-11:00 for resource 220.
- Which events changed since yesterday?
- List all resources in the Vehicles group with their email addresses.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Schedule it server only.

## Tools (19)

### Read only (8)

- `scheduleit_list_events`: List events. List scheduled events and tasks (bookings, shifts, jobs). Without date\_from/date\_to Schedule It uses its default date range. Schedule It returns only a short summary of each event unless you name the fields you want: pass `fields` such as id,title,date\_start,date\_end,owner,notes,completed,priority,custom1 (get\_event returns ALL fields of one event). `owner` holds the ids of the resources (people, rooms, equipment) the event is linked to. There is no paging: the reply holds up to `limit` events (default 100), so narrow with the filters instead. Do not call this repeatedly to watch for changes (use modified\_after to fetch only what changed).
- `scheduleit_get_event`: Get event. One event or task by id with ALL its fields (title, dates, linked resources, notes, completion, priority, custom fields).
- `scheduleit_list_resources`: List resources. List resources: the people, rooms, equipment or vehicles that events are scheduled against. Schedule It returns only a short summary unless you pass `fields` (for example id,name,email,data1; get\_resource returns ALL fields of one). Resources belong to groups (`owner` = group ids). There is no paging; the reply holds up to `limit` resources (default 100).
- `scheduleit_get_resource`: Get resource. One resource by id with ALL its fields (name, email, groups, details 1-10, colours, skills).
- `scheduleit_list_groups`: List groups. List resource groups (the categories resources are organised in, e.g. Staff, Rooms, Vehicles). Pass `fields` (e.g. id,name) for more than the short summary.
- `scheduleit_get_group`: Get group. One resource group by id with ALL its fields.
- `scheduleit_list_labels`: List labels. List the labels that can be put on events (for example Confirmed, Urgent). Pass `fields` (e.g. id,name) for more than the short summary.
- `scheduleit_list_label_groups`: List label groups. List label groups (the categories that labels are organised in). Pass `fields` (e.g. id,name) for more than the short summary.

### Changes data (7)

- `scheduleit_create_event`: Create event. WRITE: create a new event (booking, shift, job or task) in the Schedule It account, optionally linked to resources. It becomes visible to everyone with access to the schedule, and Schedule It may notify the linked resources according to the account's own notification settings. Confirm the title, dates and resources with the user first.
- `scheduleit_update_event`: Update event. WRITE: change fields of an existing event; only the fields you pass are changed, the rest stay as they are. Passing resource\_ids replaces the whole list of linked resources; an empty string clears notes or a custom field. Changing dates or resources may notify people per the account's notification settings.
- `scheduleit_delete_event`: Delete event. WRITE, DESTRUCTIVE: permanently delete one event or task. It cannot be undone through the API. Only call this when the user clearly asked for this event to be deleted.
- `scheduleit_create_resource`: Create resource. WRITE: add a new resource (a person, room, piece of equipment) to the Schedule It account. It may count toward the account's licensed resources or users. Confirm the details with the user first.
- `scheduleit_update_resource`: Update resource. WRITE: change fields of an existing resource; only the fields you pass are changed. Passing group\_ids replaces the whole list of groups; an empty string clears email or a detail field.
- `scheduleit_create_group`: Create group. WRITE: add a new resource group to the Schedule It account.
- `scheduleit_update_group`: Update group. WRITE: change fields of an existing resource group; only the fields you pass are changed.

### Your UsefulAPI plan (4)

- `scheduleit_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `scheduleit_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Schedule It tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `scheduleit_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Schedule It (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `scheduleit_cancel_subscription`: Cancel the paid plan. Cancel every paid Schedule It subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run scheduleit\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Schedule it in Claude or ChatGPT?

See what is on the schedule and who it is assigned to. Find events that changed since a given time. List the resources of a group with their details. Create an event for a resource. Change or delete an event. Add or change a resource or a resource group. See [what you can do](https://usefulapi.io/schedule-it/#uses) for the details.

### Is this an official Schedule it product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Schedule it. The server calls the Schedule it API with your own Schedule it access, so it sees only the data that your account can see.

### How do I connect Schedule it to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Schedule it by UsefulAPI** and the URL `https://schedule-it.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Account number**, **Login name** and **Password**. Then turn on **Schedule it by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http schedule-it https://schedule-it.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/schedule-it/#connect).

### How do I connect Schedule it to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Schedule it by UsefulAPI** and the URL `https://schedule-it.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Account number**, **Login name** and **Password**. Then install **Schedule it by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Schedule it MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Account number**, **Login name** and **Password**. See [Before you connect](https://usefulapi.io/schedule-it/#setup) for where to find them.

### Do I put my Schedule it key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Account number**, **Login name** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Schedule it credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Schedule it API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Schedule it.

### Can the AI change my Schedule it data?

Yes, if you approve it. 7 of the 15 Schedule it tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`scheduleit_usage_status` is free). They do not change the limits of the Schedule it API, which still apply. Each subscription covers this Schedule it server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `scheduleit_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `scheduleit_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `scheduleit_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Schedule it tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `scheduleit_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Schedule it MCP server page](https://usefulapi.io/schedule-it/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
