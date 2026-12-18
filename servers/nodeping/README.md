# NodePing MCP server

> Read NodePing checks, uptime, results and events; mute checks, manage maintenance and schedules. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by NodePing).

- Server URL: https://nodeping.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/nodeping/

## Connect NodePing to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name NodePing by UsefulAPI, URL https://nodeping.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NodePing%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fnodeping.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http nodeping https://nodeping.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install nodeping@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'NodePing by UsefulAPI' https://nodeping.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add nodeping --url https://nodeping.usefulapi.io/mcp`, then `codex mcp login nodeping`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name NodePing by UsefulAPI, URL https://nodeping.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name NodePing by UsefulAPI, URL https://nodeping.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://nodeping.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NodePing API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in NodePing → **Account Settings** (API token). API access needs a plan that includes it; SubAccounts have no token. Your token is used only to call the NodePing API on your behalf; it is never shown to anyone.

## Example requests

- Is anything down or disabled across my monitors right now?
- What was my website check's uptime for the last month?
- Which alert notifications were sent in the last few days?
- Mute alerts for my staging site check until tomorrow morning.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this NodePing server only.

## Tools (32)

### Read only (18)

- `nodeping_get_account`: Get account. The NodePing account the token belongs to (name, status, timezone, next billing date, default probe locations), or a SubAccount with customer\_id.
- `nodeping_list_checks`: List checks. List monitoring checks with label, type, target, interval, enabled state and pass/fail (state 1 = passing, 0 = failing; firstdown = when the current outage began). Filter client-side by status, type or label text. Compact by default; set detail=true for the full (scrubbed) check objects.
- `nodeping_get_check`: Get check. One check by id with its full (scrubbed) configuration. Optionally include its latest result and uptime.
- `nodeping_get_check_results`: Get check results. Raw results of a check, newest first by default: pass/fail (su), run time (rt, ms), message (m), status text (sc), start (s) and the probe location (l). Use span (hours) or start/end (ms epoch, ISO 8601 or RFC 2822; GMT unless a zone is given) to bound it.
- `nodeping_get_check_uptime`: Get check uptime. Uptime percentage of a check per day or month (enabled and down milliseconds plus uptime %), with a total.
- `nodeping_get_check_events`: Get check events. Down and disabled events of a check (start, end, message, open) newest first: an incident history. limit=1 returns the most recent event.
- `nodeping_get_current_events`: Get current events. Everything that is down or disabled right now across the account (type, label, since when). The quickest 'what is broken' view.
- `nodeping_get_check_summary`: Get check hourly summary. Hourly summary of a check's results: count, min, max and average run time per UTC hour.
- `nodeping_list_notifications`: List notifications sent. The alert notifications NodePing sent (who, when, what), for one check or for the whole account, newest first. Contact addresses that are webhook URLs or keys are masked.
- `nodeping_list_contacts`: List contacts. All notification contacts with their addresses (email, SMS, webhook, Slack, ...). Webhook/Slack/PagerDuty/Pushover addresses are masked. Address ids are what contact groups and checks reference.
- `nodeping_get_contact`: Get contact. One contact by id with its addresses (secret-like addresses masked).
- `nodeping_list_contact_groups`: List contact groups. Contact groups (name and member address ids), keyed by group id.
- `nodeping_list_schedules`: List notification schedules. Notification schedules (per-weekday time windows a contact is alerted in).
- `nodeping_get_schedule`: Get notification schedule. One notification schedule by name (for example Days or All) with its seven weekday entries.
- `nodeping_list_notification_profiles`: List notification profiles. Notification profiles: named sets of contacts/groups with delay and schedule, reusable across checks.
- `nodeping_list_maintenance`: List maintenance windows. Scheduled and ad-hoc maintenance entries (checks they disable, cron, duration, next run, last runs).
- `nodeping_get_maintenance`: Get maintenance window. One maintenance entry by id.
- `nodeping_get_probe_info`: Get probe locations. NodePing's probe servers (two-letter codes) or regions (nam, lam, eur, eao, wlw): the values a check's run locations use.

### Changes data (10)

- `nodeping_update_check`: Update check settings. WRITE: change a check's label, description, tags, target, timeout (threshold seconds) or re-checks before alert (sens). Only the fields you pass change. It does not enable the check, create checks or touch billing.
- `nodeping_mute_check`: Mute or unmute check. WRITE: mute a check's notifications (the check keeps running and recording) until a time or indefinitely, or unmute it. mute\_until is a future time in ms since the epoch; omit it with mute=true to mute until unmuted.
- `nodeping_disable_check`: Disable check. WRITE: stop a check from running (enabled=false); its history is kept. Re-enabling is done in the NodePing app (it changes the number of billed checks).
- `nodeping_create_adhoc_maintenance`: Create ad-hoc maintenance. WRITE: create a one-off maintenance window that disables the listed checks for duration\_minutes and re-enables them afterwards (no alerts meanwhile). Created inactive unless start\_now=true, which starts it immediately.
- `nodeping_delete_maintenance`: Delete maintenance entry. WRITE (destructive): remove a maintenance entry.
- `nodeping_create_contact_group`: Create contact group. WRITE: create a contact group from existing contact address ids.
- `nodeping_update_contact_group`: Update contact group. WRITE: rename a contact group and/or replace its member list (send the FULL list; omitted members are removed).
- `nodeping_delete_contact_group`: Delete contact group. WRITE (destructive): delete a contact group. Checks that notify the group lose that notification target.
- `nodeping_put_schedule`: Create or update notification schedule. WRITE: create or update a notification schedule. NodePing stores all seven weekdays at once, so for an existing schedule the weekdays you pass are merged into its current ones; a new schedule needs all seven. Per weekday: time1/time2 window (24h), exclude to invert it, disabled for no alerts, allday for always. GET then PUT /schedules/{name}.
- `nodeping_delete_schedule`: Delete notification schedule. WRITE (destructive): delete a notification schedule by name.

### Your UsefulAPI plan (4)

- `nodeping_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `nodeping_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the NodePing tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `nodeping_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for NodePing (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `nodeping_cancel_subscription`: Cancel the paid plan. Cancel every paid NodePing subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run nodeping\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with NodePing in Claude or ChatGPT?

See what is down or disabled right now. Review a check's incidents, uptime and response times. Review who was alerted and who gets alerts. Mute, disable or change a check. Create, review or delete maintenance windows. Manage contact groups and notification schedules. See [what you can do](https://usefulapi.io/nodeping/#uses) for the details.

### Is this an official NodePing product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by NodePing. The server calls the NodePing API with your own NodePing access, so it sees only the data that your account can see.

### How do I connect NodePing to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **NodePing by UsefulAPI** and the URL `https://nodeping.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **NodePing API token**. Then turn on **NodePing by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http nodeping https://nodeping.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/nodeping/#connect).

### How do I connect NodePing to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **NodePing by UsefulAPI** and the URL `https://nodeping.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **NodePing API token**. Then install **NodePing by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted NodePing MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **NodePing API token**. See [Before you connect](https://usefulapi.io/nodeping/#setup) for where to find it.

### Do I put my NodePing key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **NodePing API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my NodePing credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the NodePing API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in NodePing.

### Can the AI change my NodePing data?

Yes, if you approve it. 10 of the 28 NodePing tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`nodeping_usage_status` is free). They do not change the limits of the NodePing API, which still apply. Each subscription covers this NodePing server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `nodeping_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `nodeping_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `nodeping_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a NodePing tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `nodeping_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [NodePing MCP server page](https://usefulapi.io/nodeping/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
