# WaiverFile MCP server

> Read WaiverFile waivers, events, forms and SMS opt-ins; create and update events, invite managers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by WaiverFile).

- Server URL: https://waiverfile.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/waiverfile/

## Connect WaiverFile to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name WaiverFile by UsefulAPI, URL https://waiverfile.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=WaiverFile%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fwaiverfile.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http waiverfile https://waiverfile.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install waiverfile@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'WaiverFile by UsefulAPI' https://waiverfile.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add waiverfile --url https://waiverfile.usefulapi.io/mcp`, then `codex mcp login waiverfile`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name WaiverFile by UsefulAPI, URL https://waiverfile.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name WaiverFile by UsefulAPI, URL https://waiverfile.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://waiverfile.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WaiverFile API key** and **WaiverFile Site ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In WaiverFile open **Settings → API → API keys**. Click **Create a Key** if you have none, click **Show** to reveal the key, and copy the **Site ID** shown below it. The key gives access to your signers' personal data and can create events; revoke it there at any time. Your key is used only to call the WaiverFile API on your behalf; it is never shown to anyone.

## Example requests

- Who signed a waiver for tomorrow's events?
- How many waivers were signed last month?
- Find the waiver signed by jane@example.com.
- Create an event 'Saturday kayak tour' on 2026-11-07 from 09:00 to 12:00 UTC.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this WaiverFile server only.

## Tools (21)

### Read only (13)

- `waiverfile_get_site`: Get site details. Details of the WaiverFile site (WaiverSite) this API key belongs to: name, settings and plan information as WaiverFile reports them.
- `waiverfile_list_waiver_forms`: List waiver forms. List the waiver forms of the site (name, id, which fields they collect: email, address, phone, date of birth, minimum age, signature). Active forms by default; set include\_deleted for all forms including deleted ones. Use the form ids when creating or updating events.
- `waiverfile_list_events`: List events by date range. List waiver events (a class, tour, party or session that collects waivers) whose date falls in a range, optionally only one event category. Each event has an id, name, start/end, headcount and spots remaining. Dates are UTC.
- `waiverfile_list_upcoming_events`: List upcoming events. List upcoming waiver events between two dates (UTC), for example the next 7 days.
- `waiverfile_list_event_categories`: List event categories. List the event categories of the site (id and name). Use the ids to filter events or to put a new event in a category.
- `waiverfile_get_event_waivers`: Get waivers for an event. The waivers collected for one event: who signed, when, and the participants. Personal data of signers.
- `waiverfile_search_waivers`: Search waivers. Search signed waivers by free-text terms (a signer's name, email or phone). Personal data of signers.
- `waiverfile_get_waiver`: Get a waiver. One signed waiver by id: signer, date signed, participants, collected form data, event and the agreement text. Set lite for only the collected form data (no agreement text or event info). Signature and image bytes are never returned.
- `waiverfile_find_waivers_by_reference`: Find waivers by reference id. Find waivers by the reference ids an outside booking or reservation system attached to them (referenceID1, 2, 3). Give at least one of reference\_id\_1/2/3, or reference\_id\_any to match all three fields.
- `waiverfile_list_waivers`: List waivers by date range. A page of the waivers signed in a date range. Set lite for only the collected form data (smaller). For a flat export with custom form columns use waiverfile\_export\_waiver\_data; for totals use waiverfile\_count\_waivers. Personal data of signers.
- `waiverfile_export_waiver_data`: Export waiver data. A page of flat waiver rows for a date range (the data behind the WaiverFile export): standard fields, optionally every custom form field as a column, and participants either as one comma-separated column or one row each. Personal data of signers.
- `waiverfile_count_waivers`: Count waivers in a date range. How many waivers a date range holds: record\_count (GetWaiverDataCount, the rows waiverfile\_export\_waiver\_data pages through) and waiver\_count (GetAllWaiversByDateRangePageCount, which WaiverFile documents as the number of waivers in the range, used to work out the pages of waiverfile\_list\_waivers). pages\_at\_page\_size is waiver\_count divided by page\_size (default 25), rounded up.
- `waiverfile_list_sms_subscribers`: List SMS subscribers. SMS marketing subscribers (phone numbers) that opted in during a date range, or with opted\_out set the ones that opted out. Dates are UTC. Personal data.

### Changes data (4)

- `waiverfile_create_event`: Create an event. Create a waiver event (a class, tour or session that collects waivers) with a name and a start/end time (UTC). Optionally an all-day flag, category, location, signing cut-off, participant limit and which waiver forms to attach (default: WaiverFile's own choice, see list\_waiver\_forms). Not idempotent: calling twice creates two events. Sends no email.
- `waiverfile_update_event`: Update an event. Update an existing event. WaiverFile replaces the whole event, so name, start, end and all\_day are required and anything left out is reset: category\_id empty = no category, waiver\_form\_ids empty = ALL active forms are attached. Read the event first (waiverfile\_list\_events) and send its current values for the fields you do not change. Same input twice gives the same result.
- `waiverfile_invite_event_managers`: Invite event managers. SENDS EMAIL: invites people (by email address) to manage one event; they can log in to WaiverFile and see its signers and participants, with the fields set in the account settings. WaiverFile emails each address, with your optional message in the body (skip\_email\_if\_account\_exists suppresses the email for people who already have an account). Cannot be undone by this server except with the vendor's own remove-managers action. Requires confirm=true after the user approved it.
- `waiverfile_create_event_category`: Create an event category. Create an event category (a label to group events). Not idempotent: calling twice with the same name creates two categories.

### Your UsefulAPI plan (4)

- `waiverfile_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `waiverfile_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the WaiverFile tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `waiverfile_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for WaiverFile (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `waiverfile_cancel_subscription`: Cancel the paid plan. Cancel every paid WaiverFile subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run waiverfile\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with WaiverFile in Claude or ChatGPT?

See who signed a waiver for an event. Find a signed waiver by name, email or phone. Count or list the waivers of a date range. Check who opted in to or out of SMS marketing. Create or update an event. Invite managers to an event. See [what you can do](https://usefulapi.io/waiverfile/#uses) for the details.

### Is this an official WaiverFile product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by WaiverFile. The server calls the WaiverFile API with your own WaiverFile access, so it sees only the data that your account can see.

### How do I connect WaiverFile to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **WaiverFile by UsefulAPI** and the URL `https://waiverfile.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **WaiverFile API key** and **WaiverFile Site ID**. Then turn on **WaiverFile by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http waiverfile https://waiverfile.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/waiverfile/#connect).

### How do I connect WaiverFile to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **WaiverFile by UsefulAPI** and the URL `https://waiverfile.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **WaiverFile API key** and **WaiverFile Site ID**. Then install **WaiverFile by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted WaiverFile MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **WaiverFile API key** and **WaiverFile Site ID**. See [Before you connect](https://usefulapi.io/waiverfile/#setup) for where to find them.

### Do I put my WaiverFile key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **WaiverFile API key** and **WaiverFile Site ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my WaiverFile credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the WaiverFile API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in WaiverFile.

### Can the AI change my WaiverFile data?

Yes, if you approve it. 4 of the 17 WaiverFile tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`waiverfile_usage_status` is free). They do not change the limits of the WaiverFile API, which still apply. Each subscription covers this WaiverFile server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `waiverfile_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `waiverfile_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `waiverfile_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a WaiverFile tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `waiverfile_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [WaiverFile MCP server page](https://usefulapi.io/waiverfile/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
