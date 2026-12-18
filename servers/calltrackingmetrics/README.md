# CallTrackingMetrics MCP server

> Read calls, texts and reports; tag calls and add contacts to lists in CallTrackingMetrics. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by CallTrackingMetrics).

- Server URL: https://calltrackingmetrics.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/calltrackingmetrics/

## Connect CallTrackingMetrics to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name CallTrackingMetrics by UsefulAPI, URL https://calltrackingmetrics.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=CallTrackingMetrics%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcalltrackingmetrics.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http calltrackingmetrics https://calltrackingmetrics.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install calltrackingmetrics@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'CallTrackingMetrics by UsefulAPI' https://calltrackingmetrics.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add calltrackingmetrics --url https://calltrackingmetrics.usefulapi.io/mcp`, then `codex mcp login calltrackingmetrics`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name CallTrackingMetrics by UsefulAPI, URL https://calltrackingmetrics.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name CallTrackingMetrics by UsefulAPI, URL https://calltrackingmetrics.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://calltrackingmetrics.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallTrackingMetrics Access Key**, **CallTrackingMetrics Secret Key** and **Account ID (numbers only)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Turn on API access in CallTrackingMetrics → **Account Settings** (or **Agency Settings** for a multi-account key), then copy the Access Key and Secret Key. The account ID is the number in your CallTrackingMetrics account URL. Your keys are used only to call the API on your behalf and to derive a private account id; they are never shown to anyone.

## Example requests

- Which tracking numbers got the most calls last week, by source?
- Show me yesterday's missed inbound calls and who called.
- Add the note 'customer wants a callback Friday' to call 12345.
- Add these three numbers to our VIP contact list.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this CallTrackingMetrics server only.

## Tools (28)

### Read only (20)

- `calltrackingmetrics_get_account`: Get account. Show the account this key is connected to: name, status and settings.
- `calltrackingmetrics_list_tracking_numbers`: List tracking numbers. List the tracking (dynamic) numbers in the account, with optional number or name filter.
- `calltrackingmetrics_get_tracking_number`: Get tracking number. Show one tracking number with its routing, receiving numbers and status.
- `calltrackingmetrics_list_receiving_numbers`: List receiving numbers. List the receiving numbers (where calls are forwarded).
- `calltrackingmetrics_list_target_numbers`: List target numbers. List the target numbers (the numbers swapped for tracking numbers on a site).
- `calltrackingmetrics_list_call_settings`: List call settings. List the call settings (call flows) of the account.
- `calltrackingmetrics_list_agents`: List agents. List the agents (users who take calls) in the account.
- `calltrackingmetrics_list_smart_routers`: List smart routers. List the smart (conditional) routers that choose a call destination by rules.
- `calltrackingmetrics_list_dialers`: List dialers. List the outbound dialers (call campaigns) in the account.
- `calltrackingmetrics_list_activities`: List call activities. List calls, texts, chats and forms (activities) in the account. Use start\_date and end\_date, or time\_duration such as last7days.
- `calltrackingmetrics_get_activity`: Get call activity. Show one call, text, chat or form activity with its caller, source, duration and tags.
- `calltrackingmetrics_get_call_transcription`: Get call transcription. Read the transcribed text of a call recording, when the account has transcription.
- `calltrackingmetrics_get_sale`: Get call sale. Show the sale record (value and status) linked to a call.
- `calltrackingmetrics_list_sms`: List text messages. List SMS messages sent and received on the account's tracking numbers.
- `calltrackingmetrics_get_sms`: Get text message. Show one SMS message with its text, numbers and delivery status.
- `calltrackingmetrics_list_contact_lists`: List contact lists. List the contact lists (name and description).
- `calltrackingmetrics_list_contacts`: List contacts in a list. List the contacts in one contact list.
- `calltrackingmetrics_check_contact_in_list`: Check phone number in a list. Check whether a phone number is already in a contact list.
- `calltrackingmetrics_lookup_objects`: Look up objects. Find account objects by type (for example a tag, tracking number or receiving number), with an optional text match.
- `calltrackingmetrics_report_series`: Report call series. Aggregate calls, texts and forms over a date range, grouped by one dimension (the vendor's 'by' value). GET /accounts/{account\_id}/reports/series.json with with\_time=1.

### Changes data (4)

- `calltrackingmetrics_add_call_comment`: Add call comment. Add a note to a call activity.
- `calltrackingmetrics_add_call_tag`: Add call tag. Add a tag to a call activity.
- `calltrackingmetrics_remove_call_tag`: Remove call tag. Remove a tag from a call activity.
- `calltrackingmetrics_add_contact_to_list`: Add contact to a list. Add a contact to a contact list.

### Your UsefulAPI plan (4)

- `calltrackingmetrics_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `calltrackingmetrics_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the CallTrackingMetrics tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `calltrackingmetrics_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for CallTrackingMetrics (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `calltrackingmetrics_cancel_subscription`: Cancel the paid plan. Cancel every paid CallTrackingMetrics subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run calltrackingmetrics\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with CallTrackingMetrics in Claude or ChatGPT?

Compare calls and texts over a period. Review the calls of a period with each caller. Read a call transcription and its sale. Add a note and tags to a call. Add a caller to a contact list once. See [what you can do](https://usefulapi.io/calltrackingmetrics/#uses) for the details.

### Is this an official CallTrackingMetrics product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by CallTrackingMetrics. The server calls the CallTrackingMetrics API with your own CallTrackingMetrics access, so it sees only the data that your account can see.

### How do I connect CallTrackingMetrics to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **CallTrackingMetrics by UsefulAPI** and the URL `https://calltrackingmetrics.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **CallTrackingMetrics Access Key**, **CallTrackingMetrics Secret Key** and **Account ID (numbers only)**. Then turn on **CallTrackingMetrics by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http calltrackingmetrics https://calltrackingmetrics.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/calltrackingmetrics/#connect).

### How do I connect CallTrackingMetrics to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **CallTrackingMetrics by UsefulAPI** and the URL `https://calltrackingmetrics.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **CallTrackingMetrics Access Key**, **CallTrackingMetrics Secret Key** and **Account ID (numbers only)**. Then install **CallTrackingMetrics by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted CallTrackingMetrics MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **CallTrackingMetrics Access Key**, **CallTrackingMetrics Secret Key** and **Account ID (numbers only)**. See [Before you connect](https://usefulapi.io/calltrackingmetrics/#setup) for where to find them.

### Do I put my CallTrackingMetrics key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **CallTrackingMetrics Access Key**, **CallTrackingMetrics Secret Key** and **Account ID (numbers only)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my CallTrackingMetrics credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the CallTrackingMetrics API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in CallTrackingMetrics.

### Can the AI change my CallTrackingMetrics data?

Yes, if you approve it. 4 of the 24 CallTrackingMetrics tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`calltrackingmetrics_usage_status` is free). They do not change the limits of the CallTrackingMetrics API, which still apply. Each subscription covers this CallTrackingMetrics server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `calltrackingmetrics_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `calltrackingmetrics_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `calltrackingmetrics_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a CallTrackingMetrics tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `calltrackingmetrics_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [CallTrackingMetrics MCP server page](https://usefulapi.io/calltrackingmetrics/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
