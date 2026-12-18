# Rinkel MCP server

> Read Rinkel calls, voicemails, contacts and numbers; add call notes, edit contacts, block numbers. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Rinkel).

- Server URL: https://rinkel.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/rinkel/

## Connect Rinkel to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Rinkel by UsefulAPI, URL https://rinkel.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Rinkel%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Frinkel.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http rinkel https://rinkel.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install rinkel@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Rinkel by UsefulAPI' https://rinkel.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add rinkel --url https://rinkel.usefulapi.io/mcp`, then `codex mcp login rinkel`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Rinkel by UsefulAPI, URL https://rinkel.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Rinkel by UsefulAPI, URL https://rinkel.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://rinkel.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rinkel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in **My Rinkel → Settings → Integrations** (API access is included in the Professional and Expert plans). The key gives access to the call data of your whole Rinkel account. It is used only to call the Rinkel API on your behalf and is never shown to anyone; you can delete it in My Rinkel at any time.

## Example requests

- Which calls did we miss this week, and who called more than once?
- Do I have new voicemails? Give me the caller and the length of each.
- Add a note to the last call from +31612345678: wants a quote by Friday.
- Block +31850001234 from calling any of our numbers, reason: spam.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Rinkel server only.

## Tools (31)

### Read only (18)

- `rinkel_list_calls`: List calls. List call detail records (inbound and outbound calls) with date, direction, status (ANSWERED, MISSED, VOICEMAIL, ANSWERING\_SERVICE), duration, external and internal number, the users involved, notes, and (when the account has Rinkel AI insights) the AI summary and sentiment. Use for 'who called today', 'which calls did we miss this week', 'calls longer than 5 minutes'. Newest first by default.
- `rinkel_get_call`: Get a call. Get one call detail record by its Rinkel id (the `id` field of rinkel\_list\_calls): numbers, users, status, duration, notes, voicemail and call-recording ids, AI insights.
- `rinkel_get_call_by_network_id`: Get a call by network call id. Get one call detail record by its network `callId` (the id Rinkel sends in webhook events), optionally with insights and notes.
- `rinkel_get_call_transcription`: Get a call transcription. Get the raw transcription of a call by its network `callId` (needs Rinkel AI insights on the account; 404 when the call has none).
- `rinkel_get_call_recording_url`: Get a call recording URL. Get a temporary URL (valid 3 hours) to stream or download a call recording. The id is `callRecording.id` of a call record. Append `download` as a query parameter to the URL to download instead of stream.
- `rinkel_list_voicemails`: List voicemails. List voicemail messages (call records with status VOICEMAIL): caller, date, duration, whether new, and the voicemail id. Newest first. With is\_new=true Rinkel ignores every other filter and returns only unplayed voicemails.
- `rinkel_count_new_voicemails`: Count new voicemails. Number of voicemails that have not been played yet.
- `rinkel_get_voicemail_url`: Get a voicemail URL. Get a temporary URL (valid 3 hours) to stream or download a voicemail. The id is `voicemail.id` of a call or voicemail record.
- `rinkel_list_contacts`: List contacts. List the contacts shared with everyone in the account (plus the Rinkel system contact, tag 'system'): names, company, phone numbers, email.
- `rinkel_get_contact`: Get a contact. Get one contact by id.
- `rinkel_find_contact_by_number`: Find a contact by phone number. Find the contact that owns a phone number (E.164 such as +31612345678 works best). `found: false` when no contact has it.
- `rinkel_list_users`: List users. List the account's users: name, email, phone number, role (ADMIN, USER, ANSWERINGSERVICE), availability schedule and status, and `fixed`/device info (`deviceId` is needed to start a call).
- `rinkel_get_user`: Get a user. Get one user by id, including preferences, notification settings, schedule and `deviceId`.
- `rinkel_list_numbers`: List phone numbers. List the account's Rinkel phone numbers: id, label, number, status (ACTIVE, SUSPENDED, PENDING\_PORTING\_IN ...), activation date and the users assigned.
- `rinkel_get_number`: Get a phone number. Get one Rinkel number with its full dial plan: greeting, business hours schedule, call forwarding targets and ring logic, voice menu, call recording and caller-id settings.
- `rinkel_list_recordings`: List greeting recordings. List the uploaded audio recordings used in the dial plan (greetings, announcements, voice-over scripts): name, description, duration and where each is used. Not call recordings.
- `rinkel_list_webhooks`: List webhooks. List the webhook subscriptions (events incomingCall, outgoingCall, callStart, callEnd, callInsights) with URL and active flag. Webhooks need the Expert plan.
- `rinkel_validate_phone_number`: Validate a phone number. Check a phone number for a country and return its normalised form. With check\_inventory=true Rinkel also checks whether the number is available to order.

