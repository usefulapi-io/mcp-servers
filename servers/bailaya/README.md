# BailaYa MCP server

> Read schedules, students and packages; add or change classes, events and students in BailaYa. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BailaYa).

- Server URL: https://bailaya.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bailaya/

## Connect BailaYa to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BailaYa by UsefulAPI, URL https://bailaya.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BailaYa%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbailaya.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bailaya https://bailaya.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bailaya@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BailaYa by UsefulAPI' https://bailaya.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bailaya --url https://bailaya.usefulapi.io/mcp`, then `codex mcp login bailaya`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BailaYa by UsefulAPI, URL https://bailaya.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BailaYa by UsefulAPI, URL https://bailaya.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bailaya.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BailaYa studio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in BailaYa → **Settings → API keys**. Give it the read scopes you want (for example classes:read, students:read, locations:read) and the write scopes only if you want the assistant to change data. The key is bound to one studio and is used only to call the API on your behalf.

## Example requests

- Which classes are on the schedule for this Saturday, and who teaches them?
- Show me the active class packages and their prices.
- Add a salsa class for beginners next Tuesday at 19:00 in room 2, with capacity 12.
- Which students joined this month at the beginner level?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BailaYa server only.

## Tools (28)

### Read only (17)

- `bailaya_list_classes`: List classes. List the studio's classes (scheduled occurrences) with date, time, instructor, room, capacity and price. Needs scope classes:read.
- `bailaya_get_class`: Get a class. Get one class by id. Needs scope classes:read.
- `bailaya_list_events`: List events. List the studio's events (workshops and special sessions) with date, time, instructor and capacity. Needs scope events:read.
- `bailaya_get_event`: Get an event. Get one event by id. Needs scope events:read.
- `bailaya_list_students`: List students. List the studio's students with name, email, phone, level and status. Personal data: use only when the studio owner asks. Needs scope students:read.
- `bailaya_get_student`: Get a student. Get one student by id. Personal data. Needs scope students:read.
- `bailaya_list_team_members`: List team members. List studio team members (staff, instructors, owners, admins), optionally filtered by role. Needs scope team:read.
- `bailaya_get_team_member`: Get a team member. Get one team member by id. Needs scope team:read.
- `bailaya_list_instructors`: List instructors. List the studio's instructors. Needs scope instructors:read.
- `bailaya_get_instructor`: Get an instructor. Get one instructor by id. Needs scope instructors:read.
- `bailaya_list_packages`: List class packages. List class packages (pre-paid bundles of sessions) with price, sessions and validity. Set is\_active to filter. Needs scope packages:read.
- `bailaya_get_package`: Get a class package. Get one class package by id. Needs scope packages:read.
- `bailaya_list_rooms`: List rooms. List the studio's rooms with capacity and location. Needs scope rooms:read.
- `bailaya_get_room`: Get a room. Get one room by id. Needs scope rooms:read.
- `bailaya_list_locations`: List locations. List the studio's locations (primary first). The API is not paginated: every location is returned. Needs scope locations:read.
- `bailaya_get_location`: Get a location. Get one location by id. Needs scope locations:read.
- `bailaya_list_dance_types`: List dance types. List the studio's dance types (studio types) used to tag classes. Includes types hidden from the website. Needs scope classes:read.

### Changes data (7)

- `bailaya_create_class`: Create a class. Create ONE class occurrence on a date. Visible on the studio's booking page. Needs scope classes:write.
- `bailaya_update_class`: Update a class. Change fields of one class (time, instructor, room, capacity, price). Only the fields you pass change. Needs scope classes:write.
- `bailaya_delete_class`: Delete a class. Delete (cancel) one class. Set apply\_to\_series to true to delete every occurrence of a repeating series. Irreversible. Needs scope classes:delete.
- `bailaya_create_event`: Create an event. Create ONE event (workshop or special session) on a date. Visible on the studio's booking page. Needs scope events:write.
- `bailaya_update_event`: Update an event. Change fields of one event (time, host, room, capacity, price). Only the fields you pass change. Needs scope events:write.
- `bailaya_create_student`: Create a student. Add ONE student record to the studio. Personal data. Needs scope students:write.
- `bailaya_update_student`: Update a student. Change fields of one student record (contact details, level, status). Only the fields you pass change. Personal data. Needs scope students:write.

### Your UsefulAPI plan (4)

- `bailaya_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bailaya_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BailaYa tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bailaya_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BailaYa (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bailaya_cancel_subscription`: Cancel the paid plan. Cancel every paid BailaYa subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bailaya\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BailaYa in Claude or ChatGPT?

List the classes with their instructor and room. Review a student's level and status. Check events, rooms and team before a workshop. Add a class to the booking page. Change or delete a class. See [what you can do](https://usefulapi.io/bailaya/#uses) for the details.

### Is this an official BailaYa product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BailaYa. The server calls the BailaYa API with your own BailaYa access, so it sees only the data that your account can see.

### How do I connect BailaYa to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BailaYa by UsefulAPI** and the URL `https://bailaya.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BailaYa studio API key**. Then turn on **BailaYa by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bailaya https://bailaya.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bailaya/#connect).

### How do I connect BailaYa to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BailaYa by UsefulAPI** and the URL `https://bailaya.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BailaYa studio API key**. Then install **BailaYa by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BailaYa MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BailaYa studio API key**. See [Before you connect](https://usefulapi.io/bailaya/#setup) for where to find it.

### Do I put my BailaYa key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BailaYa studio API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BailaYa credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BailaYa API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BailaYa.

### Can the AI change my BailaYa data?

Yes, if you approve it. 7 of the 24 BailaYa tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bailaya_usage_status` is free). They do not change the limits of the BailaYa API, which still apply. Each subscription covers this BailaYa server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bailaya_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bailaya_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bailaya_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BailaYa tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bailaya_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BailaYa MCP server page](https://usefulapi.io/bailaya/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
