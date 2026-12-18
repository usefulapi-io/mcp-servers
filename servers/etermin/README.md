# eTermin MCP server

> List calendars, slots and appointments; book and delete appointments in eTermin. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by eTermin).

- Server URL: https://etermin.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/etermin/

## Connect eTermin to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name eTermin by UsefulAPI, URL https://etermin.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eTermin%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fetermin.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http etermin https://etermin.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install etermin@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'eTermin by UsefulAPI' https://etermin.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add etermin --url https://etermin.usefulapi.io/mcp`, then `codex mcp login etermin`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name eTermin by UsefulAPI, URL https://etermin.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name eTermin by UsefulAPI, URL https://etermin.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://etermin.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eTermin public key** and **eTermin secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find both in your eTermin **account settings** (API). They are used only to sign calls to the eTermin API on your behalf; they are never shown to anyone.

## Example requests

- Which appointments do we have tomorrow in the Berlin calendar?
- Show the free slots for the 60-minute consultation next Monday.
- Book Anna Schmidt for Thursday 10:00 with the main calendar and do not send an email.
- Find the contact with this email and list her appointments.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this eTermin server only.

## Tools (15)

### Read only (8)

- `etermin_list_calendars`: List calendars. List the calendars (bookable resources or staff) in the eTermin account, or one calendar when calendarid is given. Use the ids in the other tools.
- `etermin_list_services`: List services. List the bookable services, or one service when id is given. Filter by service group with service\_group\_id.
- `etermin_list_service_groups`: List service groups. List service groups, or one group when servicegroupid is given.
- `etermin_get_available_slots`: Get available time slots. Get the free booking slots on a day, for one calendar or several, and for one or more services. Set range\_end with range\_search to search a span of days.
- `etermin_get_working_times`: Get working times. Get the weekly working times of one calendar (calendar\_id) or of all calendars (all = true).
- `etermin_list_absences`: List absences. List the absences (holidays, blocked days) of one calendar.
- `etermin_list_appointments`: List appointments. List appointments in a date range (start and end, yyyy-mm-dd), or the appointments of one contact (email or cid), or one appointment (appid or id).
- `etermin_find_contact`: Find a contact. Find a contact by email, external id or contact id (cid).

### Changes data (3)

- `etermin_create_contact`: Create a contact. Create a contact in the eTermin account. With update\_if\_exists = true and an email, an existing contact with that email is updated instead.
- `etermin_create_appointment`: Create an appointment. Book an appointment in a calendar. By default the booking is refused when the slot is taken (check\_slot\_free = true). Only send\_confirmation\_email = true sends an email to the customer.
- `etermin_delete_appointment`: Delete an appointment. Delete an appointment by eTermin id (appid) or by your external id. A customer email needs the external id.

### Your UsefulAPI plan (4)

- `etermin_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `etermin_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the eTermin tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `etermin_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for eTermin (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `etermin_cancel_subscription`: Cancel the paid plan. Cancel every paid eTermin subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run etermin\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with eTermin in Claude or ChatGPT?

Check open slots for a service. Review appointments for a period. Check working times and absences. Book an appointment. Delete an appointment. See [what you can do](https://usefulapi.io/etermin/#uses) for the details.

### Is this an official eTermin product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by eTermin. The server calls the eTermin API with your own eTermin access, so it sees only the data that your account can see.

### How do I connect eTermin to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **eTermin by UsefulAPI** and the URL `https://etermin.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **eTermin public key** and **eTermin secret key**. Then turn on **eTermin by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http etermin https://etermin.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/etermin/#connect).

### How do I connect eTermin to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **eTermin by UsefulAPI** and the URL `https://etermin.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **eTermin public key** and **eTermin secret key**. Then install **eTermin by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted eTermin MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **eTermin public key** and **eTermin secret key**. See [Before you connect](https://usefulapi.io/etermin/#setup) for where to find them.

### Do I put my eTermin key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **eTermin public key** and **eTermin secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my eTermin credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the eTermin API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in eTermin.

### Can the AI change my eTermin data?

Yes, if you approve it. 3 of the 11 eTermin tools can create or change data. The other 8 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`etermin_usage_status` is free). They do not change the limits of the eTermin API, which still apply. Each subscription covers this eTermin server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `etermin_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `etermin_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `etermin_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a eTermin tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `etermin_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [eTermin MCP server page](https://usefulapi.io/etermin/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