### Changes data (9)

- `rinkel_add_call_note`: Add a call note. WRITE: add a note to a call record (visible to everyone in the account who sees the call). The id is the call record's `id`; if Rinkel answers 404, retry with the record's `callId`.
- `rinkel_update_call_note`: Update a call note. WRITE: replace the text of an existing note on a call record (the note id is in `notes[].id` of the call record).
- `rinkel_delete_call_note`: Delete a call note. WRITE, irreversible: delete one note from a call record. Needs confirm=true after the user approved it.
- `rinkel_create_contact`: Create a contact. WRITE: create a contact. It is shared with everyone in the Rinkel account (all users see it and calls from its numbers show its name).
- `rinkel_update_contact`: Update a contact. WRITE: update a contact (PUT semantics). `numbers` is required and REPLACES all stored numbers, and an omitted default\_outbound\_number\_id CLEARS it; omitted names, company and email keep their stored value. Read the contact first (rinkel\_get\_contact) and resend what must stay. The system contact cannot be changed.
- `rinkel_delete_contact`: Delete a contact. WRITE, irreversible: delete a contact for the whole account. Needs confirm=true after the user approved it. The Rinkel system contact cannot be deleted.
- `rinkel_block_number`: Block a number. WRITE: block a number from calling ANY of the account's numbers. Accepts an E.164 number, 'anonymous', or a prefix wildcard such as '+31\*' (a wildcard must end the value and include a country code; a broad wildcard blocks every caller from that country). Undo with rinkel\_unblock\_number.
- `rinkel_unblock_number`: Unblock a number. WRITE: remove a number (or the same wildcard pattern that was blocked) from the block list so it can call again.
- `rinkel_start_call`: Start an outgoing call. WRITE, COSTS CALL MINUTES: starts a real phone call. Rinkel rings the given user device first and, once it is answered, dials `to` using the chosen Rinkel number as caller id, so call charges apply to the account and the person called sees the number. Needs confirm=true, set only after the user explicitly asked to place this call. Get device\_id from rinkel\_list\_users (`fixed`/device info or `deviceId`) and number\_id from rinkel\_list\_numbers.

### Your UsefulAPI plan (4)

- `rinkel_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `rinkel_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Rinkel tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `rinkel_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Rinkel (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `rinkel_cancel_subscription`: Cancel the paid plan. Cancel every paid Rinkel subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run rinkel\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Rinkel in Claude or ChatGPT?

Find missed calls and repeat callers. Check new voicemails. Read a call transcription or get a recording link. Add or change a note on a call. Look up, add or update a contact. Block or unblock a phone number. See [what you can do](https://usefulapi.io/rinkel/#uses) for the details.

### Is this an official Rinkel product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Rinkel. The server calls the Rinkel API with your own Rinkel access, so it sees only the data that your account can see.

### How do I connect Rinkel to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Rinkel by UsefulAPI** and the URL `https://rinkel.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Rinkel API key**. Then turn on **Rinkel by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http rinkel https://rinkel.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/rinkel/#connect).

### How do I connect Rinkel to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Rinkel by UsefulAPI** and the URL `https://rinkel.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Rinkel API key**. Then install **Rinkel by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Rinkel MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Rinkel API key**. See [Before you connect](https://usefulapi.io/rinkel/#setup) for where to find it.

### Do I put my Rinkel key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Rinkel API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Rinkel credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Rinkel API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Rinkel.

### Can the AI change my Rinkel data?

Yes, if you approve it. 9 of the 27 Rinkel tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`rinkel_usage_status` is free). They do not change the limits of the Rinkel API, which still apply. Each subscription covers this Rinkel server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `rinkel_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `rinkel_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `rinkel_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Rinkel tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `rinkel_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Rinkel MCP server page](https://usefulapi.io/rinkel/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
