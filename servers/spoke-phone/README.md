# Spoke Phone MCP server

> Read Spoke calls, transcripts, directory and users; manage phonebook contacts and send SMS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Spoke Phone).

- Server URL: https://spoke-phone.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/spoke-phone/

## Connect Spoke Phone to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Spoke Phone by UsefulAPI, URL https://spoke-phone.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Spoke%20Phone%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fspoke-phone.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http spoke-phone https://spoke-phone.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install spoke-phone@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Spoke Phone by UsefulAPI' https://spoke-phone.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add spoke-phone --url https://spoke-phone.usefulapi.io/mcp`, then `codex mcp login spoke-phone`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Spoke Phone by UsefulAPI, URL https://spoke-phone.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Spoke Phone by UsefulAPI, URL https://spoke-phone.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://spoke-phone.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OAuth 2.0 Client ID** and **OAuth 2.0 Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An administrator creates the key in the Spoke account portal: **Settings → Other → Developers → API key**. It shows an OAuth 2.0 Client ID and Client Secret. They are used only to call the Spoke API on your behalf and to derive a private account id.

## Example requests

- Which calls did we miss yesterday, and which team was each one assigned to?
- Who on the sales team is available right now?
- Show the AI summary of my last call with +44 20 7123 4567.
- Send an SMS from the support number to +44 7700 900123 saying we have fixed the issue.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Spoke Phone server only.

## Tools (31)

### Read only (24)

- `spokephone_list_calls`: List calls. List call records (oldest first by default; pass sortOrder descending for the latest calls), with caller, direction, duration, assigned user/team and recording URLs. Filter by time window or the external party's number. Returns { meta: { next }, calls }.
- `spokephone_get_call`: Get a call. Get one call record by call id.
- `spokephone_get_call_recording`: Get a call recording. Get the details and download URL of one recording of a call.
- `spokephone_list_call_content_analysis`: List a call's AI analysis. List the Enlighten AI content-analysis results (summaries etc.) stored for one call.
- `spokephone_list_directory`: List the directory. List or search the unified Spoke directory (users, teams, devices) with extensions and live availability. Exactly one of extension, phoneNumber or ivrKey may be used to look up an entry. Returns { meta: { next }, entries }.
- `spokephone_get_directory_entry`: Get a directory entry. Get one directory entry (user, team or device) by entry id.
- `spokephone_list_users`: List users. List active Spoke users with real-time availability. Optionally filter by email address.
- `spokephone_get_user`: Get a user. Get one Spoke user with availability, by user id.
- `spokephone_list_teams`: List teams. List Spoke teams (call groups) with their members and availability.
- `spokephone_list_locations`: List locations. List the locations of the organisation.
- `spokephone_get_location`: Get a location. Get one location by id.
- `spokephone_list_location_users`: List a location's users. List the users assigned to one location.
- `spokephone_list_phonebooks`: List phonebooks. List shared phonebooks (the CRM contact containers used for caller ID), each with its contacts. Use limit 0 to list phonebooks without contacts.
- `spokephone_get_phonebook`: Get a phonebook. Get one phonebook and a page of its contacts. The id may also be a user's email address for that user's personal phonebook.
- `spokephone_get_phonebook_contact`: Get a phonebook contact. Get one contact of a phonebook.
- `spokephone_list_transcripts`: List transcripts. List call and voicemail transcripts. Filter by time window or source.
- `spokephone_get_transcript`: Get a transcript. Get one transcript by id.
- `spokephone_get_transcript_segments`: Get transcript segments. Get the per-speaker segments of one transcript.
- `spokephone_list_content_analysis`: List AI content analysis. List AI content-analysis results (needs the Enlighten entitlement). Filter by time, source, participant or artifact name.
- `spokephone_get_content_analysis`: Get an AI content analysis. Get one content-analysis result by id.
- `spokephone_list_webhooks`: List webhooks. List the webhook subscriptions of the account.
- `spokephone_get_webhook`: Get a webhook. Get one webhook subscription by id.
- `spokephone_list_trunks`: List SIP trunks. List the SIP trunks that overlay a legacy PBX onto Spoke.
- `spokephone_get_trunk`: Get a SIP trunk. Get one SIP trunk by id.

### Changes data (3)

- `spokephone_send_sms`: Send an SMS. WRITE: send a real SMS to a phone number (or a group MMS to several) from a company number or from a Spoke user's conversation number. The message appears in the Spoke conversation. Confirm the recipient and text with the user first. Needs an SMS-enabled number.
- `spokephone_save_phonebook_contact`: Add or replace a phonebook contact. WRITE: add a contact to a phonebook, REPLACING any contact there with the same contactId (other contacts are untouched). The phonebook id may be a user's email for a personal phonebook. Contacts feed caller ID.
- `spokephone_delete_phonebook_contact`: Delete a phonebook contact. WRITE, destructive: delete one contact from a phonebook (it stops showing in caller ID).

### Your UsefulAPI plan (4)

- `spokephone_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `spokephone_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Spoke Phone tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `spokephone_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Spoke Phone (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `spokephone_cancel_subscription`: Cancel the paid plan. Cancel every paid Spoke Phone subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run spokephone\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Spoke Phone in Claude or ChatGPT?

Review yesterday's calls. Read a call's transcript and AI summary. Check who is available right now. See how locations and teams are staffed. Keep caller ID contacts up to date. Send a text message after a call. See [what you can do](https://usefulapi.io/spoke-phone/#uses) for the details.

### Is this an official Spoke Phone product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Spoke Phone. The server calls the Spoke Phone API with your own Spoke Phone access, so it sees only the data that your account can see.

### Can I use this server with patient data (PHI)?

No. Do not use this server with protected health information (PHI). We do not sign HIPAA Business Associate Agreements (BAAs). See [Terms, Health data](https://usefulapi.io/terms/#5-acceptable-use).

### How do I connect Spoke Phone to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Spoke Phone by UsefulAPI** and the URL `https://spoke-phone.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **OAuth 2.0 Client ID** and **OAuth 2.0 Client Secret**. Then turn on **Spoke Phone by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http spoke-phone https://spoke-phone.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/spoke-phone/#connect).

### How do I connect Spoke Phone to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Spoke Phone by UsefulAPI** and the URL `https://spoke-phone.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **OAuth 2.0 Client ID** and **OAuth 2.0 Client Secret**. Then install **Spoke Phone by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Spoke Phone MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **OAuth 2.0 Client ID** and **OAuth 2.0 Client Secret**. See [Before you connect](https://usefulapi.io/spoke-phone/#setup) for where to find them.

### Do I put my Spoke Phone key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **OAuth 2.0 Client ID** and **OAuth 2.0 Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Spoke Phone credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Spoke Phone API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Spoke Phone.

### Can the AI change my Spoke Phone data?

Yes, if you approve it. 3 of the 27 Spoke Phone tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`spokephone_usage_status` is free). They do not change the limits of the Spoke Phone API, which still apply. Each subscription covers this Spoke Phone server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `spokephone_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `spokephone_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `spokephone_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Spoke Phone tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `spokephone_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Spoke Phone MCP server page](https://usefulapi.io/spoke-phone/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
