# Kisi MCP server

> Read Kisi places, doors, users, groups, access rights and access logs (no unlocking). A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kisi).

- Server URL: https://kisi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kisi/

## Connect Kisi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kisi by UsefulAPI, URL https://kisi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kisi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkisi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kisi https://kisi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kisi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kisi by UsefulAPI' https://kisi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kisi --url https://kisi.usefulapi.io/mcp`, then `codex mcp login kisi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kisi by UsefulAPI, URL https://kisi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kisi by UsefulAPI, URL https://kisi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kisi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kisi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In the Kisi Dashboard click your name (top right) → **My Account → API → Add API Key** (organization admin or owner rights needed; the key is shown once). Your key is used only to call the Kisi API on your behalf; it is never shown to anyone.

## Example requests

- Which doors are online, and which are currently locked down?
- Who has access to the main office group?
- Who came into the downtown office yesterday?
- Which access cards are deactivated or unassigned?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kisi server only.

## Tools (24)

### Read only (19)

- `kisi_get_current_user`: Get the current user. The Kisi user the API key belongs to (id, name, email, organization). Good first call.
- `kisi_get_organization`: Get the organization. The current Kisi organization (name, domain, settings summary).
- `kisi_list_places`: List places. List places (sites/buildings) in the organization with address, time zone and lock/member counts.
- `kisi_get_place`: Get a place. One place by id, including lockdown state.
- `kisi_list_locks`: List locks (doors). List locks/doors with their state: online, unlocked, locked\_down, configured, place and floor. Filter to find offline or locked-down doors.
- `kisi_get_lock`: Get a lock (door). One lock/door by id: online/unlocked/locked-down state, place, floor, settings.
- `kisi_list_groups`: List access groups. List access groups (who-can-open-what bundles of doors). Filter by place or by a lock to see which groups open that door.
- `kisi_get_group`: Get an access group. One access group by id (name, description, place, member/lock counts, restrictions).
- `kisi_list_group_locks`: List a group's locks. The locks/doors an access group opens.
- `kisi_list_users`: List users. List users (members) of the organization. Filter by group or place (users with access there), email, or free text over name/email/notes. Sort by last unlock.
- `kisi_get_user`: Get a user. One user by id.
- `kisi_list_role_assignments`: List role assignments (access rights). Who holds which role where: a user/team/guest's role on the organization, a place or a group (group members = door access). Filter by user, group, place or role.
- `kisi_list_cards`: List access cards. List access cards with status (activated/deactivated/unassigned), assignee and last use.
- `kisi_list_presences`: List presences at a place. Who was present at a place on a given day (derived from unlocks): actor, first/last unlock, last door.
- `kisi_list_schedules`: List schedules. Time rules: when a group's access is allowed, when doors auto-unlock (unlock timer), first-to-arrive, elevator permit timers. Filter by consequence or by the group/lock it applies to.
- `kisi_list_controllers`: List controllers. Kisi controllers (door hardware hubs) with online/offline status. Filter by place, lock or status.
- `kisi_list_readers`: List readers. Kisi readers (card/phone readers at doors) with model and online/offline status.
- `kisi_get_event_set`: Get an event set page. Read an event set from kisi\_search\_events: its status and events. Pass the previous page's cursor for the next page.
- `kisi_list_event_types`: List event types. All event type names usable as the type filter of kisi\_search\_events (e.g. lock.unlock).

### Changes data (1)

- `kisi_search_events`: Search access events. Search the access log (unlocks, denied attempts, lockdowns, admin changes) and return the first page. This CREATES a temporary saved search in Kisi (an event set, cursor-paginated, kept ~24 h); it changes no door, user or access right. Defaults to the past 90 days, the maximum width. If status is still in\_progress or cursor is set, call kisi\_get\_event\_set with the returned id.

### Your UsefulAPI plan (4)

- `kisi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kisi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kisi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kisi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kisi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kisi_cancel_subscription`: Cancel the paid plan. Cancel every paid Kisi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kisi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kisi in Claude or ChatGPT?

Check which doors, controllers and readers are offline. See who has access to which doors. See who was present at a place on a day. Check access cards and their status. Search the access log for unlocks and denied attempts. See [what you can do](https://usefulapi.io/kisi/#uses) for the details.

### Is this an official Kisi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kisi. The server calls the Kisi API with your own Kisi access, so it sees only the data that your account can see.

### How do I connect Kisi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kisi by UsefulAPI** and the URL `https://kisi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kisi API key**. Then turn on **Kisi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kisi https://kisi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kisi/#connect).

### How do I connect Kisi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kisi by UsefulAPI** and the URL `https://kisi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kisi API key**. Then install **Kisi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kisi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kisi API key**. See [Before you connect](https://usefulapi.io/kisi/#setup) for where to find it.

### Do I put my Kisi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kisi API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kisi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kisi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kisi.

### Can the AI change my Kisi data?

Yes, if you approve it. 1 of the 20 Kisi tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kisi_usage_status` is free). They do not change the limits of the Kisi API, which still apply. Each subscription covers this Kisi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kisi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kisi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kisi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kisi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kisi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kisi MCP server page](https://usefulapi.io/kisi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
