# DialMyCalls MCP server

> Manage DialMyCalls contacts and groups; read broadcasts; send text and voice broadcasts on approval. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by DialMyCalls).

- Server URL: https://dialmycalls.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/dialmycalls/

## Connect DialMyCalls to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name DialMyCalls by UsefulAPI, URL https://dialmycalls.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=DialMyCalls%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdialmycalls.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http dialmycalls https://dialmycalls.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install dialmycalls@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'DialMyCalls by UsefulAPI' https://dialmycalls.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add dialmycalls --url https://dialmycalls.usefulapi.io/mcp`, then `codex mcp login dialmycalls`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name DialMyCalls by UsefulAPI, URL https://dialmycalls.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name DialMyCalls by UsefulAPI, URL https://dialmycalls.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://dialmycalls.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DialMyCalls API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Log in to DialMyCalls and open [account management](https://www.dialmycalls.com/members/v2/management.php) and find **API Info** to copy your API key. Your key is used only to call the DialMyCalls API on your behalf; it is never shown to anyone.

## Example requests

- How many credits are left on my DialMyCalls account?
- Show my last 10 text broadcasts and how many were delivered.
- List the contacts in my Volunteers group.
- Draft a text to my Volunteers group about Saturday's cleanup and show me the preview before sending.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this DialMyCalls server only.

## Tools (32)

### Read only (20)

- `dialmycalls_get_account`: Get DialMyCalls account. Get the account: credits available (calls and texts spend credits) and the account creation date.
- `dialmycalls_list_contacts`: List contacts. List contacts in the account (name, phone, email, groups), 100 per page.
- `dialmycalls_list_contacts_in_group`: List contacts in a group. List the contacts that belong to one contact group (from dialmycalls\_list\_groups), 100 per page.
- `dialmycalls_get_contact`: Get a contact. Get one contact by id.
- `dialmycalls_list_groups`: List contact groups. List contact groups with their contact counts, 100 per page.
- `dialmycalls_get_group`: Get a contact group. Get one contact group (name, contacts\_count) by id.
- `dialmycalls_list_recordings`: List voice recordings. List voice recordings (the messages a call broadcast can play): id, name, type, length, processed. A call needs a processed recording.
- `dialmycalls_get_recording`: Get a recording. Get one voice recording by id (includes its audio file url and whether it is processed and ready).
- `dialmycalls_list_caller_ids`: List caller IDs. List caller ID phone numbers on the account (id, name, phone, approved). A call broadcast needs an approved caller ID.
- `dialmycalls_list_keywords`: List text keywords. List text-message keywords (id, keyword, status). A text broadcast must be tied to one active keyword.
- `dialmycalls_list_shortcodes`: List shortcodes. List shortcodes available to send texts from.
- `dialmycalls_list_do_not_contacts`: List do-not-contact numbers. List phone numbers on the account's do-not-contact lists (type call or text); these opted out.
- `dialmycalls_list_calls`: List call broadcasts. List voice call broadcasts (name, recording, recipients, credit cost, send time), 100 per page.
- `dialmycalls_get_call`: Get a call broadcast. Get one voice call broadcast by id (name, recipients, credit cost, send time, pending\_cancel).
- `dialmycalls_list_call_recipients`: List call recipients. List the recipients of a call broadcast with the result per number (answered, voicemail, busy, no answer...), 100 per page.
- `dialmycalls_list_texts`: List text broadcasts. List outgoing text (SMS) broadcasts (name, recipients, credit cost, send time), 100 per page.
- `dialmycalls_get_text`: Get a text broadcast. Get one outgoing text broadcast by id (name, recipients, credit cost, send time, pending\_cancel).
- `dialmycalls_list_text_recipients`: List text recipients. List the recipients of a text broadcast with the delivery status per number (delivered, undeliverable, queued...), 100 per page.
- `dialmycalls_list_incoming_texts`: List incoming texts. List text messages people sent to the account's numbers (from, to, message, time), 100 per page.
- `dialmycalls_get_incoming_text`: Get an incoming text. Get one incoming text message by id.

### Changes data (8)

