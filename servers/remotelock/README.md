# RemoteLock MCP server

> Read RemoteLock devices and guests; manage door access and physically lock or unlock doors. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by RemoteLock).

- Server URL: https://remotelock.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/remotelock/

## Connect RemoteLock to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name RemoteLock by UsefulAPI, URL https://remotelock.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=RemoteLock%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fremotelock.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http remotelock https://remotelock.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install remotelock@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'RemoteLock by UsefulAPI' https://remotelock.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add remotelock --url https://remotelock.usefulapi.io/mcp`, then `codex mcp login remotelock`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name RemoteLock by UsefulAPI, URL https://remotelock.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name RemoteLock by UsefulAPI, URL https://remotelock.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://remotelock.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

RemoteLock enables its API per account: email **sales@remotelock.com** and ask for API access. Then open the [RemoteLock developer portal](https://developer.remotelock.com), click **New OAuth Application** and copy the **Client ID** and **Client Secret** (the secret is shown only once). They give this server access to your own account's locks and guest codes, so keep them private; they are used to call the RemoteLock API on your behalf. Requested guest names, door-access schedules, PINs/card numbers and device information pass to your chosen AI client and its LLM provider. When requested, tools can physically lock/unlock doors, create or deactivate guest credentials and grant or revoke door access. Connect only an account and records you are authorized to manage and share. Delete this dedicated OAuth application in RemoteLock to stop future token minting; revoke issued tokens to end existing access. Billing follows the verified RemoteLock account.

## Example requests

- Which of my locks are offline or have a low battery?
- Create a guest code for Jane Smith that works at the Maple St unit from Friday 15:00 to Sunday 11:00.
- Who has access to the front door lock right now?
- Deactivate the access code of the contractor who finished yesterday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per RemoteLock account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per RemoteLock account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per RemoteLock account, 1,000,000 tool calls / month

Each paid plan covers this RemoteLock server only.

## Tools (24)

### Read only (13)

- `remotelock_get_account`: Get account. The RemoteLock account these credentials belong to: name, plan limits and settings. Use it to confirm which account is connected.
- `remotelock_list_locations`: List locations. List the account's locations (properties/sites) with address and time zone. Use the ids to filter devices.
- `remotelock_get_location`: Get location. One location by id.
- `remotelock_list_devices`: List devices (locks). List devices: locks, access-control doors, thermostats, etc., with name, model, battery/connectivity state, lock state and location. Filter by type (e.g. lock) or location.
- `remotelock_get_device`: Get device. One device (lock) by id with its full state: connectivity, battery/power, lock state, auto-lock settings, model and location.
- `remotelock_list_access_persons`: List access users and guests. List the people who can open doors: access users (permanent) and access guests (time-limited), with name, email, status, validity window and their PIN / card number. By default only current and upcoming people; pass status to include expired or deactivated.
- `remotelock_get_access_person`: Get access user or guest. One access user or guest by id, with status, validity window and PIN / card number.
- `remotelock_list_person_accesses`: List a person's door access. List the doors, door groups and locations one access user or guest can open, with sync state per device.
- `remotelock_list_device_accesses`: List who can open a lock. List the access users and guests who have access to one lock (and whether the PIN is synced to it).
- `remotelock_list_door_groups`: List door groups. List door groups (named sets of locks you can grant access to in one step).
- `remotelock_list_group_items`: List the locks in a door group. List the items (locks) that belong to one door group.
- `remotelock_list_notifications`: List notifications (activity). List notifications sent by notification subscriptions: each names the lock (publisher), the event type (unlocked, access\_denied, jammed, power\_level\_low, ...) and an event\_id. Only events that match a subscription appear. Get details with remotelock\_get\_event.
- `remotelock_get_event`: Get event. One event by id (for example from a notification): type, time, source, status, the lock and the person involved, and the method used. The PIN or card used is not returned.

### Changes data (7)

- `remotelock_lock_device`: Lock a lock. WRITE: sends the lock command to a lock (it locks the door). Locking an already locked door changes nothing.
- `remotelock_unlock_device`: Unlock a lock. WRITE, SECURITY-SENSITIVE: sends the unlock command to a lock, which physically unlocks the door. Only call it when the user explicitly asked to unlock this specific door, and set confirm to true.
- `remotelock_create_access_user`: Create a permanent access user. WRITE: creates a permanent access user (an employee, resident or owner) with a PIN and/or card. It creates the person only; use remotelock\_grant\_access to give them doors. The reply includes the PIN. Check remotelock\_list\_access\_persons first to avoid duplicates.
- `remotelock_create_access_guest`: Create a time-limited access guest. WRITE: creates an access guest whose PIN/card only works between starts\_at and ends\_at (local time of the lock). It creates the person only; use remotelock\_grant\_access to give them doors. The reply includes the PIN.
- `remotelock_deactivate_access_person`: Deactivate an access user or guest. WRITE: deactivates an access user or guest, so their PIN/card stops working on every door. The person stays in the account (status deactivated) and is not deleted. Only do it when the user asked.
- `remotelock_grant_access`: Grant door access. WRITE: gives an access user or guest access to a lock, a door group or a location, so their PIN/card opens it. RemoteLock then syncs the code to the lock(s). Optionally limit the hours with an access schedule (access\_schedule\_id, for recurring daily hours) or override a guest's start/end time of day on this door.
- `remotelock_revoke_access`: Revoke door access. WRITE: removes one access grant (an id from remotelock\_list\_person\_accesses), so the person's PIN/card no longer opens that door, door group or location. The person itself stays. Only do it when the user asked.

### Your UsefulAPI plan (4)

- `remotelock_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `remotelock_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the RemoteLock tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `remotelock_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for RemoteLock (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `remotelock_cancel_subscription`: Cancel the paid plan. Cancel every paid RemoteLock subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run remotelock\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with RemoteLock in Claude or ChatGPT?

Check lock status and battery. Review who can open a door. Create time-limited guest access. Deactivate a former guest or contractor. Unlock a specifically requested door. See [what you can do](https://usefulapi.io/remotelock/#uses) for the details.

### Is this an official RemoteLock product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by RemoteLock. The server calls the RemoteLock API with your own RemoteLock access, so it sees only the data that your account can see.

### How do I connect RemoteLock to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **RemoteLock by UsefulAPI** and the URL `https://remotelock.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client ID** and **Client Secret**. Then turn on **RemoteLock by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http remotelock https://remotelock.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/remotelock/#connect).

### How do I connect RemoteLock to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **RemoteLock by UsefulAPI** and the URL `https://remotelock.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client ID** and **Client Secret**. Then install **RemoteLock by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted RemoteLock MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client ID** and **Client Secret**. See [Before you connect](https://usefulapi.io/remotelock/#setup) for where to find them.

### Do I put my RemoteLock key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client ID** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my RemoteLock credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the RemoteLock API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in RemoteLock.

### Can the AI change my RemoteLock data?

Yes, if you approve it. 7 of the 20 RemoteLock tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`remotelock_usage_status` is free). They do not change the limits of the RemoteLock API, which still apply. Each subscription covers this RemoteLock server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `remotelock_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `remotelock_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `remotelock_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a RemoteLock tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `remotelock_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [RemoteLock MCP server page](https://usefulapi.io/remotelock/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
