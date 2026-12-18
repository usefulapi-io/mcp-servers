# Placetel MCP server

> Read Placetel calls, recordings, numbers and routing; edit contacts, start calls, send SMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Placetel).

- Server URL: https://placetel.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/placetel/

## Connect Placetel to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Placetel by UsefulAPI, URL https://placetel.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Placetel%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fplacetel.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http placetel https://placetel.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install placetel@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Placetel by UsefulAPI' https://placetel.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add placetel --url https://placetel.usefulapi.io/mcp`, then `codex mcp login placetel`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Placetel by UsefulAPI, URL https://placetel.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Placetel by UsefulAPI, URL https://placetel.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://placetel.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Placetel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Placetel at **Integrations → Web API** (web.placetel.de/integrations/web_api); an API v1 key works too. The key acts with your account's permissions. Your key is used only to call the Placetel API on your behalf; it is never shown to anyone.

## Example requests

- Which calls did we miss today, and who called?
- Show the call detail records for yesterday.
- Which of our phone numbers use which routing, and who is in the sales ring group?
- Add a contact for Anna Schmidt at Muster GmbH, mobile +4915112345678.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Placetel server only.

## Tools (32)

### Read only (23)

- `placetel_get_account`: Get account. The Placetel account this API key belongs to: user id, name, email, company, platform (e.g. PROFI), primary SIP user id and the numbers the key may use.
- `placetel_list_users`: List users. List the web users of the account (main account and sub-users) with name, email, login, type, permissions and numbers. Filter by name, email, login or type.
- `placetel_list_sip_users`: List SIP users (extensions). List SIP users (phone extensions, softphones, fax and trunk lines) with extension number (did), caller id, type, online state and registrations. SIP passwords and PINs are never returned.
- `placetel_get_sip_user`: Get SIP user. One SIP user (extension) by id: sipuid, extension, caller id, type, linked web user, online state and call settings. The SIP password and PINs are never returned.
- `placetel_list_calls`: List incoming calls. Incoming calls (accepted, missed, blocked, voicemail) on one day, today by default: caller number, called number, duration, matching contact, voicemail file URL and unread flag. For a different day pass date.
- `placetel_get_call`: Get call. One incoming call by id: caller, called number, type, duration, contact, voicemail file URL.
- `placetel_list_call_detail_records`: List call detail records. Call detail records (billing view) for one day: from, to, answering SIP user, length in seconds, cost amount and description. date is required.
- `placetel_list_recordings`: List call recordings. Call recordings with direction, from, to, duration, time and the file URL. Filter by direction, number or day.
- `placetel_list_contacts`: List contacts. List the shared phone-book contacts with names, company, phone/mobile/fax numbers, emails, tags and blocked flag. Filter by name, company, email, number or update time. search\_number finds a contact by any of its numbers.
- `placetel_get_contact`: Get contact. One contact by id with all its fields.
- `placetel_list_numbers`: List phone numbers. List the phone numbers of the account with number, E.164 form, name, description, site, activation state and the routing object id that answers them.
- `placetel_get_number`: Get phone number. One phone number by id: number, E.164, name, site, carrier, activation state and routing id.
- `placetel_list_number_profiles`: List number profiles. The routing profiles of a phone number (for example Standard, Holiday, Night) and which one is active. Needs a Placetel plan with number profiles.
- `placetel_list_routings`: List routings. List routing objects (what happens to an incoming call: forward, group, routing plan, IVR, queue, voicemail, API) with their settings and time settings. Filter by update time.
- `placetel_get_routing`: Get routing. One routing object by its id or by the phone number it answers.
- `placetel_list_routing_plans`: List routing plans. List routing plans (time-based call distribution plans) with name, description, ring duration and object counts.
- `placetel_list_groups`: List groups. List ring groups (ring\_all, hunt, monitoring) with members. Filter by name, description or type.
- `placetel_list_sites`: List sites. List company sites (locations) with address and prefix.
- `placetel_list_faxes`: List faxes. In- and outbound faxes with from/to number, status, pages, duration, type and the file URL. Filter by direction or number.
- `placetel_get_fax`: Get fax. One fax by id: numbers, status, status info, pages, retries, report and file URL.
- `placetel_list_call_center_queues`: List call center queues. List call-center queues with name, ring time, loops and prompts. Use the ids to filter call-center calls.
- `placetel_list_call_center_agents`: List call center agents. List call-center agents with name, status, extension, priority and last call time.
- `placetel_list_call_center_calls`: List call center calls. Call-center calls of one day with queue, agent, from/to, answer status, start/end time and time spent in queue. date is required; narrow to queues with queue\_ids.

### Changes data (5)

- `placetel_create_contact`: Create contact. WRITE: create a contact in the shared Placetel phone book. Give at least a name, company or number. Nothing is sent to the contact.
- `placetel_update_contact`: Update contact. WRITE: update the given fields of a contact (omitted fields stay; an empty string clears a text field). tags replaces the whole tag list; blocked=true blocks the caller.
- `placetel_activate_number_profile`: Activate number profile. WRITE: switch the active routing profile of a phone number (for example to Holiday or Night). This changes LIVE call handling for that number immediately: callers are routed differently. Find ids with placetel\_list\_number\_profiles.
- `placetel_initiate_call`: Initiate call. WRITE: start a real phone call. Placetel rings the given SIP user's phone first and, once answered, dials the target number. This places an actual call and call charges apply. Do not use without the user's explicit request.
- `placetel_send_sms`: Send SMS. WRITE: send a real SMS to a phone number from the Placetel account. The recipient receives it immediately and SMS charges apply; it cannot be recalled. Do not use without the user's explicit request and exact text.

### Your UsefulAPI plan (4)

- `placetel_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `placetel_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Placetel tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `placetel_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Placetel (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `placetel_cancel_subscription`: Cancel the paid plan. Cancel every paid Placetel subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run placetel\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Placetel in Claude or ChatGPT?

Find the calls you missed on a day. Review call detail records for a day. Check how numbers are routed, or switch a profile. Check call center queues and agents. Look up, add or update a phone-book contact. Start a call or send an SMS. See [what you can do](https://usefulapi.io/placetel/#uses) for the details.

### Is this an official Placetel product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Placetel. The server calls the Placetel API with your own Placetel access, so it sees only the data that your account can see.

### How do I connect Placetel to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Placetel by UsefulAPI** and the URL `https://placetel.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Placetel API key**. Then turn on **Placetel by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http placetel https://placetel.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/placetel/#connect).

### How do I connect Placetel to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Placetel by UsefulAPI** and the URL `https://placetel.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Placetel API key**. Then install **Placetel by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Placetel MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Placetel API key**. See [Before you connect](https://usefulapi.io/placetel/#setup) for where to find it.

### Do I put my Placetel key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Placetel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Placetel credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Placetel API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Placetel.

### Can the AI change my Placetel data?

Yes, if you approve it. 5 of the 28 Placetel tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`placetel_usage_status` is free). They do not change the limits of the Placetel API, which still apply. Each subscription covers this Placetel server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `placetel_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `placetel_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `placetel_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Placetel tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `placetel_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Placetel MCP server page](https://usefulapi.io/placetel/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