- `dialmycalls_create_contact`: Create a contact. Add a contact (phone number required) to the contact list, optionally into contact groups. Sends nothing to the contact.
- `dialmycalls_update_contact`: Update a contact. Update a contact. DialMyCalls requires the phone number on every update. Fields you omit are left as they are; if you pass group\_ids the contact's groups are REPLACED by that list.
- `dialmycalls_create_group`: Create a contact group. Create an empty contact group. Sends nothing.
- `dialmycalls_create_recording_tts`: Create a text-to-speech recording. Create a voice recording from text (text-to-speech) that a call broadcast can then play. Makes no call and sends nothing.
- `dialmycalls_send_call`: Send a voice call broadcast (spends credits). Send (or schedule) an automated VOICE CALL broadcast that plays a recording to real people. THIS SPENDS ACCOUNT CREDITS AND PHONES THE RECIPIENTS; it cannot be undone once it goes out (a scheduled one can be stopped with dialmycalls\_cancel\_call). Needs an approved caller\_id (dialmycalls\_list\_caller\_ids) and a processed recording (dialmycalls\_list\_recordings or dialmycalls\_create\_recording\_tts). Ask the user to approve the recipients, recording and time first; with confirm false nothing is sent and a preview is returned.
- `dialmycalls_cancel_call`: Cancel a call broadcast. Cancel an outgoing or scheduled call broadcast that has not finished. Calls already placed are not undone.
- `dialmycalls_send_text`: Send a text (SMS) broadcast (spends credits). Send (or schedule) a TEXT MESSAGE (SMS) broadcast to real people. THIS SPENDS ACCOUNT CREDITS AND TEXTS THE RECIPIENTS; it cannot be undone once it goes out (a scheduled one can be stopped with dialmycalls\_cancel\_text). Needs an active keyword (dialmycalls\_list\_keywords). Up to 10 messages per broadcast. Ask the user to approve the recipients, wording and time first; with confirm false nothing is sent and a preview is returned.
- `dialmycalls_cancel_text`: Cancel a text broadcast. Cancel an outgoing or scheduled text broadcast that has not finished. Texts already sent are not undone.

### Your UsefulAPI plan (4)

- `dialmycalls_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `dialmycalls_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the DialMyCalls tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `dialmycalls_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for DialMyCalls (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `dialmycalls_cancel_subscription`: Cancel the paid plan. Cancel every paid DialMyCalls subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run dialmycalls\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with DialMyCalls in Claude or ChatGPT?

Check your credits and recent broadcasts. See who received a broadcast and the result. Read incoming texts and do-not-contact numbers. Add or update contacts, or create a group. Preview, send, schedule or cancel a text broadcast. Create a voice recording and send a call broadcast. See [what you can do](https://usefulapi.io/dialmycalls/#uses) for the details.

### Is this an official DialMyCalls product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by DialMyCalls. The server calls the DialMyCalls API with your own DialMyCalls access, so it sees only the data that your account can see.

### How do I connect DialMyCalls to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **DialMyCalls by UsefulAPI** and the URL `https://dialmycalls.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **DialMyCalls API key**. Then turn on **DialMyCalls by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http dialmycalls https://dialmycalls.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/dialmycalls/#connect).

### How do I connect DialMyCalls to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **DialMyCalls by UsefulAPI** and the URL `https://dialmycalls.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **DialMyCalls API key**. Then install **DialMyCalls by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted DialMyCalls MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **DialMyCalls API key**. See [Before you connect](https://usefulapi.io/dialmycalls/#setup) for where to find it.

### Do I put my DialMyCalls key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **DialMyCalls API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my DialMyCalls credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the DialMyCalls API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in DialMyCalls.

### Can the AI change my DialMyCalls data?

Yes, if you approve it. 8 of the 28 DialMyCalls tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`dialmycalls_usage_status` is free). They do not change the limits of the DialMyCalls API, which still apply. Each subscription covers this DialMyCalls server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `dialmycalls_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `dialmycalls_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `dialmycalls_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a DialMyCalls tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `dialmycalls_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [DialMyCalls MCP server page](https://usefulapi.io/dialmycalls/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
